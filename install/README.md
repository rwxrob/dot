# Install scripts

Here are some installer scripts I've collected and use to build my
workspace images, vms, and such. I often use this as a cheaters way to get common scripts onto Kubernetes nodes and such (in addition to Kubespray, etc.)

## Where to start

Run [`install-core`](install-core) for the base environment, or [`install-all`](install-all) for that plus every group below (Ubuntu only so far). Each step stops the run if it fails, and everything is safe to run again.

The only things that ask you anything are the `sudo` password, **once, at the very start** (it is kept fresh, so a long run never asks again), and the Claude Agent sign-in, which `install-all` saves for last and skips with a note when there is no terminal. Everything else runs unattended. With passwordless `sudo` or a root shell, nothing is asked at all.

| Script | What it installs |
| --- | --- |
| [`install-core`](install-core) | apt packages (including `podman`, `buildah`, `skopeo`), then `yq`, `rumdl`, the latest Go, Neovim and what its config needs (including `ruff`, through [`install-ruff`](ubuntu/install-ruff)), and `bat` |
| [`ubuntu/install-ai`](ubuntu/install-ai) | OpenCode and Claude Agent (signs in through a browser) |
| [`ubuntu/install-tools`](ubuntu/install-tools) | `gh`, `jira`, `dtctl`, `pandoc`, `glow` and `pomo` |
| [`ubuntu/install-containers`](ubuntu/install-containers) | `kubectl`, `helm` and `k9s` |
| [`ubuntu/install-terminal-fun`](ubuntu/install-terminal-fun) | `cowsay`, `fortune`, the fishies aquarium and `neo` |
| [`ubuntu/install-media`](ubuntu/install-media) | `mpv` and `ffmpeg` (through `install-ffmpeg`) |
| [`ubuntu/install-ffmpeg`](ubuntu/install-ffmpeg), [`mac/install-ffmpeg`](mac/install-ffmpeg) | `ffmpeg` alone, with `apt` or `brew` (not part of `install-core`) |

On macOS, `install-core` runs Homebrew, Neovim, [`mac/install-jira-cli`](mac/install-jira-cli) and [`mac/install-sshpass`](mac/install-sshpass) (Ubuntu gets `sshpass` from apt); the other groups are Ubuntu only so far.

Not part of `install-all`, because they are rare or one-off: Chrome, Discord, Docker, Firebase, ngrok, mkdocs, twurl, avahi, conftest, goreleaser, kompose, hyperfine, the [Twitch CLI](ubuntu/install-twitch) and [Incus](ubuntu/install-incus) (virtual machines and containers from the command line, used for Kubernetes labs). Run their `ubuntu/install-*` scripts yourself if you want them. The `ubuntu/homelab` folder is separate, and older.
