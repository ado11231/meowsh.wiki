## Requirements

* macOS.
* kitty, or the VS Code terminal with `terminal.integrated.enableImages` turned on.
* bash or zsh.
* Rust 1.89 or newer, for `cargo install`.

## Install

```sh
cargo install meowsh
meowsh install
```

* `meowsh install` adds one startup line to your `.bashrc` or `.zshrc`.
* Open a new terminal. The cat appears in a bar at the bottom of the window.

## VS Code

* Open Settings with Cmd + , & search for `enableImages`.
* Tick **Terminal › Integrated: Enable Images**.
* Open a new terminal. Until the setting is on, Meowsh prints a one line reminder & runs your shell as normal.

## Update

```sh
cargo install meowsh
```

* New terminals get the new version. The startup line does not change.

## Remove

```sh
meowsh uninstall
cargo uninstall meowsh
```

* `meowsh uninstall` takes the startup line back out. Your shell settings are otherwise left alone.
