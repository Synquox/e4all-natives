# e4all native libraries

This repository builds and publishes the native libraries used by [e4all](https://github.com/Synquox/e4all) ([Modrinth](https://modrinth.com/mod/e4all)).

The native JNI libraries are built with Rust release LTO (`lto = "fat"`, `codegen-units = 1`) and stripped symbols:

- Windows x64 and ARM64 (`windows-x64`, `windows-aarch64`)
- Linux x64 and ARM64 (`linux-x64`, `linux-aarch64`)
- macOS x64 and ARM64 (`macos-x64`, `macos-aarch64`)
- Android ARM64 (`android-arm64-v8a`, Bionic, NDK r27b, API 21)
