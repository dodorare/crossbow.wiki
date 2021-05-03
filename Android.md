## Build with installed Android NDK

Pre-requirements:

* Installed `creator` command-line tool
* Cloned `creator-rs` repository (for `paint` project example)
* Installed Android [SDK](https://developer.android.com/studio) and [NDK](https://developer.android.com/ndk/guides)
* Installed [platform-tools](https://developer.android.com/studio/releases/platform-tools.html)

For the project to work properly, we need to make sure that Android-related environment variables are set in `PATH`, `ANDROID_SDK_ROOT`, and `ANDROID_NDK_ROOT`.

For that edit __~/.bash_profile__ or __~/.bashrc__ files so they contain those lines:

```
source "$HOME/.cargo/env"
export ANDROID_HOME=$HOME/Android/Sdk
export ANDROID_SDK_ROOT=$HOME/Android/Sdk
export ANDROID_NDK_ROOT=$HOME/Android/Sdk/ndk/22.0.7026061
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
export PATH=$PATH:$ANDROID_HOME/platform-tools
```

Also, we need to make sure we have a java runtime environment (JRE) installed. We need a key tool utility from there.

To make sure it's present type this command: `ls /usr/lib/jvm/default/bin/ | grep keytool`

_But please be aware that your path may vary._ The above path is for arch-based Linux.

If not, install JRE accordingly to your operating system:  
Examples:

* Ubuntu: `sudo apt install default-jdk`
* Manjaro (Arch): `sudo pacman -S jre11-openjdk-headless jre11-openjdk jdk11-openjdk openjdk11-doc openjdk11-src`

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
