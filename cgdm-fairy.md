- [Overview](#overview)
- [Initial setup of a directory for installation](#initial-setup-of-a-directory-for-installation)
- [Installing spack](#installing-spack)
- [Installing software with spack](#installing-software-with-spack)
  - [General notes](#general-notes)
  - [Installing gcc and gfortran](#installing-gcc-and-gfortran)
  - [Installing openmpi and mpich](#installing-openmpi-and-mpich)
  - [Installing NetCDF](#installing-netcdf)
  - [Installing some python things](#installing-some-python-things)
  - [Installing the OpenMP libraries](#installing-the-openmp-libraries)
  - [Installing other convenience software](#installing-other-convenience-software)
    - [emacs](#emacs)
- [Installing conda](#installing-conda)
- [Adding some spack loads of important things to my default environment](#adding-some-spack-loads-of-important-things-to-my-default-environment)
- [Relevant contents of my dot files](#relevant-contents-of-my-dot-files)
- [Setting things up for ESMF testing](#setting-things-up-for-esmf-testing)
- [Specifying the packages to use in ESMF testing](#specifying-the-packages-to-use-in-esmf-testing)
  - [Note on multiple gcc instances](#note-on-multiple-gcc-instances)
  - [Establishing the environment for a given set of tests: simple method](#establishing-the-environment-for-a-given-set-of-tests-simple-method)
  - [Establishing the environment for a given set of tests: configuration-based method with a kludge](#establishing-the-environment-for-a-given-set-of-tests-configuration-based-method-with-a-kludge)
- [Setting up nightly test jobs](#setting-up-nightly-test-jobs)
- [Testing notes](#testing-notes)
- [Adding LLVM/Flang](#adding-llvmflang)
  - [Updating spack for this work](#updating-spack-for-this-work)
  - [Installing llvm spack package](#installing-llvm-spack-package)
  - [Installing openmpi](#installing-openmpi)
  - [Installing NetCDF](#installing-netcdf-1)

## Overview
cgdm-fairy is an M1-based Mac that the ESMF team set up August, 2025 (work mainly done by Bill Sacks). It is set up with spack to facilitate testing multiple compilers and MPI libraries.

This wiki page documents how this machine was set up.

The starting point for this was something close to a fresh machine. The Apple developer tools were installed, and the NAG compiler was installed (in /opt/NAG, and /usr/local/bin/nagfor; we are not yet leveraging this compiler), but there was nothing installed with either Homebrew or MacPorts.

We have not gotten modules working in a satisfactory way yet. The process we used on [[cgdm-hearhear]] no longer works, at least for the creation of hierarchical modules with lmod, because of changes in how spack handles mixed compiler toolchains (e.g., clang+gfortran) starting with spack v1.0.0. (See also https://github.com/spack/spack/discussions/51027.) So, for now at least, for ESMF testing, we are loading the appropriate environments using `spack load` commands rather than relying on `module load` commands.

## Initial setup of a directory for installation
```
sudo mkdir /usr/local/esmf
sudo chgrp "CIT\CGD ESMF Admins" /usr/local/esmf
sudo chown sacks /usr/local/esmf
chmod 775 /usr/local/esmf

# Set the setgid bit so new files/directories inherit the group
chmod g+s /usr/local/esmf
```

And then I'm putting the following in my .bashrc:
```
# Give group write permissions
umask 002
```

Note that I have the following in my .bash_profile:
```
# We want to do the same things as are done in .bashrc
if [ -f ~/.bashrc ]; then source ~/.bashrc; fi
```

## Installing spack
I installed spack in `/usr/local/esmf/spack` via the following:
```
git clone -c feature.manyFiles=true https://github.com/spack/spack.git
```

I am using spack at commit `b821076ad78e9468d001393df7e5b36b70604fb6`.

I then added the following to my `.bashrc`:
```
. /usr/local/esmf/spack/share/spack/setup-env.sh
# Put spack configuration settings in a shared location instead of in my home directory
export SPACK_USER_CONFIG_PATH=/usr/local/esmf/.spack
```

Note that an alternative to overriding `SPACK_USER_CONFIG_PATH` is to set `export SPACK_DISABLE_LOCAL_CONFIG=true`; that disables use of spack configs in the user's home directory (as well as the system-level spack config), causing spack to instead use the `etc/spack` subdirectory of the spack directory (i.e., within `/usr/local/esmf/spack`). However, it seems slightly better to use this approach, which means that multiple spack installations will share these configurations, the same as they would if we used the default behavior of having them created in `~/.spack`, but now they are also shared between all users who set `SPACK_USER_CONFIG_PATH` as above.


## Installing software with spack
### General notes
I'm generally building the software stack with clang, only building things with gcc where needed, since in the past I ran into trouble trying to build some lower-level libraries with gcc.

### Installing gcc and gfortran
```
spack install -j4 gcc
spack load gcc
spack compiler find
```

### Installing openmpi and mpich
First installing these mpi libraries with clang-gfortran.
```
spack install -j4 openmpi %c,cxx=apple-clang %fortran=gcc
spack install -j4 mpich %c,cxx=apple-clang %fortran=gcc
```

And then with gcc. Note that these installations reused the dependencies installed using clang and just built the mpi libraries themselves using gcc. (This is important because some of the dependencies have build issues using gcc - or at least did in the past.) Note also that I needed to have the full specification `%c,cxx,fortran=gcc` rather than just `gcc`: the latter reused the above builds:
```
spack install -j4 openmpi %c,cxx,fortran=gcc
spack install -j4 mpich %c,cxx,fortran=gcc
```

### Installing NetCDF
First, with clang-gfortran with openmpi (the explicit compiler dependencies for openmpi may have been unneeded here, but they were needed for the gcc+gfortran builds later, at least in the past, so I'm including them here for symmetry and explicitness; the explicit compiler dependencies on netcdf-c as a dependency of netcdf-fortran may also have been unneeded):
```
spack install -j4 netcdf-c%c,cxx=apple-clang ^openmpi%c,cxx=apple-clang%fortran=gcc
spack install -j4 netcdf-fortran%c,cxx=apple-clang%fortran=gcc ^netcdf-c%c,cxx=apple-clang ^openmpi%c,cxx=apple-clang%fortran=gcc
```

and with mpich (note that this also installs a new hdf5, since hdf5 depends on the mpi library):
```
spack install -j4 netcdf-c%c,cxx=apple-clang ^mpich%c,cxx=apple-clang%fortran=gcc
spack install -j4 netcdf-fortran%c,cxx=apple-clang%fortran=gcc ^netcdf-c%c,cxx=apple-clang ^mpich%c,cxx=apple-clang%fortran=gcc
```

and without mpi (note that we need to explicitly specify `^hdf5~mpi` to avoid reusing an already-built hdf5 library that depends on mpi; this forces creating a new version of hdf5 without mpi):
```
spack install -j4 netcdf-c~mpi %c,cxx=apple-clang ^hdf5~mpi %c,cxx=apple-clang
spack install -j4 netcdf-fortran %c,cxx=apple-clang%fortran=gcc ^netcdf-c~mpi %c,cxx=apple-clang ^hdf5~mpi %c,cxx=apple-clang
```

And then similar for gcc (note that I explicitly asked for versions of mpi library dependencies that were built using gcc; this was needed in the past, on [[cgdm-hearhear]], to avoid having spack use mpi library dependencies that were built using clang-gfortran, so I'm assuming it's still needed) (and note that these commands built hdf5 and netcdf using gcc, but reused other dependencies that had already been built using clang-gfortran, except that the netcdf-c~mpi installation also built c-blosc):
```
spack install -j4 netcdf-c%c,cxx=gcc ^openmpi%c,cxx,fortran=gcc
spack install -j4 netcdf-fortran%c,cxx,fortran=gcc ^netcdf-c%c,cxx=gcc ^openmpi%c,cxx,fortran=gcc

spack install -j4 netcdf-c%c,cxx=gcc ^mpich%c,cxx,fortran=gcc
spack install -j4 netcdf-fortran%c,cxx,fortran=gcc ^netcdf-c%c,cxx=gcc ^mpich%c,cxx,fortran=gcc

spack install -j4 netcdf-c~mpi %c,cxx=gcc ^hdf5~mpi %c,cxx=gcc
spack install -j4 netcdf-fortran %c,cxx,fortran=gcc ^netcdf-c~mpi %c,cxx=gcc ^hdf5~mpi %c,cxx=gcc
```

### Installing some python things

Python itself was already installed earlier (as a dependency of something else), but the ESMF testing needs some other things:

```
spack install py-pyyaml
```

Note that that also installed py-pip, which is another thing needed by ESMF testing.

### Installing the OpenMP libraries

Apple's clang doesn't have support for OpenMP. To get this support we need to install the OpenMP libraries, so that the necessary libraries and header files are available somewhere:

```
spack install llvm-openmp %c,cxx=apple-clang%fortran=gcc
```

(Note that this is detected by the nuopc-app-prototypes, in testProtos.sh, so we don't need to do anything to explicitly load this.)

### Installing other convenience software

#### emacs

Installed emacs with:
```
spack install emacs
```

## Installing conda

At least in the past, I had trouble installing conda through spack (I tried both miniconda3 and anaconda3). I didn't retry it this time around, but just stuck with the procedure that worked for me before. Part of my rationale for keeping conda outside of spack is that the two serve similar purposes (as package/environment managers), so it feels natural to have conda installed natively rather than under spack.

Installed miniconda via instructions here: https://docs.anaconda.com/miniconda/install/#quick-command-line-install

Installed in location: `/usr/local/esmf/miniconda3`.

Replied "yes" to the question, "Do you wish to update your shell profile to automatically initialize conda?".

This led to the addition of the following in my `.bash_profile`:
```bash
# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/usr/local/esmf/miniconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/usr/local/esmf/miniconda3/etc/profile.d/conda.sh" ]; then
        . "/usr/local/esmf/miniconda3/etc/profile.d/conda.sh"
    else
        export PATH="/usr/local/esmf/miniconda3/bin:$PATH"
    fi
fi
unset __conda_setup
# <<< conda initialize <<<
```

Also ran:
```bash
conda config --set auto_activate_base false
```

## Adding some spack loads of important things to my default environment

There are some things I want / need available before starting esmf testing. For example, we need to have pyyaml available before launching the ESMF test scripts.

So I am adding the following to my `.bashrc`:
```bash
spack load emacs
spack load python/sux5uxl
spack load py-pip/7qlyvxb
spack load py-pyyaml/hgungzn
```

## Relevant contents of my dot files

After the above, relevant contents of my dot files are:

`.bash_profile`:
```bash
# We want to do the same things as are done in .bashrc
if [ -f ~/.bashrc ]; then source ~/.bashrc; fi

# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/usr/local/esmf/miniconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/usr/local/esmf/miniconda3/etc/profile.d/conda.sh" ]; then
        . "/usr/local/esmf/miniconda3/etc/profile.d/conda.sh"
    else
        export PATH="/usr/local/esmf/miniconda3/bin:$PATH"
    fi
fi
unset __conda_setup
# <<< conda initialize <<<
```

`.bashrc`:
```bash
# Give group write permissions
umask 002

# --- SPACK STUFF ---
. /usr/local/esmf/spack/share/spack/setup-env.sh
# Put spack configuration settings in a shared location instead of in my home directory
export SPACK_USER_CONFIG_PATH=/usr/local/esmf/.spack

spack load emacs
spack load python/sux5uxl
spack load py-pip/7qlyvxb
spack load py-pyyaml/hgungzn
```

`.condarc`:
```bash
channels:
  - defaults

auto_activate: false
```

## Setting things up for ESMF testing

```bash
mkdir /usr/local/esmf/esmf-testing
cd /usr/local/esmf/esmf-testing
git clone git@github.com:esmf-org/esmf-test-scripts.git
git clone -c feature.manyFiles=true git@github.com:esmf-org/esmf-test-artifacts.git --branch main --single-branch
cd esmf-test-artifacts
git checkout -b fairy
git push -u origin fairy

# I couldn't get the remote fairy branch to appear, so doing the following:
cd ..
rm -rf esmf-test-artifacts
git clone -c feature.manyFiles=true git@github.com:esmf-org/esmf-test-artifacts.git --branch fairy --single-branch
```

Then added a config file and run script for fairy in the esmf-test-scripts repository.

To set up ESMPy testing, did the following after doing an initial test run:
```bash
cd /usr/local/esmf/esmf-testing/gfortran_14.2.0_openmpi_O_develop
export ESMFMKFILE=`pwd`/esmf/DEFAULTINSTALLDIR/lib/libO/Darwin.gfortran.64.openmpi.default/esmf.mk
export ESMPY_DATA_NEW_DIR=/usr/local/esmf/esmf-testing/esmf-test-data/grids
mkdir -p $ESMPY_DATA_NEW_DIR
cd esmf/src/addon/esmpy
python -m venv esmpy_venv
. esmpy_venv/bin/activate
pip install .
make download
deactivate
rm -r esmpy_venv
```

And:
```bash
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
```

## Specifying the packages to use in ESMF testing

### Note on multiple gcc instances
`spack find -l gcc` shows that there are two instances of `gcc`:
```
-- darwin-sequoia-m1 / %c,cxx=apple-clang@17.0.0 ----------------
qqymykm gcc@14.2.0

-- darwin-sequoia-m1 / no compilers -----------------------------
kykcamd gcc@14.2.0
==> 2 installed packages
```

It appears that all of the important downstream packages that I installed depend on the version listed under "no compilers" (i.e., with hash `kykcamd`). (This is true even for packages built with a combination of apple-clang and gfortran.) Therefore, that is the `gcc` that I am loading in all ESMF testing.

### Establishing the environment for a given set of tests: simple method
Since we don't currently have modules enabled, an environment can be set up with `spack load` commands. For example, for gcc/gfortran testing with openmpi:

```bash
# I identified the appropriate hashes via `spack find -l -d`. For example, I found the
# netcdf-c that depends on this openmpi by doing `spack find -l -d netcdf` and searching
# for the hash `baycfop` (i.e., the hash of this openmpi).
#
# (Note that this cmake is independent of compiler, etc., so we can use this same one for
# all test configurations.)
spack load gcc/kykcamd
spack load openmpi/baycfop
spack load netcdf-c/fwi4w4n
spack load netcdf-fortran/etm2w4u
spack load cmake/tw2cvya
```

### Establishing the environment for a given set of tests: configuration-based method with a kludge
The above method requires putting spack loads in the run script, and so only lets us run a single combo per run script. (We could have separate run scripts for each combo, but that would get messy.)

To allow us to test multiple combos, leveraging the test scripts' ability to load the right compilers, mpi libraries, etc. for each combo, we create a bash function in the fairy run script that maps the test scripts' module commands to their equivalent spack commands:
```bash
module() {
   if [[ "$1" == "list" ]]; then
      # It may or may not be correct to add the extra arguments ("${@:2}"), but for now it
      # doesn't matter since the "module list" commands generated by the test scripts
      # don't currently have any extra arguments
      spack find --loaded "${@:2}"
   else
      # This simple mapping won't work for all commands, but it works for the simple
      # "module load" commands we need it for.
      spack "$@"
   fi
}
export -f module
```

Then we can specify the correct spack packages to use in the fairy config file; here's one snippet of that config file showing an example for gfortran-openmpi:
```yaml
  gfortran:
    versions:
      14.2.0:
        compiler: gcc/kykcamd
        extra_module: cmake/tw2cvya
        mpi:
          openmpi:
            module: openmpi/baycfop
            mpi_netcdf: netcdf-c/fwi4w4n netcdf-fortran/etm2w4u
```

This feels less elegant than generalizing the test scripts to allow the generation of spack commands as an alternative to module commands, but this is an easy way to get this working, given the relative similarity of spack and module commands.

## Setting up nightly test jobs

We have found that cron jobs run very slowly on Macs, possibly due to the OS throttling any job created by cron. The recommended alternative to cron is the Mac-specific launchd; launchd-based jobs run at the same speed as manually-kicked-off jobs.

The launchd configuration that creates the nightly test job is in `/Library/LaunchDaemons/billsacks.RunESMFTesting.plist`, with ownership `root:wheel` and the following contents:
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>Label</key>
    <string>billsacks.RunESMFTesting</string>
    <key>UserName</key>
    <string>sacks</string>
    <key>Program</key>
    <string>/usr/local/esmf/esmf-testing/esmf-test-scripts/runscripts/run_esmf_tests_fairy.sh</string>
    <key>StartCalendarInterval</key>
    <dict>
      <key>Hour</key>
      <integer>19</integer>
      <key>Minute</key>
      <integer>0</integer>
    </dict>
    <key>StandardOutPath</key>
    <string>/usr/local/esmf/esmf-testing/billsacks.RunESMFTesting.stdout</string>
    <key>StandardErrorPath</key>
    <string>/usr/local/esmf/esmf-testing/billsacks.RunESMFTesting.stderr</string>
  </dict>
</plist>
```

Note that, when changing this plist file, you need to reload it with:
```
sudo launchctl unload /Library/LaunchDaemons/billsacks.RunESMFTesting.plist
sudo launchctl load /Library/LaunchDaemons/billsacks.RunESMFTesting.plist
```

One minor issue with launchd-based jobs is that, by default, as soon as the parent process finishes, launchd kills all child processes. This is a problem for the ESMF test scripts, which spawn child processes to handle artifact collection after the main jobs finish. We handle this issue by setting `wait_to_collect: True` in the fairy configuration. (It seems like an alternative solution could be to set `AbandonProcessGroup` to `true` in the plist file. If I understand the logic correctly, it's possible that this could speed things up, because I think `wait_to_collect` means that we wait to start each new test combo until the `collect_artifacts` step is done, rather than letting those two things happen in parallel. But `collect_artifacts` doesn't take too long, and it seems like the `AbandonProcessGroup` solution may risk leaving zombie processes in some circumstances.)

## Testing notes

As of 2025-08-14, at least some tests are running slowly with mpich (both with gcc+gfortran and with clang+gfortran). This leads to failures in ESMF_ArrayRedistPerfUTest.F90 (which we could resolve by turning off performance tests on these combos), as well as just generally slow test turnaround (something like 90 minutes instead of 30; this shows up even as very slow test times for ESMPy tests with 6 or 8 processors).

In addition, ESMF_TraceMPIUTest is sometimes failing for gcc+gfortran with mpich (see https://github.com/esmf-org/esmf/issues/78).

## Adding LLVM/Flang

### Updating spack for this work
This addition of LLVM/Flang was done in March, 2026. We need a new version of the spack packages to get the latest LLVM. I'm not sure if we need a new version of spack, but I'm going to get one:

```
cd /usr/local/esmf/spack
git pull
```

Before, we were on `develop-2025-07-06-174-gb821076ad7`. After, we're on `develop-2026-03-08-18-g9922e0216e`.

And then:

```
spack repo update
```

### Installing llvm spack package
I'm installing both clang and flang:
```
spack install -j4 llvm+flang
```

Then:
```
spack load llvm
spack compiler find
```

### Installing openmpi
I had issues installing both mpich and openmpi. I gave up on mpich but got openmpi working with some changes.

I first forked openmpi and made a branch that fixes the issue: see https://github.com/open-mpi/ompi/pull/13772.

I then made a custom spack repo to hold the changes that I need:
```
spack repo create ~/my_spack_projects myrepo
spack repo add /Users/sacks/my_spack_projects/spack_repo/myrepo
mkdir /Users/sacks/my_spack_projects/spack_repo/myrepo/packages/openmpi
cp -R $(spack location -p openmpi)/* /Users/sacks/my_spack_projects/spack_repo/myrepo/packages/openmpi
```

I then introduced the following changes in the openmpi package.py there:
```diff
--- package.py	2026-03-17 07:08:54
+++ /Users/sacks/my_spack_projects/spack_repo/myrepo/packages/openmpi/package.py	2026-03-17 07:03:39
@@ -75,6 +75,13 @@

     version("main", branch="main", submodules=True)

+    version(
+        "5.0.10-flang-fix",
+        git="https://github.com/billsacks/ompi.git",
+        commit="7afcd4a752d4c00901d577264e39b793f9a7ed96",
+        submodules=True
+    )
+
     # Current
     version(
         "5.0.10", sha256="0acecc4fc218e5debdbcb8a41d182c6b0f1d29393015ed763b2a91d5d7374cc6"
@@ -1137,6 +1144,13 @@
         if spec.satisfies("+two_level_namespace platform=darwin"):
             filter_file(r"-flat_namespace", "-commons,use_dylibs", "configure")

+    @when("@5.0.10-flang-fix")
+    def autoreconf(self, spec, prefix):
+        perl = which("perl", required=True)
+        perl("autogen.pl")
+        if spec.satisfies("+two_level_namespace platform=darwin"):
+            filter_file(r"-flat_namespace", "-commons,use_dylibs", "configure")
+
     @when("@5.0.0:5.0.1")
     def autoreconf(self, spec, prefix):
         perl = which("perl", required=True)
```

And then did:
```
spack install -j4 openmpi@5.0.10-flang-fix %c,cxx,fortran=llvm
```

### Installing NetCDF
As noted above for the gcc build, I explicitly asked for versions of mpi library dependencies that were built using llvm, though I'm not sure if that was needed. As for gcc above, note that these built hdf5 and netcdf using llvm, but reused other dependencies that had already been built using clang-gfortran. Note that I removed the 'cxx' from the netcdf-fortran languages (in contrast to earlier installs), because when I included it (`netcdf-fortran%c,cxx,fortran=llvm`) I got, "netcdf-fortran cannot have a dependency on cxx".
```
spack install -j4 netcdf-c%c,cxx=llvm ^openmpi@5.0.10-flang-fix%c,cxx,fortran=llvm
spack install -j4 netcdf-fortran%c,fortran=llvm ^netcdf-c%c,cxx=llvm ^openmpi@5.0.10-flang-fix%c,cxx,fortran=llvm

spack install -j4 netcdf-c~mpi %c,cxx=llvm ^hdf5~mpi %c,cxx=llvm
spack install -j4 netcdf-fortran %c,fortran=llvm ^netcdf-c~mpi %c,cxx=llvm ^hdf5~mpi %c,cxx=llvm
```
