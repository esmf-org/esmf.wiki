## Releases

### Major/Minor Release Procedure

1. Create release branch from `develop` (i.e., `release/X.Y`).  From this point on,
   only fixes, tests, documentation changes on the release branch - no new development.
1. Run *Public APIs Not Tested* script and add any missing tests (**need link to script, should be available in container**)
1. Generate [API change spreadsheet](https://docs.google.com/spreadsheets/d/1Cob9HxsYGw_7bn18xYNOX95-KFNGK6UGv-XNLI_7tJc/edit#gid=774098635) (**need link to script, should be available in container**)
1. Collect Release Notes and Known Bugs.  These are listed on the GitHub release tag page ([example](https://github.com/esmf-org/esmf/releases/tag/ESMF_8_0_1)), added to the [master list of all releases](http://earthsystemmodeling.org/static/releases.html) (see [how to change the ESMF web site](https://github.com/esmf-org/esmf-org.github.io#esmf-web-site)), and sent out to the esmf_info email list.
1. Test applications with release candidate tag.  If successful create release tag.
1. Tag [nuopc-app-prototypes](https://github.com/esmf-org/nuopc-app-prototypes) repository
1. Tag for ESMPy? (**need more info**)
1. Switch nightly test scripts to release tag and collect summary test reports for supported platforms.
   Create supported platforms table ([example](http://earthsystemmodeling.org/release/platforms_8_0_1)).
1. Generate documentation and post to ESMF web site.  (See [docs/release](https://github.com/esmf-org/esmf-org.github.io/tree/master/docs/release) folder.) 

### Patch Release Procedure
*in progress*

### Versioning

Since version 8.0.0, ESMF uses [semantic versioning](https://semver.org/) with the format:  MAJOR.MINOR.PATCH
* MAJOR release increments indicate substantial new capabilities or, in rare cases, backward incompatibility
* MINOR release increments indicate addition of backward compatible features
* PATCH release increments indicate backward compatible bug fixes