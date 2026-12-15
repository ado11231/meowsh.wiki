Meowsh draws the cat as a picture, so the terminal must be able to show pictures. There is no text version of the cat.

| Terminal | Status |
| --- | --- |
| kitty | Works. The main target. |
| VS Code terminal | Works with `terminal.integrated.enableImages` on. |
| iTerm2, Ghostty, WezTerm | Should work, but untested. See [#17](https://github.com/ado11231/meowsh/issues/17). |
| Warp | Not yet: Meowsh hides Warp's input box. See [#30](https://github.com/ado11231/meowsh/issues/30). |
| macOS Terminal & others with no pictures | Not supported. Meowsh steps aside & your shell runs as normal. |

## tmux & ssh

* There is only ever one cat, & it lives on your own machine.
* tmux & ssh started from a Meowsh window are programs like any other. The cat stays in your window's bar & watches.
* tmux started on its own, & a shell on the far side of ssh, get no cat. Meowsh steps aside there.

## Small Windows

* The bar needs 3 rows, & Meowsh leaves your shell at least 8. In a window shorter than 11 rows the bar hides, & it comes back when the window grows.

## Linux

* Linux is planned for v1.0. See [#16](https://github.com/ado11231/meowsh/issues/16).
