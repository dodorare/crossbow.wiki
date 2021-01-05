## Build with installed Android NDK

Pre-requirements:

* Installed `creator` command-line tool
* Cloned `creator-rs` repository (for `paint` project example)
* Installed Android [SDK](https://developer.android.com/games/sdk) and [NDK](https://developer.android.com/ndk/guides)
* Installed [platform-tools](https://developer.android.com/studio/releases/platform-tools.html)

Make sure that all Android-related environment variables are set in `PATH`, `ANDROID_SDK_ROOT`, and `ANDROID_NDK_ROOT`.

Install necessary rustup targets by running the following command:

```sh
rustup target add armv7-linux-androideabi aarch64-linux-android i686-linux-android x86_64-linux-android
```

Run this command in the `examples/paint` folder of this project:

```sh
creator build android --release
```

The above command will generate an APK file in `<PROJECT_ROOT>/target/android/release/<EXAMPLE_NAME>.apk` that you can install on your smartphone.

## Run it on an Android smartphone

Go to the root of the project:

```sh
cd ../../
```

Install APK on connected Android phone via USB:

```sh
adb install ./target/android/release/Creator Paint.apk
```

Or transfer APK file `./target/android/release/Creator Paint.apk` to your phone with any messenger or any file-hosting application.

## Watch Android logs

To watch logs of the Android application run this:

```sh
adb logcat RustStdoutStderr:D '*:S'
```
