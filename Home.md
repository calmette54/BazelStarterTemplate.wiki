# Purpose

This project is meant to be used as a template to start any software development projects for C/C++. 

# Characteristics

The main characteristics:

- Bazel: is at the center of the project. It handles the build, testing, and artifact generation.
- Devenv: provides a convenient way to quick bring up a deterministic and reproducible development environment.

The project puts emphasis on providing tools that will take care of standardizing the software development without any effort required from the user to maintain those standards:

- pre-commit hooks:
  - several formatting tools
  - checks to prevent committing secrets/passwords
  - checks to ensure your commit messages adhere to the conventional commits 

- continuous integration:
  - PRs are expected to successfully build and pass the tests one might've implemented
  - Automatic releases that include documentation, tarballs with the binaries and oci-images
