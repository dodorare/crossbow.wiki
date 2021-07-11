### Generate a project

Creator uses [`cargo-generate`](https://github.com/cargo-generate/cargo-generate) to generate a new project. This means that you need to install it before we proceed.

```sh
cargo install cargo-generate
```

Then you can create a new project:

```sh
creator new project-name
# creator new project-name --template bevy
```

All supported templates you can watch [`here`](https://github.com/creator-rs/creator-templates) (each branch = template).

### Project overview

Done! The project has been created. Now let's see what the project consists of.

```toml
# Cargo.toml

[package]
name = "project-name"
version = "0.1.0"
authors = ["nice <nice@email.com>"]
edition = "2018"

[lib]
crate-type = ["lib", "cdylib"]

[dependencies]
creator = "0.3.9"

[package.metadata]
icon = "ic_launcher"
android_res = "res/android"
apple_res = "res/apple"
```

```rust
// lib.rs

#[creator::creator_main]
pub fn main() {
    println!("Hello, project-name!");
}
```

```rust
// main.rs

fn main() {
    project_name::main();
}
```

### Build an application

Let's build and run our first Creator application.

```sh
# cd project-name
creator run android
# if you have an error `unable to find library -lgcc` (appears with NDK 23 beta 3) - try to add this ENV to the command:
RUSTFLAGS="-L/opt/homebrew/lib/gcc/11/gcc/aarch64-apple-darwin20/11.1.0" creator run android
# or
creator run apple
```

When the application will deploy on your device, you can attach logger
```sh
creator log android
```
and you will see the message: `"Hello, project-name!"`