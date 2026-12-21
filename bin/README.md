# Scripts

Small standalone commands that go on your `PATH` (`bashrc` adds this
directory). Retired scripts live in [`deprecated`](deprecated).

| Script | Description |
| - | - |
|[ask](ask)| Run `opencode` from `~/.local/share/ask`, continuing the last session |
|[banner](banner)| Colorful text banner in `figlet` futura font |
|[bannerfishies](bannerfishies)| Banner with fishies in TMUX pane |
|[bannerlights](bannerlights)| `lights` in a TMUX pane on top with a banner under it |
|[bannerneo](bannerneo)| Banner with `neo` in TMUX pane |
|[batc](batc)| Find command in PATH and send to `bat` |
|[checkurls](checkurls)| Check for broken URLs in web sites |
|[ddd](ddd)| Save standard input to `/tmp/buf` (see `ppp`) |
|[duck](duck)| Search DuckDuckGo in `lynx` and name the TMUX window after the query |
|[echon](echon)| Print a string N times without a newline |
|[figl](figl)| `figlet` with a default font and centering through `lolcat`; offers to clone missing fonts |
|[fishies](fishies)| Aquarium animation in ASCII art (Asciiquarium with a transparent background) |
|[grepall](grepall)| Search all files below here, ignoring case and skipping `.git` |
|[landscape](landscape)| Open the CNCF landscape |
|[later](later)| Run a command once, after a delay or at a time of day, with a systemd timer: `later 30m CMD` |
|[lights](lights)| Blinking holiday lights in the terminal |
|[livecal](livecal)| Open Google Calendar |
|[lynx](lynx)| Run `lynx` with a custom user agent and your config |
|[newx](newx)| Create a new script next to this one, so it lands in the same directory |
|[nopath](nopath)| Run a command with an empty `PATH` |
|[open](open)| Drop-in for the system `open`: passes options and paths through, adds `https://` to bare URLs |
|[path](path)| Print each `PATH` entry on its own line |
|[pb](pb)| Print a Pastebin paste by its ID |
|[pbcopy](pbcopy)| Copy standard input to the clipboard on macOS, WSL2 and desktop Linux |
|[pbpaste](pbpaste)| Print the clipboard on macOS, WSL2 and desktop Linux |
|[pdf](pdf)| List or open PDFs in `$PDFS` |
|[ppp](ppp)| Print `/tmp/buf` (see `ddd` and `yyy`) |
|[preview](preview)| Serve `./docs` or the current directory with `browser-sync` |
|[printfargs](printfargs)| Print numbered shell parameter names for the arguments given |
|[pubkey](pubkey)| Print your Ed25519 SSH public key |
|[quotes](quotes)| Opens the default quotes file with vim. Prompts to commit. |
|[rwxrob](rwxrob)| Print a search URL for the `rwxrob/rwxrob` repo |
|[semver-sort](semver-sort)| Sorts simple semantic versions. |
|[urlencode](urlencode)| URL-encode arguments or input lines |
|[userdir](userdir)| Print the real downloads or pictures folder (on the Windows side under WSL2) |
|[vic](vic)| Edit a command found in PATH (names the tmux window when inside tmux) |
|[vimcheat](vimcheat)| Print a short Vim text object cheat sheet |
|[vimpluginstall](vimpluginstall)| Install Vim plugins, then quit |
|[watchcow](watchcow)| Show a new fortune from a cow every 10 seconds |
|[wd](wd)| Print the current and parent directory names |
|[win2nixpath](win2nixpath)| Convert Windows paths on input to WSL `/mnt` paths |
|[xmas](xmas)| Random, colorful ASCII Christmas animations |
|[yqdiff](yqdiff)| This script reliably compares the differences between two YAML files |
|[yt-transcribe](yt-transcribe)| Download English auto-subtitles for a video into the downloads folder |
|[yyy](yyy)| Copy input to `/tmp/buf` and the clipboard (if `pbcopy` exists) while printing it |
