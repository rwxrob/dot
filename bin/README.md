# Scripts

Small standalone commands that go on your `PATH` (`bashrc` adds this
directory). Retired scripts live in [`deprecated`](deprecated).

| Script | Description |
| - | - |
|[255color](255color)| Print 255 color samples as numbers |
|[ageof](ageof)| Prints seconds since first argument was last modified |
|[allcow](allcow)| Cycle through display of all different cows |
|[allfigl](allfigl)| Cycle through display of all different figlet fonts |
|[ask](ask)| Run `opencode` from `~/.local/share/ask`, continuing the last session |
|[banner](banner)| Colorful text banner in `figlet` futura font |
|[bannerfishies](bannerfishies)| Banner with fishies in TMUX pane |
|[bannerlights](bannerlights)| `lights` in a TMUX pane on top with a banner under it |
|[bannerneo](bannerneo)| Banner with `neo` in TMUX pane |
|[bannerwatchcow](bannerwatchcow)| Banner with `watchcow` in TMUX pane |
|[batc](batc)| Find command in PATH and send to `bat` |
|[battery](battery)| Print battery usage on Linux or macOS |
|[bullets](bullets)| Joins all fields of line with bullets |
|[changed](changed)| Print full path to all changed files in directory |
|[checkurls](checkurls)| Check for broken URLs in web sites |
|[colortest](colortest)| Print gradian RGB color test strip |
|[countincol](countincol)| Print lines, then the sum of their second column |
|[countmin](countmin)| Print lines, then the total of their `(Nm)` minutes |
|[countweeks](countweeks)| Print lines, then the total of their `(N weeks)` notes |
|[crnd](crnd)| Set the terminal text to a random RGB color |
|[cronoji](cronoji)| Print the clock emoji nearest the current time |
|[datepath](datepath)| Print a date (anything `date -d` accepts) as a `YYYY/MM/DD` path |
|[ddd](ddd)| Save standard input to `/tmp/buf` (see `ppp`) |
|[defmain](defmain)| Uses a custom gh defmain alias to rename simple repos with no open PRs |
|[distro](distro)| Detect the OS family and distro |
|[dockerclean](dockerclean)| Remove all stopped Docker containers (uses `sudo`) |
|[doh](doh)| Print Homer Simpson ASCII art with "DOH!" |
|[dprune](dprune)| Remove all unused Docker data and images without asking |
|[dquote](dquote)| Wrap each input line in double quotes and add a comma |
|[dstopall](dstopall)| Stop all running Docker containers |
|[duck](duck)| Search DuckDuckGo in `lynx` and name the TMUX window after the query |
|[echon](echon)| Print a string N times without a newline |
|[emoji-map](emoji-map)| List GitHub emoji names with their characters |
|[emoji2unicode](emoji2unicode)| Print the character for a GitHub emoji name |
|[ex](ex)| Extract a compressed file based on its suffix |
|[fields](fields)| Split lines of input into fields (`1..3,5`) |
|[figl](figl)| `figlet` with a default font and centering through `lolcat`; offers to clone missing fonts |
|[fiocheck](fiocheck)| Benchmark random disk reads with `fio` (uses `sudo`) |
|[fishies](fishies)| Aquarium animation in ASCII art (Asciiquarium with a transparent background) |
|[fixapost](fixapost)| Replace curly quotes and apostrophes with straight ones |
|[fmttable](fmttable)| Filter that formats Markdown tables to be readable as text |
|[frombase2](frombase2)| Decode binary digits from standard input |
|[funcsin](funcsin)| List the shell function names in a file |
|[ghc](ghc)| Start GitHub Copilot CLI, giving it `AGENTS.md` if present |
|[ghtable](ghtable)| Turn pipe-separated lines into a Markdown table with centered columns |
|[gidof](gidof)| Print the group ID that owns a file |
|[giveraw](giveraw)| Print the raw GitHub URL of a file in the current repo |
|[gmi](gmi)| Run `go mod init` using the `github.com` path of the current directory, then tidy |
|[gobadges](gobadges)| Print Markdown badges for a Go module |
|[goc](goc)| Show Go test coverage in `lynx` |
|[goclean](goclean)| Clear Go build and module caches (also runs `go clean -i -r`) |
|[godistbuild](godistbuild)| Builds the passed Go package or command for every supported operating system and architecture into directories named for such and logs. |
|[godocs](godocs)| Serve Go docs on localhost port 8080 and open them |
|[goduckyourself](goduckyourself)| Print a DuckDuckGo search URL for the arguments |
|[goentrtest](goentrtest)| Rerun `go test` with `entr` when files change |
|[goi](goi)| Run `go install` on a file or the current directory |
|[google](google)| Search Google in lynx |
|[gor](gor)| Run `main.go`, `generate.go` or the arguments with `go run` |
|[got](got)| Clear the screen and run `go test -race` |
|[gott](gott)| Watch Go tests: rerun them on every change and name the TMUX window |
|[grep-repo-names](grep-repo-names)| Search the names of your GitHub repos |
|[grepall](grepall)| Search all files below here, ignoring case and skipping `.git` |
|[haschanged](haschanged)| Exit with the number of files that `changed` reports |
|[hasissue](hasissue)| List GitHub issues whose lines start with the argument |
|[headerlist](headerlist)| Add a list of level 2 headings above Markdown input |
|[heightwidth](heightwidth)| Print the width and height of a video |
|[helm-app-version-for-chart-version](helm-app-version-for-chart-version)| Print the app version for a Helm chart version |
|[helm-chart-version-for-app-version](helm-chart-version-for-app-version)| Print the Helm chart versions for an app version |
|[hex2rgb](hex2rgb)| Convert a hex color to `R;G;B` |
|[hlog](hlog)| Print a Markdown log heading with a timestamp |
|[hnow](hnow)| Print the current time as a level 2 Markdown heading |
|[hrule](hrule)| Print a horizontal rule of `#` or another character |
|[hsep](hsep)| Print a title centered in a `#` rule |
|[htitle](htitle)| Print a title centered in a `//` comment rule |
|[humm](humm)| Print Homer Simpson ASCII art with "Hummm" |
|[indent](indent)| Indent input lines by N spaces |
|[inow](inow)| Print the current time in Markdown italics |
|[ips](ips)| List network interfaces, or print the IPv4 address of one |
|[isosec](isosec)| Print the UTC time as `YYYYMMDDHHMMSS` |
|[isosec2plain](isosec2plain)| Convert an `isosec` stamp to a readable date and time |
|[istext](istext)| Print the main MIME type of a file, such as `text` |
|[jsonesc](jsonesc)| Escape standard input for use in a JSON string, leaving Unicode as is |
|[justhelm](justhelm)| Show environment variables containing `helm` |
|[k8sapp](k8sapp)| Run `./k8sapp` from the current directory |
|[k8sroot](k8sroot)| Copy the Kubernetes admin config to `~/.kube/config` (uses `sudo`) |
|[keyoff](keyoff)| Stop the on-screen key display (KeyCastr or `screenkey`) |
|[keyon](keyon)| Start the on-screen key display (KeyCastr or `screenkey`) |
|[kgetall](kgetall)| Save `kubectl get all` for each namespace to a `.yaml` file |
|[kgp](kgp)| List Kubernetes pods |
|[krap](krap)| Run `./krap` from the current directory |
|[kurl](kurl)| Fetch a URL verbosely with `curl`, saving the output and paging it |
|[kwait](kwait)| Wait for all pods to be ready |
|[landscape](landscape)| Open the CNCF landscape |
|[lastbookmark](lastbookmark)| Print the end of the `lynx` bookmarks file as Markdown |
|[lastdown](lastdown)| Print the latest download |
|[lastpic](lastpic)| Print the latest picture, including screenshots |
|[later](later)| Run a command once, after a delay or at a time of day, with a systemd timer: `later 30m CMD` |
|[latest](latest)| Print the latest version tag in the repo |
|[latest-gh-release](latest-gh-release)| Print the tag of a GitHub repo's latest listed release |
|[lh](lh)| List the level 2 and deeper headings of a Markdown file |
|[lights](lights)| Blinking holiday lights in the terminal |
|[listening](listening)| List listening network ports |
|[livecal](livecal)| Open Google Calendar |
|[lorem](lorem)| Fetch N paragraphs of placeholder text |
|[lslinks](lslinks)| List symbolic links below the current directory |
|[lynx](lynx)| Run `lynx` with a custom user agent and your config |
|[lynxa](lynxa)| Print the last N lynx bookmarks as a Markdown list |
|[lynxar](lynxar)| Print the last N lynx bookmarks as Markdown reference links |
|[mark](mark)| Render simple Markdown with terminal colors |
|[md](md)| Render `README.md` in `lynx` using `pandoc` |
|[mimetype](mimetype)| Print the MIME type of a file |
|[mk](mk)| Shortcut for `minikube` |
|[mkv2mp4](mkv2mp4)| Copy an MKV video into an MP4 file without re-encoding |
|[monthstable](monthstable)| Print an empty Markdown table of months |
|[mvlast](mvlast)| Move the latest download here |
|[mvlastpic](mvlastpic)| Move the latest picture here |
|[myip](myip)| Pulls down the external IP address used by this system or local area |
|[mytrace](mytrace)| Trace a program's system calls into `strace.out` |
|[namespace](namespace)| Set the current Kubernetes namespace |
|[netshoot](netshoot)| Start a temporary network troubleshooting pod |
|[newest](newest)| Print what changed last in a directory |
|[newx](newx)| Create a new script next to this one, so it lands in the same directory |
|[nopath](nopath)| Run a command with an empty `PATH` |
|[now](now)| Print the current date and time in words |
|[nowshort](nowshort)| Print a short date and time |
|[ns](ns)| Print the current Kubernetes namespace |
|[numweek](numweek)| Prefix input lines with week numbers and dates |
|[oci-chart-version-tags](oci-chart-version-tags)| List a chart's version tags in an OCI registry |
|[onchange](onchange)| Run a command repeatedly while `changed` reports changes |
|[open](open)| Drop-in for the system `open`: passes options and paths through, adds `https://` to bare URLs |
|[openlastvid](openlastvid)| Open an MKV found in `~/Movies` (the last listed, not necessarily the newest) |
|[origins](origins)| List the URLs of the `origin` remote |
|[outline1](outline1)| Keep only input lines that start with `*` |
|[path](path)| Print each `PATH` entry on its own line |
|[pb](pb)| Print a Pastebin paste by its ID |
|[pbcopy](pbcopy)| Copy standard input to the clipboard on macOS, WSL2 and desktop Linux |
|[pbpaste](pbpaste)| Print the clipboard on macOS, WSL2 and desktop Linux |
|[pdf](pdf)| List or open PDFs in `$PDFS` |
|[pdgit](pdgit)| Print the directory at or above here that contains `.git` |
|[pdhas](pdhas)| Search this and parent directories for a file and print its path |
|[pkghas](pkghas)| Find which Debian package owns a file |
|[powerzones](powerzones)| Print cycling power zones from your FTP, weight and height |
|[ppp](ppp)| Print `/tmp/buf` (see `ddd` and `yyy`) |
|[ppplast](ppplast)| Print the contents of the latest download |
|[pr](pr)| Replace the body of a GitHub pull request |
|[pre](pre)| Add a prefix (default: #) |
|[prepend](prepend)| Add a line to the top of a file |
|[preview](preview)| Serve `./docs` or the current directory with `browser-sync` |
|[printfargs](printfargs)| Print numbered shell parameter names for the arguments given |
|[pubkey](pubkey)| Print your Ed25519 SSH public key |
|[push](push)| Run `git push` and report failure |
|[pwdname](pwdname)| Print the name of the current directory |
|[qreview](qreview)| Number question lines and add a matching list for review |
|[quotes](quotes)| Opens the default quotes file with vim. Prompts to commit. |
|[randcol](randcol)| Print a random basic terminal color code |
|[regrepos](regrepos)| List repositories in a local container registry |
|[remotetags](remotetags)| List tags on the `origin` remote |
|[resolvtog](resolvtog)| Toggle commented `NET:` blocks in `/etc/resolv.conf` (uses `sudo`) |
|[rndcolor](rndcolor)| Print a random RGB terminal color code and a newline |
|[roll20](roll20)| Roll a 20-sided die |
|[rot13](rot13)| Encode or decode ROT13 |
|[rund](rund)| Start the named Docker image in the background |
|[rwxrob](rwxrob)| Print a search URL for the `rwxrob/rwxrob` repo |
|[save](save)| Pull, add everything, commit and push the current repo |
|[savedot](savedot)| Add, commit and push the `dot` directory below here |
|[scan](scan)| Scan every port on an IP with `nmap`, then probe the open ones |
|[scentr](scentr)| Run `shellcheck` on a script (default `build`) each time it changes |
|[screenkey](screenkey)| Start `screenkey` positioned for streaming |
|[searx](searx)| Search a SearX instance in `lynx` |
|[sec2dur](sec2dur)| Convert seconds to `days.hours.minutes.seconds` |
|[semispace2nl](semispace2nl)| Split input at semicolons into separate lines |
|[semver-sort](semver-sort)| Sorts simple semantic versions. |
|[sentencecase](sentencecase)| Sentence-case what follows the first word on lines containing `=` |
|[showcursor](showcursor)| Show the terminal cursor again |
|[skeys](skeys)| Toggle the on-screen key display |
|[slugify](slugify)| Convert arguments or stdin lines to slugs |
|[ssection](ssection)| Replace the section between two regex-matched lines with new text |
|[sshkey](sshkey)| Generate, list and print SSH keys |
|[sshspeedtest](sshspeedtest)| Measure upload speed to a host over SSH |
|[stripesc](stripesc)| Strip all ANSI terminal escape sequences |
|[symlink](symlink)| Force a symbolic link: `symlink LINK TARGET` |
|[sysderrors](sysderrors)| List failed systemd units (uses `sudo`) |
|[syserrors](syserrors)| Show errors from this boot's journal (uses `sudo`) |
|[tags](tags)| List local and remote version tags |
|[termstuff](termstuff)| Dump variables for terminal ANSI escapes |
|[tf](tf)| Shortcut for `terraform` |
|[tmuxin](tmuxin)| Start TMUX nested inside TMUX |
|[tmuxinplain](tmuxinplain)| Start nested TMUX with the plain config |
|[tobase2](tobase2)| Encode standard input as binary digits |
|[toduck](toduck)| Fill empty Markdown links with DuckDuckGo searches |
|[toemoji](toemoji)| Replace `:name:` codes with emoji |
|[tohd](tohd)| Scale a video to 1920x1080 |
|[tolower](tolower)| Lowercase standard input |
|[topdu](topdu)| Display fattest files in current directory. |
|[tot](tot)| Total the first `\|`-separated column and add a `TOTAL` line |
|[trapterm](trapterm)| Set a handler for Ctrl-C and termination (only affects its own process) |
|[trimfirst](trimfirst)| Remove first line of all files given as arguments |
|[trimlast](trimlast)| Remove last line of all files given as arguments |
|[txt](txt)| Render standard input Markdown as plain text with pandoc |
|[uidof](uidof)| Print owner UID of file |
|[unbase](unbase)| Base64-decode the value in `key: value` lines |
|[untag](untag)| Remove a git tag locally and remotely |
|[upre](upre)| Remove a prefix (default: #) |
|[urlencode](urlencode)| URL-encode arguments or input lines |
|[userdir](userdir)| Print the real downloads or pictures folder (on the Windows side under WSL2) |
|[vic](vic)| Edit a command found in PATH (names the tmux window when inside tmux) |
|[vimcheat](vimcheat)| Print a short Vim text object cheat sheet |
|[vimpluginstall](vimpluginstall)| Install Vim plugins, then quit |
|[watchcow](watchcow)| Show a new fortune from a cow every 10 seconds |
|[wd](wd)| Print the current and parent directory names |
|[weather](weather)| Show the weather from `wttr.in` |
|[wiki](wiki)| Search Wikipedia in `lynx` |
|[win2nixpath](win2nixpath)| Convert Windows paths on input to WSL `/mnt` paths |
|[x](x)| Shortcut for `clip` (not in this repo) |
|[xmas](xmas)| Random, colorful ASCII Christmas animations |
|[yqdiff](yqdiff)| This script reliably compares the differences between two YAML files |
|[yt-transcribe](yt-transcribe)| Download English auto-subtitles for a video into the downloads folder |
|[yyy](yyy)| Copy input to `/tmp/buf` and the clipboard (if `pbcopy` exists) while printing it |
