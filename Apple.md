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

## Build Apple app

Now everything is ready to build your application.

To simplify this example we will create a new cargo project by this command:
```sh
cargo new game
cd game/
```

Open `Cargo.toml` and write this:
```toml
[package]
name = "game"
version = "0.0.1"
authors = ["example <example@gmail.com>"]
edition = "2018"

[dependencies]
creator = "0.3"
bevy = { git = "https://github.com/bevyengine/bevy", rev = "61b181a699ed2b450bebc8c14d96c6af55fa41cf" }

[patch.crates-io]
cpal = { git = "https://github.com/MichaelHills/cpal", branch = "mike-ios" }

[package.metadata.android]
[package.metadata.android.manifest]

[package.metadata.apple]
build_targets = ["aarch64-apple-ios", "x86_64-apple-ios"]

[package.metadata.apple.info-plist]
bundle_name = "Game Example"
bundle_identifier = "com.example.game"
bundle_executable = "game"
bundle_development_region = "en"
bundle_version = "1"
bundle_info_dictionary_version = "1.0"
bundle_short_version_string = "1.0"
bundle_package_type = "APPL"
launch_storyboard_name = "launch_storyboard_name"
requires_full_screen = false
supported_interface_orientations = ["portrait"]
```

After this write the following code to `main.rs`:
```rust
use bevy::prelude::*;

#[creator::creator_main]
fn main() {
    println!("Initialization.");
    App::build()
        .add_resource(ClearColor(Color::RED))
        .add_plugins(DefaultPlugins)
        .run();
}
```

Now run build command:
```sh
creator build apple --target=x86_64-apple-ios
```

And if you want to run on the simulator:
```sh
creator run apple --target=x86_64-apple-ios
```
