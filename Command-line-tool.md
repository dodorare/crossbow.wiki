The **creator** is command-line tool that encapsulats boring stuff of **Android** and **iOS** build/packaging processes and helps mobile developers to create and maintain applications written in **rust** programming language.

### Installation:

```sh
cargo install --git=https://github.com/creator-rs/creator cargo-creator
```

---
***NOTE***

For the correct work of the tool, you need to set up a development environment (ex. install some libraries and tools - such as Android SDK, Android NDK, XCode, etc).
More information about how to set up the environment in the **Android setup** and **iOS setup** wiki pages.

---

### Syntax

```sh
creator <sub-command> [flags] [options]
```


| Sub-command | Description   |
| ------------- | ------------- |
| build | Starts the process of building/packaging/signing of the rust crate  |
| run | Starts the process of building/packaging/signing of the rust crate and then launches the application on the device |
| new | Content Cell  |
| log | Content Cell  |
| help| Prints this message or the help of the given subcommand(s)|