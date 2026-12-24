# Scripts

Small standalone commands that go on your `PATH` (`bashrc` adds this
directory). Retired scripts live in [`deprecated`](deprecated), mostly because
agentic AI now does what they did (see its README).

**Command-line parity.** What the OpenCode agent runs must behave exactly like
the same command typed in your terminal, so the command line in a transcript
is the whole story. [`rg`](rg) and [`files`](files) exist for that: the first
runs the ripgrep OpenCode extracts, with the agent's grep-tool defaults; the
second lists files the way the agent's glob tool does. `RG_RAW=1 rg` is the
stock ripgrep for scripts and plugins that need it. A command you see in an
agent's pipeline (`grep` and `rg` included) is the same as running it as your
user from a shell that is neither interactive nor a login shell, so aliases
and rc files do not apply to it; `bash -c 'COMMAND'` reproduces that.

| Script | Description |
| - | - |
|[ask](ask)| Run `opencode` from `~/.local/share/ask`, continuing the last session |
|[banner](banner)| Colorful text banner in `figlet` futura font |
|[bannerfishies](bannerfishies)| Banner with fishies in TMUX pane |
|[bannerlights](bannerlights)| `lights` in a TMUX pane on top with a banner under it |
|[bannerneo](bannerneo)| Banner with `neo` in TMUX pane |
|[ddd](ddd)| Save standard input to `/tmp/buf` (see `ppp`) |
|[duck](duck)| Search DuckDuckGo in `lynx` and name the TMUX window after the query |
|[figl](figl)| `figlet` with a default font and centering through `lolcat`; offers to clone missing fonts |
|[files](files)| List files with exactly the `rg` arguments the OpenCode agent's glob tool uses |
|[fishies](fishies)| Aquarium animation in ASCII art (Asciiquarium with a transparent background) |
|[later](later)| Run a command once, after a delay or at a time of day, with a systemd timer: `later 30m CMD` |
|[lights](lights)| Blinking holiday lights in the terminal |
|[lynx](lynx)| Run `lynx` with a custom user agent and your config |
|[open](open)| Drop-in for the system `open`: passes options and paths through, adds `https://` to bare URLs |
|[pbcopy](pbcopy)| Copy standard input to the clipboard on macOS, WSL2 and desktop Linux |
|[pbpaste](pbpaste)| Print the clipboard on macOS, WSL2 and desktop Linux |
|[pip](pip)| Run `pip3` where there is no `pip` of its own (a script, so it means the same for agents)|
|[ppp](ppp)| Print `/tmp/buf` (see `ddd` and `yyy`) |
|[pubkey](pubkey)| Print your Ed25519 SSH public key |
|[python](python)| Run `python3` where there is no `python` of its own (a script, so it means the same for agents)|
|[rg](rg)| `rg` (ripgrep) with the OpenCode agent's grep tool defaults and its version of ripgrep; `RG_RAW=1 rg` for stock behavior |
|[urlencode](urlencode)| URL-encode arguments or input lines |
|[userdir](userdir)| Print the real downloads or pictures folder (on the Windows side under WSL2) |
|[vic](vic)| Edit a command found in PATH (names the tmux window when inside tmux) |
|[watchcow](watchcow)| Show a new fortune from a cow every 10 seconds |
|[xmas](xmas)| Random, colorful ASCII Christmas animations |
|[yt-transcribe](yt-transcribe)| Download English auto-subtitles for a video into the downloads folder |
|[yyy](yyy)| Copy input to `/tmp/buf` and the clipboard (if `pbcopy` exists) while printing it |
