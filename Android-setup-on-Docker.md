## Build Android with Docker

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
docker run --rm -it -v "$(pwd)/:/src" -w /src/examples/paint ghcr.io/creator-rs/android creator build android --release
```

Install APK on connected Android phone via USB:

```sh
adb install ./target/android/release/Creator Paint.apk
```

Or transfer APK file `./target/android/release/Creator Paint.apk` to your phone with any messenger or any file-hosting application.