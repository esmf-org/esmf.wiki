## Repository Branching Policy

ESMF uses a branching policy adapted from [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/). There are two permanent branches, `master` and `develop` as well as branches for feature development, fixes/patches, and releases. The branching strategy allows developers to continue committing to an integration branch (`develop`) even while a release is in process. It support patching previous releases. Finally, it support a branch (`master`) which offers a high degree of stability.

**Description of branches:**

* `develop` is the main integration branch and undergoes nightly testing.  Developers working on new features or fixes should merge changes into `develop` regularly to ensure timely integration and testing of code.  Features need not be complete to merge into `develop` but should come in logical chunks.  _(Note: Releases should not contain partial features that are public facing, so merges into develop should in general not introduce a partial feature with a public API.)_

* `master` is the stable branch and contains tags for major and minor releases of ESMF as well as "beta snapshots" which are development snapshots that have undergone enough testing to ensure stability on most platforms with popular compiler and MPI combinations.  Most developers are not committing or merging to `master` for day-to-day development.  Instead, `master` is updated by merging from `develop` during a release process or to prepare a "beta snapshot."

* Feature branches (prefixed with: `feature/`, e.g., `feature/update_io`) are where development occurs for new features.  In most cases feature branches are branched from the `develop` branch to stay close to the latest integration of code from all developers.  Feature branches are merged back into `develop` when branch testing indicates that the feature is ready for integration testing, or a logical subset of the feature is ready for integration testing.



