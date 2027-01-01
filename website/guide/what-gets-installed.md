# What gets installed

`./install.sh` provisions a fresh macOS machine end to end: the **Homebrew**
package manager, a set of **command-line tools**, the **Oh My Zsh** shell
framework and config, a curated set of **desktop applications**, and the **Node**
and **Python** toolchains.

Every package except Homebrew and Oh My Zsh (which the install scripts bootstrap
first) is declared in the [`Brewfile`](/reference/brewfile) and applied with
`brew bundle`. To add or remove a package, edit that file and re-run
`brew bundle`.

## 🍺 Homebrew

- **[Homebrew](https://brew.sh/)** <img src="/images/tools/homebrew.png" width="18" align="top" /> — the macOS package manager that installs everything on this page. Formulae (`brew`) are command-line tools; casks (`cask`) are GUI applications.

## ⌨️ Developer command-line tools

Installed as Homebrew **formulae**.

- **[Atlassian CLI](https://developer.atlassian.com/cloud/acli/)** <img src="/images/tools/atlassian.png" width="18" align="top" /> — Jira and Confluence from the terminal (`acli`). Installed from the official `atlassian/acli` tap.
- **[Git](https://git-scm.com/)** <img src="/images/tools/git.png" width="18" align="top" /> — distributed version control.
- **[GitHub CLI](https://cli.github.com/)** <img src="/images/tools/github.png" width="18" align="top" /> — GitHub from the terminal (`gh`): pull requests, issues and repositories.
- **[GitLab CLI](https://gitlab.com/gitlab-org/cli)** <img src="/images/tools/gitlab.png" width="18" align="top" /> — GitLab from the terminal (`glab`): merge requests, issues and pipelines.
- **[Jq](https://jqlang.org/)** <img src="/images/tools/jq.png" width="18" align="top" /> — command-line JSON processor for slicing, filtering and transforming JSON.
- **[Mitmproxy](https://mitmproxy.org/)** <img src="/images/tools/mitmproxy.png" width="18" align="top" /> — interactive HTTPS proxy for inspecting and debugging HTTP(S) traffic (`mitmproxy`, `mitmweb` and `mitmdump`). Command-line tool, but installed as a Homebrew cask (its only distribution).
- **[Ripgrep](https://github.com/BurntSushi/ripgrep)** 🔍 — extremely fast recursive search (`rg`) that respects `.gitignore`.
- **[ShellCheck](https://www.shellcheck.net/)** 🐚 — static analysis for shell scripts; `npm run check` uses it to lint `install.sh` and `scripts/*.sh`.
- **[Terraform](https://developer.hashicorp.com/terraform)** <img src="/images/tools/terraform.png" width="18" align="top" /> — infrastructure as code; provisions and manages cloud resources declaratively. Installed from the official `hashicorp/tap`.
- **[Terragrunt](https://terragrunt.gruntwork.io/)** <img src="/images/tools/terragrunt.png" width="18" align="top" /> — thin wrapper around Terraform that keeps configurations DRY across environments.
- **[Tmux](https://github.com/tmux/tmux)** <img src="/images/tools/tmux.png" width="18" align="top" /> — terminal multiplexer: splits the terminal into panes and keeps sessions alive; powers the `claudio` command and the Claude Code agent-team split-pane workflow.

- **☁️ Cloud CLIs**
  - **[AWS CLI](https://aws.amazon.com/cli/)** <img src="/images/tools/aws.png" width="18" align="top" /> — Amazon Web Services command-line interface.
  - **[Azure CLI](https://learn.microsoft.com/cli/azure/)** <img src="/images/tools/azure.png" width="18" align="top" /> — Microsoft Azure command-line interface.

- **🔄 Version managers**
  - **[nvm](https://github.com/nvm-sh/nvm)** <img src="/images/tools/nodejs.png" width="18" align="top" /> — Node Version Manager; install and switch between Node.js versions.
  - **[pyenv](https://github.com/pyenv/pyenv)** <img src="/images/tools/python.png" width="18" align="top" /> — Python version manager; install and switch between Python versions.

## 🐳 Developer tools

Installed as Homebrew **casks**.

- **[Cursor](https://cursor.com/)** <img src="/images/tools/cursor.png" width="18" align="top" /> — AI-first code editor (a Visual Studio Code fork).
- **[DBeaver](https://dbeaver.io/)** <img src="/images/tools/dbeaver.png" width="18" align="top" /> — universal database client; browse schemas, run SQL and inspect data. Installed as the free Community Edition.
- **[Docker Desktop](https://www.docker.com/products/docker-desktop/)** <img src="/images/tools/docker.png" width="18" align="top" /> — builds, runs and manages Docker containers locally.
- **[iTerm2](https://iterm2.com/)** <img src="/images/tools/iterm2.png" width="18" align="top" /> — feature-rich terminal emulator for macOS.
- **[Postman](https://www.postman.com/)** <img src="/images/tools/postman.png" width="18" align="top" /> — API client for building and testing HTTP requests.
- **[Visual Studio Code](https://code.visualstudio.com/)** <img src="/images/tools/vscode.png" width="18" align="top" /> — extensible code editor.

## 📱 Mobile development

The toolchain for building and testing React Native / Expo apps on iOS and
Android. A mix of Homebrew **formulae** (Bitrise CLI, CocoaPods, Maestro,
Watchman) and **casks** (Android Studio, Zulu JDK 17).

- **[Android Studio](https://developer.android.com/studio)** 🤖 — Android IDE, SDK manager and emulators.
- **[Bitrise CLI](https://github.com/bitrise-io/bitrise)** 🔄 — runs Bitrise CI workflows locally (`bitrise`).
- **[CocoaPods](https://cocoapods.org/)** 📦 — dependency manager for iOS (Cocoa) projects (`pod`).
- **[Maestro](https://maestro.dev/)** 🎭 — mobile UI test automation for iOS simulators and Android emulators. Installed from the official `mobile-dev-inc/tap` tap.
- **[Watchman](https://facebook.github.io/watchman/)** 👀 — file watcher used by React Native and the Metro bundler.
- **[Zulu JDK 17](https://www.azul.com/downloads/?package=jdk)** ☕ — Azul's OpenJDK 17 build, the Java version Android builds need (cask `zulu@17`).

## 🤖 AI — models, assistants & coding agents

A mix of Homebrew **formulae** (apfel, codeburn, ollama, opencode) and **casks** (the rest).

- **Local model runtimes**
  - **[apfel](https://apfel.franzai.com)** 🍏 — Apple Intelligence from the command line, with an OpenAI-compatible API server.
  - **[ollama](https://ollama.com/)** 🦙 — runs open large language models locally (Llama, Gemma, Qwen and more), with an OpenAI-compatible API server. Start the background service with `brew services start ollama`.

- **Terminal coding agents**
  - **[Claude Code](https://claude.com/product/claude-code)** <img src="/images/tools/claude.png" width="18" align="top" /> — Anthropic's agentic coding tool for the terminal.
  - **[Codex](https://github.com/openai/codex)** <img src="/images/tools/codex.png" width="18" align="top" /> — OpenAI's command-line coding agent.
  - **[Opencode](https://opencode.ai/)** <img src="/images/tools/opencode.png" width="18" align="top" /> — model-agnostic AI coding agent for the terminal (works with Claude, GPT, Gemini or local models). Installed from the `anomalyco/tap` tap.

- **Desktop apps**
  - **[ChatGPT](https://chatgpt.com/)** <img src="/images/tools/openai.png" width="18" align="top" /> — OpenAI's ChatGPT desktop app.
  - **[Claude](https://claude.ai/)** <img src="/images/tools/claude-ai.png" width="18" align="top" /> — Anthropic's Claude desktop app.
  - **[Codex app](https://openai.com/codex)** <img src="/images/tools/codex.png" width="18" align="top" /> — OpenAI's Codex desktop app.
  - **[Opencode desktop](https://opencode.ai/)** <img src="/images/tools/opencode.png" width="18" align="top" /> — the opencode desktop client.

- **Usage & analytics**
  - **[Codeburn](https://codeburn.app/)** <img src="/images/tools/codeburn.png" width="18" align="top" /> — shows where your AI coding tokens go, broken down by task, tool, model and project.

## 🐚 Shell — Oh My Zsh

- **[Oh My Zsh](https://ohmyz.sh/)** <img src="/images/tools/oh-my-zsh.png" width="18" align="top" /> — community framework for managing your zsh configuration (themes, plugins, sensible defaults).
- **The dotfiles zsh config** (`~/.dotfiles.zsh`) <img src="/images/tools/zsh.png" width="18" align="top" /> — loads Homebrew, initialises **nvm** (with automatic `.nvmrc` switching) and **pyenv**, defines the `ag` alias for ripgrep and the `claudio` command (Claude Code inside a fresh tmux session), and opens your `~/Workspace` (when it exists) on every new shell. A tmux config (`~/.tmux.conf`: mouse on, 50,000-line scrollback) is installed alongside it. See [The install scripts](/guide/scripts).

## 🌐 Browsers

Installed as Homebrew **casks**.

- **[Google Chrome](https://www.google.com/chrome/)** <img src="/images/tools/chrome.png" width="18" align="top" /> — web browser.

## 💬 Messaging & communication

Installed as Homebrew **casks**.

- **[Discord](https://discord.com/)** <img src="/images/tools/discord.png" width="18" align="top" /> — voice, video and text chat for communities.
- **[Microsoft Teams](https://www.microsoft.com/microsoft-teams/)** <img src="/images/tools/msteams.png" width="18" align="top" /> — team chat, calls and meetings.
- **[Slack](https://slack.com/)** <img src="/images/tools/slack.png" width="18" align="top" /> — team messaging.
- **[WhatsApp](https://www.whatsapp.com/)** <img src="/images/tools/whatsapp.png" width="18" align="top" /> — messaging desktop app.
- **[Zoom](https://zoom.us/)** <img src="/images/tools/zoom.png" width="18" align="top" /> — video conferencing.

## 🧰 Productivity & utilities

Installed as Homebrew **casks**.

- **[1Password](https://1password.com/)** <img src="/images/tools/1password.png" width="18" align="top" /> — password manager and secure vault.
- **[1Password CLI](https://developer.1password.com/docs/cli/)** <img src="/images/tools/1password.png" width="18" align="top" /> — `op`, 1Password from the command line; injects secrets into scripts and tools (pairs with the desktop app's CLI integration).
- **[Clipy](https://clipy-app.com/)** <img src="/images/tools/clipy.png" width="18" align="top" /> — lightweight clipboard-history manager.
- **[Dropbox](https://www.dropbox.com/)** <img src="/images/tools/dropbox.png" width="18" align="top" /> — cloud file storage and sync.
- **[LibreOffice](https://www.libreoffice.org/)** <img src="/images/tools/libreoffice.png" width="18" align="top" /> — free, open-source office suite: Writer, Calc, Impress and Draw.
- **[Microsoft Office](https://www.microsoft.com/microsoft-365)** <img src="/images/tools/microsoft.png" width="18" align="top" /> — office suite: Word, Excel, PowerPoint, Outlook and OneNote.
- **[Rectangle](https://rectangleapp.com/)** <img src="/images/tools/rectangle.png" width="18" align="top" /> — window manager; snap and resize windows with keyboard shortcuts.

## 🎵 Media

Installed as a Homebrew **cask**.

- **[Spotify](https://www.spotify.com/)** <img src="/images/tools/spotify.png" width="18" align="top" /> — music streaming.

## 🟢 Language toolchains

After Homebrew, `languages.sh` sets up the language runtimes through their
version managers:

- **[Node.js](https://nodejs.org/)** <img src="/images/tools/nodejs.png" width="18" align="top" /> — the latest LTS via **nvm**, set as the default.
- **[Python](https://www.python.org/)** <img src="/images/tools/python.png" width="18" align="top" /> — the latest stable release via **pyenv**, set globally.

See [Version managers](/guide/version-managers) for how these work day to day.
