## Download, Build, Run UFS Regression Tests

A good way to work on the UFS code is to use the "RT" regression test framework.

  - [Download UFS code](https://ufs-weather-model.readthedocs.io/en/latest/BuildingAndRunning.html#downloading-the-weather-model-code)
  - [Run the regression tests](https://ufs-weather-model.readthedocs.io/en/latest/BuildingAndRunning.html#using-the-regression-test-script)

## Build against your own ESMF library

It is often necessary to build your own ESMF library and run the UFS against it.  To do this, your ESMF build must be consistent with the hpc-stack currently used by the UFS. Use the following script to assist in building and linking against a custom build of ESMF:

  - [Testing UFS with new ESMF snapshots](https://github.com/esmf-org/esmf-test-scripts/tree/main/ufs)

