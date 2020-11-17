# Creator Wiki

This file will cover some of the basics of Android and iOS development with `creator`.

## Android development

## Build with Docker

Pre-requirements:

* Cloned `creator` repository
* Installed [Docker](https://docs.docker.com/get-docker/)
* Installed [adb](https://developer.android.com/studio/command-line/adb) (optional)

To run an example Android application with `docker` you will need to following steps:

Login to docker Github packages by creating a personal token [here](https://github.com/settings/tokens/new) with `read:packages` scope. Then login with the following command (where `GITHUB_USERNAME` is your Github user name and `GITHUB_TOKEN` is you created token):

```sh
docker login -u $GITHUB_USERNAME -p $GITHUB_TOKEN docker.pkg.github.com
```

Run the following command at the root of this project:

```sh
docker run --rm -it -v "$(pwd)/:/src" -w /src/examples/paint docker.pkg.github.com/creator-rs/creator/android creator build --release
```

Install APK on connected Android phone via USB:

```sh
adb install ./target/release/apk/Creator Paint.apk
```

Or transfer APK file `./target/release/apk/Creator Paint.apk` to your phone with any messenger or any file-hosting application.

## Build with installed Android NDK

Pre-requirements:

* Cloned `creator-rs` repository
* Android [SDK](https://developer.android.com/games/sdk) and [NDK](https://developer.android.com/ndk/guides)
* Installed [platform-tools](https://developer.android.com/studio/releases/platform-tools.html)

Install `cargo-creator` tool:

```sh
cargo install cargo-creator
```

Make sure that all Android-related environment variables are set in `PATH`, `ANDROID_SDK_ROOT`, and `ANDROID_NDK_ROOT`. Run this command in the `examples/paint` folder of this project:

```sh
cargo creator build --release
```

## Run it on an Android smartphone

To watch logs of the Android application run this:

```sh
adb logcat RustStdoutStderr:D '*:S'
```
