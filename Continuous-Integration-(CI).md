# Overview

# PR checks

# Releases

## Semantic versioning

Automatically bump the release version using [semantic versioning](https://semver.org/). This feature is based on the fact that the commit messages adhere to the [conventional commit](https://www.conventionalcommits.org/en/v1.0.0/) schema, which is enforced by a pre-commit hook.

> [!TIP]
> Use [commitizen](https://commitizen-tools.github.io/commitizen/) (i.e `cz commit`) to help remind you the proper schema of your commit messages.

## Attachments

- The documentation of your code (i.e. doxygen) is built and published to github.pages automatically
- The OCI-image is built and pushed to an Image Registry automatically. The release itself informs the user how to pull it
- The tarballs with the binaries for `x86_64` and `aarch64` are automatically attached to the release