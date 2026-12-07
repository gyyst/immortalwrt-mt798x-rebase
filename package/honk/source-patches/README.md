# honk source patches

`.github/workflows/build-firmware.yml` clones daeuniverse/honk at the tag pinned
in `../Makefile` and applies every `*.patch` in this directory with
`git apply` before compiling `honk-core`.

These are not OpenWrt package patches. honk is compiled in CI, not by the
OpenWrt build, and `../Makefile` replaces `Build/Prepare` with a plain
untar, so standard `../patches/*.patch` files would never be applied.
