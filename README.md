# Spack buildcache for GitHub Actions

This repo provides a buildcache to speed up Spack in your GitHub Actions.

Currently it provides binaries from Spack `develop` for

- `target=x86_64_v3` (built on `ubuntu-22.04`)
- `target=armv8.2a` (built on `ubuntu-22.04-arm`)

which require `gcc-runtime@10:` and `glibc@2.35:`, so they are compatible with

- Ubuntu 22.04 and later
- Debian 12 and later
- RHEL 10 and later
- Fedora 36 and later

The cache requires Spack 1.3 or later (`spack/setup-spack@v4`): Spack 1.2 and earlier cannot
read its index, and build from source instead.

To use it, add an environment `spack.yaml` to the root of your own repository

```yaml
spack:
  view: my_view
  specs:
  - python@3.11

  config:
    install_tree:
      root: /opt/spack

  packages:
    all:
      require: 'target=x86_64_v3'  # or 'target=armv8.2a' on arm64 runners
```

and Spack install it in a GitHub Action:

```yaml
name: Build

on: push

jobs:
  example:
    runs-on: ubuntu-22.04
    steps:
    - name: Checkout
      uses: actions/checkout@v7

    - name: Setup Spack
      uses: spack/setup-spack@v4

    - name: Concretize
      run: spack -e . concretize

    - name: Install
      run: spack -e . install

    - name: Run
      run: ./my_view/bin/python3 -c 'print("hello world")'
```

## Caching your own binaries

If you want to cache your own binaries too, there are three steps to take:

1. Use padding in the install root, and add an additional mirror to `spack.yaml`:

   ```yaml
   spack:
     config:
       install_tree:
         root: /opt/spack
         padded_length: 128
     mirrors:
       local-buildcache:
         url: oci://ghcr.io/<username>/spack-buildcache
         signed: false
         access_pair:
           id_variable: GITHUB_USER
           secret_variable: GITHUB_TOKEN

   ```

2. Configure the permissions for `GITHUB_TOKEN`:

   ```yaml
   jobs:
     example:
       runs-on: ubuntu-22.04
       permissions:
         packages: write
   ```

3. Add an extra job step that pushes installed Spack packages to the local
   buildcache:

   ```yaml
   jobs:
     example:
       steps:
       - name: Push packages and update index
         env:
           GITHUB_USER: ${{ github.actor }}
           GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
         run: spack -e . buildcache push --base-image ubuntu:22.04 --update-index local-buildcache
         if: ${{ !cancelled() }}
   ```
   NOTE: Make sure to add `if: ${{ !cancelled() }}`, so that binaries for successfully
   installed packages are available also when a dependent fails to build.

### Caching your own binaries in *private* repos and buildcaches

When your local buildcache is stored in a private GitHub package,
you need to specify the OCI credentials already *before* `spack concretize`.
This is because Spack needs to fetch the buildcache index.

```yaml
env:
  GITHUB_USER: ${{ github.actor }}
  GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

jobs:
  example-private:
    steps:
    - name: Concretize
      run: spack -e . concretize

    - name: Install
      run: spack -e . install

    - name: Push packages and update index
      run: spack -e . buildcache push --base-image ubuntu:22.04 --update-index local-buildcache
```

From a security perspective, do note that the `GITHUB_TOKEN` is exposed to every
job step.

## Contributing

If you want to make more packages available, contribute to
[spack.yaml](spack.yaml).

## Build strategy

Since compiling software in GitHub actions is relatively slow, the stack is
concretized with Spack's default reuse, so binaries already in the cache are
reused and only what changed is built. The stack is rebuilt weekly, on every
push to `main`, and on demand.

Spack does not reuse binaries of versions that have since been deprecated in the
package repository, so the weekly rebuild also replaces those.

## License

This project is part of Spack. Spack is distributed under the terms of both the
MIT license and the Apache License (Version 2.0). Users may choose either
license, at their option.

All new contributions must be made under both the MIT and Apache-2.0 licenses.

See LICENSE-MIT, LICENSE-APACHE, COPYRIGHT, and NOTICE for details.

SPDX-License-Identifier: (Apache-2.0 OR MIT)

LLNL-CODE-811652
