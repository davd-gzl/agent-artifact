# Git source validation and local plugin hashing

PR: [workspacecommons/docs-plugins-builder#1](https://github.com/workspacecommons/docs-plugins-builder/pull/1)

## TLDR

The builder checks Git sources and resolves exact refs before fetching plugins. It checks package directories relative to each plugin source and uses a portable SHA-256 calculation for local inputs.

## Git refs and configuration errors

Ref lookup distinguishes branches and tags by their full names. An ambiguous short name fails before it can select a commit. Configuration reads and plugin lookups return their errors to the builder commands that depend on them. [Source resolution](https://github.com/zxxma/docs-plugins-builder/blob/b8a30d0c8ef21cf320d985f7d150467db0ad0435/lib/sources.sh) · [Builder commands](https://github.com/zxxma/docs-plugins-builder/blob/b8a30d0c8ef21cf320d985f7d150467db0ad0435/builder)

## Local package directories and fingerprints

The subdirectory check resolves a physical path against the plugin root. The hashing helper hashes each regular file and its escaped relative path, then hashes the sorted result. A package directory and its digest feed the build as separate inputs. [Local source helpers](https://github.com/zxxma/docs-plugins-builder/blob/b8a30d0c8ef21cf320d985f7d150467db0ad0435/lib/pure.sh#L104-L182)
