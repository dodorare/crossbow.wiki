# Creator Wiki

## The `creator` command-line tool

The `creator` command-line tool is how developers interact with everything that the Creator project provides.

### Installation

```sh
cargo install --git=https://github.com/creator-rs/creator
```

Please note that for the correct work of the tool, you need to set up a development environment (ex. install some libraries such as `Android SDK`, `Android NDK`, etc).
More information about how to set up the environment in the `Android` and `Apple` wiki pages.

### Here’s how you might use the `creator` tool to build an app:

```sh
cd my-rust-app
creator build android
# or
creator build apple
```

## Build with Docker

Pre-requirements:

* Cloned `creator` repository
* Installed [Docker](https://docs.docker.com/get-docker/)
* Installed [adb](https://developer.android.com/studio/command-line/adb) (optional)

To run an example Android application with `docker` you will need to following steps:

Download the Docker image:

```sh
docker pull ghcr.io/creator-rs/android:latest
```

Run the following command at the root of this project:

```sh
docker run --rm -it -v "$(pwd)/:/src" -w /src/examples/paint ghcr.io/creator-rs/android creator build --release
```

Install APK on connected Android phone via USB:

```sh
adb install ./target/release/apk/Creator Paint.apk
```

Or transfer APK file `./target/release/apk/Creator Paint.apk` to your phone with any messenger or any file-hosting application.