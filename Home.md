# Creator Wiki

## The `creator` command-line tool

The `creator` command-line tool's goal is to simplify rust-developers lives by encapsulating boring stuff of Android and iOS build processes.

### Installation:

```sh
cargo install --git=https://github.com/creator-rs/creator cargo-creator
```

Please note that for the correct work of the tool, you need to set up a development environment (ex. install some libraries and tools - such as `Android SDK`, `Android NDK`, `XCode`, etc).
More information about how to set up the environment in the `Android` and `Apple` wiki pages.

### Here’s how you might use the `creator` tool to build an app:

```sh
cd my-rust-app
creator build android
# or
creator build apple
```

### To view all commands that `creator` supports:

```sh
creator -h
```