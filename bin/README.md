# Scripts

Small standalone commands that go on your `PATH` (`bashrc` adds this
directory). Retired scripts live in [`deprecated`](deprecated), mostly because
agentic AI now does what they did (see its README).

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
|[fishies](fishies)| Aquarium animation in ASCII art (Asciiquarium with a transparent background) |
|[later](later)| Run a command once, after a delay or at a time of day, with a systemd timer: `later 30m CMD` |
|[lights](lights)| Blinking holiday lights in the terminal |
|[lynx](lynx)| Run `lynx` with a custom user agent and your config |
|[pbcopy](pbcopy)| Copy standard input to the clipboard on macOS, WSL2 and desktop Linux |
|[pbpaste](pbpaste)| Print the clipboard on macOS, WSL2 and desktop Linux |
|[ppp](ppp)| Print `/tmp/buf` (see `ddd` and `yyy`) |
|[pubkey](pubkey)| Print your Ed25519 SSH public key |
|[urlencode](urlencode)| URL-encode arguments or input lines |
|[userdir](userdir)| Print the real downloads or pictures folder (on the Windows side under WSL2) |
|[vic](vic)| Edit a command found in PATH (names the tmux window when inside tmux) |
|[watchcow](watchcow)| Show a new fortune from a cow every 10 seconds |
|[xmas](xmas)| Random, colorful ASCII Christmas animations |
|[yt-transcribe](yt-transcribe)| Download English auto-subtitles for a video into the downloads folder |
|[yyy](yyy)| Copy input to `/tmp/buf` and the clipboard (if `pbcopy` exists) while printing it |
