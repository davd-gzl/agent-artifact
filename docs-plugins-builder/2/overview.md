# Plugin source identity and test images

PR: [workspacecommons/docs-plugins-builder#2](https://github.com/workspacecommons/docs-plugins-builder/pull/2)

## TLDR

Image labels describe where the plugins came from. The image build receives the paths of the packed wheel and tarball. The backend test image uses the same plugin context as the production backend.

## Source identity and packaged files

The source list records the plugin repository, commit, and package directory. Docker Bake now uses a separate list of archive paths as build arguments. This gives operators a source identifier in the image metadata and gives the Dockerfile a local file to install. [Docker Bake configuration](https://github.com/zxxma/docs-plugins-builder/blob/29ae17ee805985590b55f09f6d1356b15c9ce8f5/docker-bake.hcl#L42-L83)

## Backend testing and smoke configuration

The test command packs plugins and builds the development backend image before running the configured shell command. The smoke stack accepts an explicitly empty plugin set, which lets operators verify a Docs configuration without plugins. [Test entry point](https://github.com/zxxma/docs-plugins-builder/blob/29ae17ee805985590b55f09f6d1356b15c9ce8f5/builder#L99-L114) · [Smoke configuration](https://github.com/zxxma/docs-plugins-builder/blob/29ae17ee805985590b55f09f6d1356b15c9ce8f5/docker/smoke-compose.yml#L31-L35)
