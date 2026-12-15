<h1 align="center">meowsh</h1>

<p align="center">
  a pet cat that lives in your terminal. it naps and keeps its own day while you work, and reacts when you type, when a command fails and when a process starts.
</p>

## Contents

* [Start Here](#start-here)
* [Find The Right Page](#find-the-right-page)
* [Common Questions](#common-questions)
* [Project Links](#project-links)

## Start Here

* Install it with `cargo install meowsh`, then run `meowsh install` and open a new terminal. See [[Install]].
* Use kitty or the VS Code terminal, with bash or zsh, on macOS.
* In VS Code, turn on `terminal.integrated.enableImages` first.

## Find The Right Page

| Page | Purpose |
| --- | --- |
| [[Install]] | Requirements, install, update, and remove. |
| [[The Cat's Day\|The-Cats-Day]] | When the cat eats, naps, and sleeps. |
| [[Reactions]] | What the cat notices and how it reacts. |
| [[Terminals]] | Where the cat can live, and where it cannot yet. |
| [[Troubleshooting]] | No cat, a frozen cat, or a cat that does not react. |
| [[Drawing The Cat\|Drawing-The-Cat]] | How the frames are made, for artists and contributors. |

## Common Questions

* **Why is there no cat?** The terminal may not show pictures. In VS Code, turn on `terminal.integrated.enableImages`. See [[Troubleshooting]].
* **Why does the cat not react to commands?** The shell hooks load from the startup line. Run `meowsh install` and open a new terminal.
* **Why did the cat stop moving?** It freezes while its window is in the background, and moves again when you come back.
* **What does meowsh see?** Only the first word of each command and how it ended. No network, no account. See [What Meowsh Sees](Reactions#what-meowsh-sees).
* **Does it work in Warp?** Not yet. Warp loses its input box. See [#30](https://github.com/ado11231/meowsh/issues/30).

## Project Links

* [README](https://github.com/ado11231/meowsh#readme): what meowsh is, with a demo.
* [Changelog](https://github.com/ado11231/meowsh/blob/main/CHANGELOG.md): release notes.
* [Releases](https://github.com/ado11231/meowsh/releases): every version.
* [crates.io](https://crates.io/crates/meowsh): the published Rust package.
* [Issues](https://github.com/ado11231/meowsh/issues): bugs, ideas, and remaining work.
