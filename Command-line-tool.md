The **creator** is command-line tool that encapsulats boring stuff of **Android** and **iOS** build/packaging processes and helps mobile developers to create and maintain applications written in **rust** programming language.

## Installation:

```sh
cargo install --git=https://github.com/creator-rs/creator cargo-creator
```

---
***NOTE***

For the correct work of the tool, you need to set up a development environment (ex. install some libraries and tools - such as Android SDK, Android NDK, XCode, etc).
More information about how to set up the environment in the **Android setup** and **iOS setup** wiki pages.

---

## Syntax

```sh
creator <sub-command> [flags] [options]
```


| Sub-command | Description   |
| ------------- | ------------- |
| build | Starts a process of building/packaging/signing of the rust crate |
| run | Executes **build** command and then deploy and launches the application on the device/emulator |
| new | Creates a new Cargo package in the given directory. Project will be ready to build with `creator` |
| log | Attach logger to device with running application |
| help | Prints this message or the help of the given subcommand(s) |

FLAGS:<br />
* -h, --help       Prints help information<br />
* -q, --quiet      No output printed to stdout<br />
* -v, --verbose    A level of verbosity, and can be used multiple times<br />
* -V, --version    Prints version information<br />

OPTIONS:
    -c, --current-dir <current-dir>    The current directory where to run all commands

```sh
creator build <sub-command> [flags] [options]
```


| Sub-command | Description   |
| ------------- | ------------- |
| build | Starts a process of building/packaging/signing of the rust crate |
| run | Executes **build** command and then deploy and launches the application on the device/emulator |
| new | Creates a new Cargo package in the given directory. Project will be ready to build with `creator` |
| log | Attach logger to device with running application |
| help | Prints this message or the help of the given subcommand(s) |