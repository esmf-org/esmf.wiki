## Releases

### Release Procedure

1. Create release branch from `develop` (i.e., `release/X.Y`).  From this point on,
   only fixes, tests, documentation changes on the release branch - no new development.
2. Run *Public APIs Not Tested* script and add any missing tests (**need link to script**)
3. Generate [API change spreadsheet](https://docs.google.com/spreadsheets/d/1Cob9HxsYGw_7bn18xYNOX95-KFNGK6UGv-XNLI_7tJc/edit#gid=774098635) (**need link to script**)
4. Collect Release Notes and Known Bugs
5. Test applications with release candidate tag
6. Tag [nuopc-app-prototypes](https://github.com/esmf-org/nuopc-app-prototypes) repository

### Versioning

Since version 8.0.0, ESMF uses [semantic versioning](https://semver.org/) with the format:  MAJOR.MINOR.PATCH
* MAJOR release increments indicate substantial new capabilities or, in rare cases, backward incompatibility
* MINOR release increments indicate addition of backward compatible features
* PATCH release increments indicate backward compatible bug fixes