# Apple setup

## Setup on macOS:

Install `brew`:
```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Install `rust` with `default` option:
```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
# Source binaries
echo 'source $HOME/.cargo/env' >> ~/.zshrc
source ~/.zshrc
# Or for bash
echo 'source $HOME/.cargo/env' >> ~/.bashrc
source ~/.bashrc
```

Install iOS targets:
```sh
# 64-bit targets (real device & simulator):
rustup target add aarch64-apple-ios x86_64-apple-ios
# 32-bit targets (you probably don't need these & nightly only):
rustup target add armv7-apple-ios armv7s-apple-ios i386-apple-ios
```

Install `Xcode` from [App Store](https://apps.apple.com/us/app/xcode/id497799835).

<img alt="Xcode installation" src="https://i.imgur.com/2RhOz1t.png" width="400px"></img>

Install the necessary `Xcode tools` using `Xcode`:
1. Start `Xcode`.
2. Choose `Preferences` from the `Xcode` menu.
3. In the `Locations` panel, find the `Command Line Tools` field.
4. Click on the `Command Line Tools` and select `Xcode` version (you are asked for your Apple Developer login during the install process).

Login with Free Apple Developer/Apple Developer Program account:
1. Start `Xcode`.
2. Choose `Preferences` from the `Xcode` menu.
3. In the `Accounts` panel, click the `+` sign (you are asked for your Apple Developer login during the install process).
4. Click on Apple ID added account and find your name with `(Personal team)` postfix.
5. Click `Download Manual Profiles`.

<img alt="Xcode Sign in" src="https://i.imgur.com/soD5gab.png" width="400px"></img>

Install `cargo-creator`:
```sh
cargo install --git=https://github.com/creator-rs/creator cargo-creator
```
