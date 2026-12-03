# WSL2 settings

[`setup`](setup) copies [`wslconfig`](wslconfig) to `%USERPROFILE%\.wslconfig` on the Windows host. It does nothing unless the kernel release name includes `WSL2`. An existing file that differs is backed up next to it and then replaced, not merged, so add any settings you want to keep to [`wslconfig`](wslconfig) first.

It also links a few Windows programs into `~/.local/bin`, as explained next.

## Windows commands are added one at a time

WSL normally appends every Windows `PATH` folder to the Linux one. [`bashrc`](../bash/bashrc) removes them under WSL2. They live on a Windows drive, where each search is slow, and `bashrc` also had moved `/usr/bin` and friends behind them. In tests, an interactive shell took about 217 ms to start with them and 14 ms without, and preparing the prompt fell from 54 ms to 3 ms.

Windows commands are rarely needed from WSL here, so each one worth having is added explicitly: `setup` links `explorer.exe`, `rundll32.exe`, `clip.exe`, `powershell.exe`, `cmd.exe`, `wsl.exe`, `winget.exe`, `wezterm.exe` and `code` (VS Code) into `~/.local/bin`. Adding `.exe` to any other name is not enough to find it. For an occasional command, type its full path, such as `/mnt/c/Windows/System32/ipconfig.exe`. For a regular one, add an `expose` line to [`setup`](setup) and run it again.

## Downloads

Downloads arrive on the Windows side, so `setup` makes `~/Downloads` a link to the Windows folder. `cd "$DOWNLOADS"` then works, and looking the folder up once costs new shells nothing. A real `~/Downloads` is left alone. Run `setup` again if you move the Windows folder. Scripts still ask [`userdir`](../../bin/userdir).

## Networking

The one setting so far turns on mirrored networking, which needs Windows 11 22H2 or later. WSL then shares the Windows network, so `localhost` works in both directions. In the default mode (NAT), `localhost` inside WSL does not reach servers running on Windows.

## Why `wsl --shutdown`

Running `setup` only copies the file. Nothing changes yet, because WSL reads `.wslconfig` when its virtual machine starts, and that machine can keep running after you close every terminal window. `wsl --shutdown` stops it, so the next start reads the new file. `setup` never runs this for you.

**It is not a Windows shutdown, and it does not delete your distributions or their files.** It does immediately stop **every** running WSL2 distribution and everything in them, including:

* open shells and `tmux` sessions
* editors, so unsaved work is lost
* servers, builds, downloads and other background jobs
* anything else that runs on WSL2, such as Docker Desktop's WSL2 backend

## Applying a change

1. Save your work and let long jobs finish.

1. In PowerShell on Windows, run:

   ```powershell
   wsl --shutdown
   ```

   Running `wsl.exe --shutdown` from inside WSL works too, but it ends the shell you run it from.

1. Open a WSL terminal again, which starts WSL back up.

1. Check the result:

   ```sh
   wslinfo --networking-mode
   ```

   It should print `mirrored`.

You only need to do this again after `.wslconfig` changes. When `setup` says the file `is up to date`, it changed nothing. If you have not restarted WSL since it last copied the file, you still need to.

## Going back

Edits made only to the Windows copy are replaced the next time `setup` runs, so decide what the repo copy should say too. To return to NAT mode, remove the `networkingMode` line from [`wslconfig`](wslconfig), run `setup`, and then `wsl --shutdown`.

Other devices on your network may still need a Windows firewall rule to reach a server in WSL, and some VPN, Docker or port setups behave differently in mirrored mode. See Microsoft's [WSL networking](https://learn.microsoft.com/windows/wsl/networking) and [`.wslconfig`](https://learn.microsoft.com/windows/wsl/wsl-config) documentation.
