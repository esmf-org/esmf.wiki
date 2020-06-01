## Repository Branching Policy

ESMF uses a branching policy adapted from [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/). There are two permanent branches, `master` and `develop` as well as branches for feature development, fixes/patches, and releases. The branching strategy allows developers to continue committing to an integration branch (`develop`) even while a release is in process. It support patching previous releases. Finally, it support a branch (`master`) which offers a high degree of stability.

Description of branches:

* `develop` is the main integration branch and undergoes nightly testing.  Developers working on new features or fixes should merge changes into `develop` regularly to ensure timely integration and testing of code.  Features need not be complete to merge into `develop` but should come in logical chunks.  _(Note: Releases should not contain partial features that are public facing, so merges into develop should in general not introduce a partial feature with a public API.)_