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

Install `Xcode` from [App Store](https://apps.apple.com/us/app/xcode/id497799835).

<img alt="Xcode installation" src="https://i.imgur.com/2RhOz1t.png" width="400px"></img>

Install the necessary `Xcode tools` using `Xcode`:
1. Start `Xcode`.
2. Choose `Preferences` from the `Xcode` menu.
3. In the `General panel`, click `Downloads`.
4. On the `Downloads` window, choose the `Components` tab.
5. Click the Install button next to `Command Line Tools` (you are asked for your Apple Developer login during the install process).
