# Unix/Linux dotfiles, scripts, and stuff

Pilfer at your own peril. If you are thinking of following, just know I commit to main about once every three days, if I had several commits I will put them in a draft PR to avoid blowing followers away with commit notifications.

Don't forget to install [fonts](https://github.com/rwxrob/fonts) as well if you want to use everything in here.

## What's here

| Directory             | What it is                                                                                                                                              |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`config/`](config)   | Configuration, one directory per tool ([`bash`](config/bash), [`vim`](config/vim), [`tmux`](config/tmux), [`git`](config/git), ...), most with a `setup` |
| [`install/`](install) | `install-*` scripts that install tools ([`mac`](install/mac), [`ubuntu`](install/ubuntu), [`redhat`](install/redhat), [`windows`](install/windows))     |
| [`bin/`](bin)         | Small standalone commands, indexed in [`bin/README.md`](bin/README.md); the `bashrc` setup adds them to your `PATH` automatically                       |

Nothing in the repo is a hidden file. Files like [`config/bash/bashrc`](config/bash/bashrc) are plain names so they show up in `ls`, and each tool's `setup` script creates the dotted symlink in `$HOME` (`~/.bashrc`, `~/.tmux.conf`, ...).

To link everything into place run [`./setup`](setup) from the repo root. A tool whose `setup` fails (usually because the tool is not installed) is reported at the end and never stops the others. To set up just one tool run `./setup` inside its directory, for example [`config/vim/setup`](config/vim/setup).

These are not part of [`./setup`](setup): [`cowsay`](config/cowsay), [`fortunes`](config/fortunes) and [`obs`](config/obs) are just files to use or copy.

## Where things live

- [`bashrc`](config/bash/bashrc) finds this repo through `$DOTFILES` and puts [`$DOTFILES/bin`](bin) on your `PATH`. Nothing depends on a `~/Scripts` directory or a `$SCRIPTS` variable.
- Under WSL2, `bashrc` drops the Windows folders from `PATH`, because searching them made shells and prompts slow. Windows commands are rarely needed here, so each one is added explicitly by [`config/wsl/setup`](config/wsl/setup). See [why](config/wsl/README.md#windows-commands-are-added-one-at-a-time).
- Machine-specific values (`GITUSER`, `DOTFILES`, `TZ`) are written once by [`config/bash/setup`](config/bash/setup) to `~/.config/dot/env`, which is never committed. Git identity and signing keys are set by [`config/git/setup`](config/git/setup) into your untracked `~/.gitconfig`.
- Author-specific bash settings live in [`config/bash/personal`](config/bash/personal). Fork the repo and edit that file to make it yours; [`bashrc`](config/bash/bashrc) stays generic.
- Repositories are expected under lowercase `~/repos` (`~/repos/github.com/<user>/dot`), and `CDPATH` is never used anywhere.

## Operating system preference

Everything in this repo will work on any Unix or Linux system once the dependencies are satisfied. As for host workstation operating systems I personally prefer the following in order:

1. macOS (Unix)
2. WSL2 with `wslu` (Linux)
3. Linux Mint Cinnamon

Note that much of this repo content will also work with Git-Bash, Cygwin, and MinGW but not all.

When I use Windows, it is with one of two setups:

- VS Code with Git Bash
- WSL2 running Ubuntu, so the [Ubuntu install scripts](install/ubuntu) and the configurations in [`config/`](config) apply, with [WezTerm](https://wezterm.org) installed on Windows and opening Bash in WSL (see [`config/wezterm`](config/wezterm))

Under WSL2, [`config/wsl/setup`](config/wsl/setup) copies [`wslconfig`](config/wsl/wslconfig) to `%USERPROFILE%\.wslconfig`, which turns on mirrored networking (Windows 11 22H2 or later) so `localhost` works in both directions. An existing file that differs is backed up and replaced. Apply changes with `wsl --shutdown`, which stops everything running in WSL; read [why and what to expect](config/wsl/README.md) first.

## Core dependencies

Before running any [`install-*`](install) script make sure the system has:

- `/bin/sh` (POSIX 2018, no `ksh`-isms)
- `git`
- `curl`
- `uname`

The scripts stick to bash, POSIX `sh` and the standard tools (`sed`, `awk`, `grep`, `tr`, etc.) that every Ubuntu and macOS machine has. `perl` is discouraged: only `fishies`, `xmas`, `pae`, `ppae` and `ppie` still use it (it comes with `git` anyway).

In true Unix fashion, many of the scripts in [`bin/`](bin) depend on one another and on the tools the [`install-*`](install) scripts provide.

## Installing tools

[`install/install-core`](install/install-core) installs the base environment the config expects, choosing the route for the system: on macOS it runs [`install/mac/install-most-stuff-with-brew`](install/mac/install-most-stuff-with-brew) and then the Neovim installer; on Ubuntu it runs [`install/ubuntu/install-most-stuff-with-apt`](install/ubuntu/install-most-stuff-with-apt) for what apt provides, then the installers for `yq`, `rumdl`, Go, Neovim and `bat`. [`install/install-all`](install/install-all) adds the optional groups described in [`install/README.md`](install/README.md). The other [`install-*`](install/ubuntu) scripts there install a single tool from its latest official release.

## Scripts over functions and aliases

Even a one-line script works anywhere: as a Vim filter, pipeline text transformation, and interactive command. _Functions cannot be called universally from other executables._ In fact, the _only_ time a function should ever be used is when the state of the current shell needs to change, such as changing the current working directory (see the `clone` and `cdd` functions in [`config/bash/bashrc`](config/bash/bashrc)).

Aliases are nice to same typing on the command line, but that is the only place they should ever be used. Very often an alias is better as a one-line script.

### The `cdd` function

`cdd NAME` changes into the first directory called `NAME` (or whose name contains it, ignoring case) found below the roots in `$CDD`, a `PATH`-like list set in [`config/bash/personal`](config/bash/personal). It is a function because only a function can change your directory, and unlike `CDPATH` it never changes plain `cd`, so scripts are unaffected. Hits are cached; `cdd -f NAME` searches again. See the comment above `cdd` in [`bashrc`](config/bash/bashrc) for the details.

## Checking changes

Run [`./check`](check) before committing. It changes nothing and checks shell syntax, `shellcheck` errors, Markdown (with `rumdl`) and a few repo rules, such as every script in [`bin/`](bin) having a row in [its index](bin/README.md). It needs `shellcheck` and `rumdl`.

## More info

Have questions about any of this? Come ask them on my [Twitch live stream](https://twitch.tv/rwxrob), or watch my videos, which you can search in my [videos repo](https://github.com/rwxrob/videos).
