# Release

The compiler pin is [`rust-toolchain.toml`](../rust-toolchain.toml): nightly with `rust-src` and `llvm-tools`. `cargo build --release` uses the prebuilt standard library. `make release` rebuilds `std` with the `dist` profile.

## Local builds

On macOS arm64:

```sh
make release TARGET=aarch64-apple-darwin
make install TARGET=aarch64-apple-darwin
```

`make install` copies `target/$TARGET/dist/fz` to `~/.local/bin/fz` and, on Darwin, ad-hoc signs that copy.

`make release` also runs the tests and copies the program to the name that the release archives use.

On Linux it links the static Crabc libc pinned in [`tasks/crabc.lock.json`](../tasks/crabc.lock.json). Buildlib checks what was linked and writes a receipt beside the program. The tests run against the same libc. This needs `mold`, Python 3, a C compiler and a host of the target's architecture. To move the pin, replace both rows with a newer Crabc release's archives.

## Published archives

The workflow is manual and runs only on the default branch. It builds macOS arm64, Linux x86_64 musl, and Linux arm64 musl. It runs `make release`, tests included, for all three. It then publishes prerelease `release-<commit-sha>` with `SHA256SUMS` and the macOS arm64 and two static Linux zips named in the [installation instructions](../README.md).
