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

### Build an application

Let's build and run our first Creator application.

```sh
# cd project-name
creator run android
```