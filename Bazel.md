# Overview

# Build

## Shared libraries

```
bazelisk build --config=<arch> //lib/greeter:greeter
```

The `--config=<arch>` can be used with the following values `x86_64` or `aarch64`.


## Binaries

```
bazelisk build --config=<arch> //standalone:hello-world
```

The `--config=<arch>` can be used with the following values `x86_64` or `aarch64`.

> [!TIP]
> It is also possible to execute the binary
>
> ```
> bazelisk run --config=<arch> //standalone:hello-world
> ```

## Tarballs

A Bazel target exists to generate a tarball with the binaries (i.e. `x86_64` or `aarch64`).

> [!NOTE]
> The implementation of this target is located in `standalone/BUILD.bazel` file.

The command has the following structure:

```
bazelisk build --config=<arch> //standalone:tar [options]
```

The `--config=<arch>` can be used with the following values `x86_64` or `aarch64`.

The options are as follows:

| Context | Description                                        | CLI flags                                              |
|---------|----------------------------------------------------|--------------------------------------------------------|
| Release | Stamp OCI-image with `{semVer}` (Meant for CI)     | --revision_mode=RELEASE --release_version=<version>    |
| WIP     | Stamp OCI-image with `{commit-sha}` (Meant for CI) | --revision_mode=DIRTY --commit_sha=<commit-sha>        |
| Dirty   | No particular version is stamped                   |                                                        |


## OCI-images

A multi-architecture (`x86_64` and `aarch64`) OCI-image can be built, loaded into Docker and/or pushed to an Image Registry. Each functionality corresponds to a particular Bazel Target.

> [!NOTE]
> The implementation of these targets is located in `standalone/BUILD.bazel` file.

The command has the following structure:

```
bazelisk build/run <target> [options]
```

Where the options are as follows:

| Context | Description                                        | CLI flags               |
|---------|----------------------------------------------------|-------------------------|
| Release | Stamp OCI-image with `{semVer}` (Meant for CI)     | --revision_mode=RELEASE |
| WIP     | Stamp OCI-image with `{commit-sha}` (Meant for CI) | --revision_mode=WIP     |
| Dirty   | Stamp OCI-image with `{commit-sha}-dirty`          |                         |


### OCI-Image: build

```
bazelisk build standalone:image
``` 

### OCI-Image: load into docker

```
bazelisk run standalone:load_image
``` 

### OCI-Image: push to Image Registry

```
bazelisk run standalone:push_image
``` 

# Test

## Unit tests

## Performance tests

## Integration tests

## Coverage tests

# Extras

## Documentation

There is a target to build the documentation using doxygen. 

```
bazelisk build //documentation:docs
```

The output (typically located in `bazel-bin/documentation/html`) contains the necessary files to render the documentation in a browser. 

> [!TIP]
> Try opening the `bazel-bin/documentation/html/index.html` file with a browser and enjoy your documentation.

## Format

> [!WARNING]
> Intended for pre-commit hook usage.

## Linter

> [!CAUTION]
> Currently not working.

```
bazelisk lint <target>
```