# Generic Build Package GitHub Action

This repository provides a reusable GitHub Action for creating a source build package for an application and uploading
it as a CI artifact. The package is a `.tar.gz` file with the selected source files and an automatically generated
`version.json`.

## Installation

### Requirements

- A workflow triggered by a tag push (for example `v*`). The release version in the package name and in `version.json`
  is taken from `GITHUB_REF` (the tag name).
- The repository checked out in an earlier step (for example with `actions/checkout`), or `checkout_repository` set
  to `"true"` so the action checks it out itself.
- A runner with `bash` and `tar` (the example uses `ubuntu-latest`).

### Install

No installation is needed. Reference the action in a workflow step:

```yaml
uses: minvws/action-generic-build-package@v1
```

## Configuration

The action has the following inputs:

| Name                  | Required | Default          | Description                                                                                                   |
| --------------------- | -------- | ---------------- | ------------------------------------------------------------------------------------------------------------- |
| `package_file_name`   | yes      |                  | Name of the package (without extension), for example: `nl-example-package`.                                   |
| `include_paths`       | no       | `"."`            | A space-separated list with files and directories to include in the package, relative to `working_directory`. |
| `working_directory`   | no       | `"."`            | The base directory containing the source code, relative to the project root.                                  |
| `version_json_path`   | no       | `"version.json"` | The location where `version.json` needs to be stored, for example `public/version.json`.                      |
| `checkout_repository` | no       | `"false"`        | Whether to checkout the repository in the action. Boolean string, for example `"true"`.                       |

## Usage

To use the action, add it to a workflow in your repository:

```yaml
name: Build release package

on:
    push:
        tags:
            - v*

jobs:
    build-src-package:
        runs-on: ubuntu-latest
        steps:
            - name: Checkout repository
              uses: actions/checkout@v5

            - name: Create package
              uses: minvws/action-generic-build-package@v1
              with:
                  working_directory: "."
                  include_paths: "app static tools app.conf.example HOSTING_CHANGELOG.md"
                  package_file_name: "nl-irealisatie-project-name"
```

Replace `working_directory`, `package_file_name` and `include_paths` according to the requirements of the project.
See [Configuration](#configuration) for details.

In this basic example, the workflow is executed automatically on push of tags.

### Result

This action will create a `.tar.gz` file containing the source files specified by `include_paths` relative to the base
working directory specified by `working_directory`.
The source package also contains an automatically generated `version.json` with the release version and the git
reference (commit SHA). By default it is stored in the root of the package; the location can be changed with the
`version_json_path` input.

The source package will be available as an artifact and will look like: `<package_file_name>_<tag_version>.tar.gz`.
For example `nl-example-package_v0.0.1.tar.gz`.
The uploaded artifact will have a limited lifetime depending on what is currently configured.

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull request on the
[GitHub repository](https://github.com/minvws/action-generic-build-package).
For non-trivial changes, we recommend opening an issue first so we can discuss your planned changes.
This increases the chance that your pull request will be accepted.

If you want to contribute a new pipeline, please check the reusable workflow guidelines in the
[GitHub documentation](https://docs.github.com/en/actions/using-workflows/reusing-workflows#creating-a-reusable-workflow).

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
