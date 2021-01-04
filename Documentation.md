## Automatic Doc Build

All ESMF technical documentation is built automatically through [CircleCI](https://app.circleci.com/pipelines/github/esmf-org/esmf) on each commit to the `develop` branch.  After a commit, on CircleCI find the `build-esmf-docs` job under the `docs-commit` workflow and click on the *ARTIFACTS* tab. The docs are available in a zip file for local download, if needed.  The documentation is also automatically pushed to the ESMF web site.

- Docs are pushed to [docs/nightly](https://github.com/esmf-org/esmf-org.github.io/tree/master/docs/nightly) in the ESMF website repository.
- Docs are accessible at: http://earthsystemmodeling.org/doc/

## Build Docs Locally

The CircleCI job about uses a set of Docker images that include all the dependencies for building the docs.  Pre-built images are available on the [ESMF DockerHub](https://hub.docker.com/u/esmf/).