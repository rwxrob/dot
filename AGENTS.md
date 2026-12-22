# Agent instructions

## General

- Automatically update this AGENTS.md file when new preferences, conventions, or context are established for this repo
- This repo is a model for teaching others how to create and manage their own dot files repos, so favor clarity, portability and good habits over cleverness: explain the why in comments and docs, keep everything personal (identity, keys, machine settings) out of the tracked files and in the untracked, per-machine places this file describes, and keep it easy for a newcomer to read, copy and adapt

## OpenCode global rules

- Rules for every OpenCode session live in `config/opencode/AGENTS.md`, symlinked to `~/.config/opencode/AGENTS.md` by `config/opencode/setup`; keep them generic to all repos, since this root file covers only this one

## OpenCode generic queries

- `bin/ask` (and the `?` alias) always runs from `~/.local/share/ask` so there is one ongoing session
- The standing rules for that session live in `config/opencode/ask/AGENTS.md`, symlinked there by `config/opencode/setup`; edit the repo copy, never the symlink target

## Command-line parity with OpenCode

- Nothing OpenCode runs may behave differently from the same command typed in a terminal, so the command line in a transcript is the whole story; fix any difference here in the dotfiles (`PATH`, `bin/` wrappers, config), never by asking the agent to work around it
- Never set anything only for OpenCode sessions (environment variables, `PATH` entries, aliases, functions); `bashrc` builds one environment for both
- `bin/rg` makes a terminal `rg` run the ripgrep OpenCode extracts under `~/.cache/opencode/bin/ripgrep` with the agent's grep-tool defaults (`--no-config --hidden --no-messages --glob='!**/.git/**'`); `RG_RAW=1 rg` is the stock behavior, and scripts or plugins that need it must say so
- `bin/files` lists files exactly as the agent's glob tool does; it sets `RG_RAW=1` because the agent's glob tool has none of the `rg` wrapper's defaults
- `bashrc` only appends OpenCode's ripgrep directory to `PATH`, so it never comes before `bin/rg`; the wrapper finds the real ripgrep itself and must never run itself
- The agent's `grep` and `glob` tools are not command lines, so the 100-result cap and 30-second timeout are the one thing a terminal does not reproduce; say so in the scripts' headers instead of faking it
- New wrappers that exist only to match the agent belong in `bin/` and need a header that says exactly which agent behavior they copy

## Always-on formatters

- General rule: the dotfiles and every tool set up by them always match OpenCode's defaults for `"formatter": true`; when a formatter, its flags or its program differ between the editor, a script, an installer or `check` and OpenCode's default, change ours, never OpenCode's
- Formatters stay on for every agent edit, so code arrives formatted consistently and can be read as structure, not style; `config/opencode/opencode.jsonc` just sets `"formatter": true`
- OpenCode's built-in formatters are the reference and the dotfiles follow them, never the reverse: do not add, replace or disable built-ins in `opencode.jsonc`; change the editor (`config/vim/vimrc`) when it disagrees
- The ones that apply here are `shfmt -w` (shell), `gofmt -w` (Go) and `ruff format` (Python, only in a project with a Ruff configuration); the editor's ALE fixers and `g:go_fmt_command` use the same
- Perl (`perltidy`) and Markdown (`rumdl`) have no OpenCode default (its `prettier` runs only in a project that depends on it), so they are the editor's own choice and agents do not format them
- OpenCode V2 runs no language servers or linters (it accepts `lsp` config and ignores it), so linting is done by running the project's own commands (`./check` here), never assumed from the editor's ALE linters
- OpenCode skips a formatter without a word when its program is missing, so `./check` fails for each one that is not installed; keep its list in step with the defaults above
- `config/vim/rumdl.toml` uses sentence case for headings, so a proper noun must be in `ignore-words` or the formatter lowercases it; add the word when a heading loses a capital
- Formatting on agent writes has not been confirmed end to end: a test in a session started before this config showed no change; verify in a fresh session (write a messy `.sh` and look at it) before relying on it

## Quiet terminals

- New terminal sessions print no login messages: `config/bash/setup` links `config/bash/hushlogin` to `~/.hushlogin`, and startup files should add no chatter of their own

## OpenCode windows in tmux

- In the tmux `w` list, 🤖 marks an OpenCode window and 🔔 one waiting on a response; the 🔔 is tmux's bell flag, rung by the `config/opencode/plugins/tmux-bell` CLI plugin (linked by `config/opencode/setup`)
- The plugin rings only for the session a window is showing (and its subagents), because every window hears every session's events and windows in one directory share tabs

## GitHub user and repo location

- Never assume the login name (`$USER`) is the GitHub user or that the repo is under `~/repos/github.com/<user>/dot`
- `config/bash/setup` records `GITUSER` and `DOTFILES` once in `~/.config/dot/env` (machine-local, never committed); `bashrc` sources it and only falls back to `$USER` if it is missing
- The time zone is asked for during `config/bash/setup` (default: previous answer, else the computer's) and stored as `TZ` in that same env file; never hardcode it in `bashrc`
- Author-specific bash settings (aliases, service IDs, `owncomp`) live in `config/bash/personal`, sourced automatically from `$DOTFILES`; keep `bashrc` generic. Color themes, the prompt, `PATH` and `set -o vi`, `CFLAGS`, `LC_COLLATE` and the Go settings (all intentional for everyone) stay in `bashrc`
- Git `user.name` and `user.email` are personal: `config/git/setup` asks for them (defaults: previous answer, then GitHub via `gh`) and writes them to the untracked `~/.gitconfig`; never commit an identity to the repo. `gh`'s `config.yml` has no identity settings
- Commit signing is SSH-based and configured per machine by `config/git/setup` (finds `~/.ssh/id_*.pub`, writes `user.signingkey`, `gpg.format`, `commit.gpgsign` and an `allowed_signers` file); it merges into an existing `~/.gitconfig` and only fills in missing keys, so working signing and deliberate choices are never overwritten; never hardcode a key path in the repo or commit a private key. Anything that changes keys or GitHub (create key, add passphrase, register signing key) only happens after a yes at a terminal
- If `gh` lacks `admin:ssh_signing_key`, `config/git/setup` offers to request it and register the key
- There is no `SCRIPTS` variable: `bashrc` puts `$DOTFILES/bin` on `PATH`, and scripts that need their own directory find it with `realpath "$0"`; never reintroduce `$SCRIPTS` or depend on `~/Scripts`
- New repos start on `main` (`config/git/setup` sets `init.defaultBranch`), and `gh new NAME` makes them private and clones them, without a README (`ghnew` in bash also changes into the clone)
- GitHub shortcuts are `gh` aliases in `config/gh/config.yml` (`gh new`, `gh ls`, `gh del`, `gh mood`, `gh squash`, `gh protect`), not shell aliases; a shell function only where the directory must change. `gh del` must always ask for confirmation, and an alias must not reuse a built-in command name
- Scripts and `gh` aliases that need the GitHub owner should ask `gh api user -q .login` or use `$GITUSER`, not `$USER`

## Cryptography

- Assume post-quantum algorithms are needed for everything: choose a post-quantum or hybrid option (such as `mlkem768x25519-sha256` or `ssh-mldsa44-ed25519`) wherever the tools and services in use support it, never generate RSA keys, and never turn a post-quantum default off
- The preferred key exchange is the ML-KEM-768 + X25519 hybrid (`mlkem768x25519-sha256` in SSH, `X25519MLKEM768` in TLS)
- Where there is no usable post-quantum option yet, use the best classical one (Ed25519) and say plainly that it is not quantum-safe

## Pruning

- Prune conservatively: move retired scripts to `bin/deprecated/` (off `PATH`) instead of deleting them, and remove their rows from `bin/README.md`
- The Twitch scripts are retired; nomadirl replaces them, so do not add Twitch tooling back, except the official Twitch CLI (`install-twitch`), which is for working with the Twitch API

## Checks and repo rules

- Run `./check` before committing; it must pass (syntax, `shellcheck` errors, `rumdl`, and the rules it enforces). `git add` new files first, since it only sees what git knows about
- Never create a dependency on anything a standard Ubuntu or macOS machine lacks, unless it is absolutely necessary; if bash or POSIX `sh` (with the standard tools) can do the job, use that, not Perl, Python, Ruby or anything installed from elsewhere. A script that needs an extra tool must say so, and the tool gets its own `install-*` script
- Perl is discouraged: write new scripts in bash or POSIX `sh`, and `sed` and `awk` are acceptable. Only `fishies` and `xmas` (and `bin/deprecated/`) stay in Perl on purpose
- In bash scripts (`#!/usr/bin/env bash`), always use the safer `[[` and `]]` instead of `[` and `]`; POSIX `sh` scripts have no `[[`, so they keep `[` and `]`, and vendored upstream files (like `config/docker/completion`) stay as they came
- Never use `CDPATH`; `cdd` in `config/bash/bashrc` (roots in `$CDD`) does that job without changing plain `cd`
- Paths use lowercase `repos`, never `Repos` (macOS ignores the difference, Linux does not)
- Use `#!/usr/bin/env bash` (`/usr/bin/bash` does not exist on macOS)
- CPAN modules go in `~/perl5` (never `sudo cpan`); what `fishies` needs is installed by `install/{ubuntu,mac}/install-fishies`
- `figl` (used by `banner`) needs the fonts in `$REPOS/github.com/rwxrob/fonts`; the `install-fishies` scripts clone it if missing, and `figl` asks before cloning it at a terminal; scripts that use those fonts run `figl </dev/null` first, before drawing anything
- `pbcopy` and `pbpaste` are scripts in `bin/` (not aliases, so scripts can use them) for macOS, WSL2, Wayland and X11; on macOS they pass straight through to the system ones
- `install/ubuntu/install-most-stuff-with-apt` runs only apt; anything from another source gets its own `install-*` script, which `install/install-core` (the entry point that picks the route for macOS or Ubuntu) or one of the group scripts runs; `install-all` runs the core and the groups, and `yq` is never installed from apt (apt's is a different program)
- Installers must not stop and ask halfway: use `-y` on apt, never depend on `gh` being signed in, and have long installs source `install/keep-sudo` so the `sudo` password is asked once at the start; anything that needs the person (like the Claude sign-in) goes last and is skipped without a terminal
- Every script in `bin/` is executable and has exactly one row in `bin/README.md`
- Scripts that need the Downloads or Pictures folder ask `userdir`, because under WSL2 they are on the Windows side (possibly in OneDrive) while `$DOWNLOADS` and `$PICTURES` hold the Linux defaults (`config/wsl/setup` links `~/Downloads` to the Windows folder; never replace a real `~/Downloads`)
- OneDrive pictures only count when OneDrive is installed (its program exists, not merely a leftover folder or setting); without it `userdir` takes a Pictures folder that actually has pictures
- Lint and format Markdown with `rumdl` (config in `config/vim/rumdl.toml`)

## Vim

- `vimrc` downloads missing plugins at startup (vim-plug), except when Git starts the editor (`$GIT_EXEC_PATH`), so Git's variables cannot leak into the clones; `init.lua` must still load cleanly before its plugins exist
- When Neovim is missing, Vim asks once whether to install it and keeps the answer in `~/.config/dot/neovim-answer` (machine-local, never committed); a failed install forgets the answer, and nothing installs without a yes
- Neovim and its dependencies are installed only by `install/{ubuntu,mac}/install-nvim` (which that prompt runs); add new editor dependencies there. On Ubuntu, Neovim and `tree-sitter-cli` come from official releases, never apt, because `nvim-treesitter` needs newer versions

## WSL

- `config/wsl/setup` acts only on WSL2 (`WSL2` in `/proc/sys/kernel/osrelease`) and silently does nothing elsewhere, including WSL1; do not loosen this to a `microsoft` match
- `config/wsl/wslconfig` is the source for `%USERPROFILE%\.wslconfig`; `config/wsl/setup` copies it (never a link; a differing file is backed up first), so keep any host settings worth keeping in the repo copy
- `bashrc` drops the Windows folders from `PATH` under WSL2 for speed; never add them back. Add a Windows program with an `expose` line in `config/wsl/setup` (a link in `~/.local/bin`)
- Setup never runs `wsl --shutdown`; it stops every running distribution, so leave that to the person at the keyboard

## WezTerm

- Under WSL, WezTerm is the Windows program: `config/wezterm/setup` copies `wezterm.lua` to `%USERPROFILE%\.wezterm.lua` (never a link into WSL; a differing file is backed up first) and installs missing fonts on the Windows host for the current user only, without administrator rights; rerun it after editing `wezterm.lua`
- One `wezterm.lua` serves every OS; guard OS-specific settings (shell path, window position) with `wezterm.target_triple`

## Streaming and clips

- Clips are always portrait with two regions: my face on top and the relevant section of the screen on the bottom; judge terminal font size and OBS layout for phone readability with that in mind

## Commits

- Never add `Co-authored-by: Copilot` or any Copilot trailer to commits
- Never add any AI co-authorship trailers to commit messages
