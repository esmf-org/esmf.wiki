## Releases

### Release Procedure

1. Create release branch from `develop` (i.e., `release/X.Y`)
2. Run *Public APIs Not Tested* script and add any missing tests (**need link to script**)
3. Generate [API change spreadsheet](https://docs.google.com/spreadsheets/d/1Cob9HxsYGw_7bn18xYNOX95-KFNGK6UGv-XNLI_7tJc/edit#gid=774098635) (**need link to script**)
4. Collect Release Notes and Known Bugs
5. Application testing using release candidate tag

### Versioning

Since version 8.0.0, ESMF uses [semantic versioning](https://semver.org/) with the format:  MAJOR.MINOR.PATCH
* MAJOR release increments indicate substantial new capabilities or, in rare cases, backward incompatibility
* MINOR release increments indicate addition of backward compatible features
* PATCH release increments indicate backward compatible bug fixes