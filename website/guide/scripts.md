# The install scripts

`install.sh` is a thin orchestrator — it runs the scripts in `scripts/` in order.
Each one is small, `set -euo pipefail`, and safe to run on its own.

## `scripts/homebrew.sh`

Installs Homebrew with the official install script if it is not already present,
makes `brew` available on the current shell, taps and trusts every third-party
`tap` the Brewfile declares (newer Homebrew refuses untrusted taps, which would
stall an unattended run), then runs `brew bundle` against the
[`Brewfile`](/reference/brewfile).

## `scripts/oh-my-zsh.sh`

Installs the Xcode command-line tools and then Oh My Zsh, unattended — it does
not change your shell or launch a nested zsh.

## `scripts/shell.sh`

Copies `scripts/zshrc` to `~/.dotfiles.zsh` (sourced from `~/.zshrc`, once) and
`scripts/tmux.conf` to `~/.tmux.conf` (mouse on, plus a 50,000-line scrollback buffer).
The zsh config sets up Homebrew, nvm and pyenv, defines the `ag` alias for ripgrep
(`rg`) and the `claudio` command (launches Claude Code inside a tmux session for
agent-team split panes), and opens your `~/Workspace` folder (when it exists) on a
new shell. The config is also sourced by `languages.sh` under bash with
`set -euo pipefail`, so it must stay bash-safe.

### Why the tmux scrollback is capped

tmux keeps each pane's history in RAM until the pane closes, and the cost per
line grows as the buffer fills. Measured with 110-character lines in a
200-column pane:

| Scrollback lines | tmux memory per pane |
| ---------------- | -------------------- |
| 20,000           | 26 MB                |
| 50,000           | 133 MB               |
| 200,000          | 1.7 GB               |

The earlier limit of a million lines could take several GB per pane, so a few
agent-team panes filled the Mac's memory. The limit applies to panes opened
after the config loads: run `tmux source-file ~/.tmux.conf` (or restart tmux)
after installing. To free a pane's history without closing it, run
`tmux clear-history`.

## `scripts/languages.sh`

Loads the shell config so nvm and pyenv are available, then installs the latest
Node LTS and the latest stable Python, setting each as the default.

## Running a single step

Because each script stands alone, you can re-run just one part:

```sh
./scripts/homebrew.sh    # re-sync packages from the Brewfile
./scripts/languages.sh   # reinstall the language runtimes
```
