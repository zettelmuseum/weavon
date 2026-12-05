# weavon

This repository builds a static ARM64 executable of [upstream Weavon](https://github.com/weavon/weavon) for use from Android command-line environments.

## Download

The workflow publishes the executable as a rolling GitHub Release:

- [Download the static Android ARM64 binary](https://github.com/zettelmuseum/weavon/releases/download/android-arm64/weavon)
- [Checksum](https://github.com/zettelmuseum/weavon/releases/download/android-arm64/weavon.sha256)
- [Build information](https://github.com/zettelmuseum/weavon/releases/download/android-arm64/BUILD-INFO.txt)

On the device:

```sh
chmod 755 weavon
./weavon --version
```

## Build

The workflow checks out the current `main` branch of `weavon/weavon` and builds `weavon` for `aarch64-unknown-linux-musl`. This produces a fully static AArch64 executable; it does not depend on glibc or Android's dynamic linker. Its instruction-set architecture is the one used by Android `arm64-v8a` devices.

The build is verified to have no ELF interpreter (`PT_INTERP`), no dynamic library dependencies (`DT_NEEDED`), and at least 16 KiB alignment for every ELF `LOAD` segment. A QEMU smoke test runs `weavon --version` before the file is published.

Cargo registry downloads, Git dependencies, compiled build outputs, and the `cross` executable are cached. The workflow runs on pushes to this repository, can be started manually, and refreshes weekly.
