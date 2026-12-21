# Deprecated scripts

These scripts are retired, and they are kept here only for reference. This
directory is not on `PATH`, and `./check` ignores it.

## Why

The main reason almost all of them are deprecated is **agentic AI**.

Most of these scripts were small helpers for one-off questions and chores:
print the 255 terminal colors, convert a hex color, format a Markdown table,
wrap a `git` or `kubectl` command, generate some Go boilerplate, rename a file
by its timestamp. A coding agent answers each of those on demand, fitted to
the terminal and the question at hand, and it can combine them in ways a
fixed script cannot. Keeping a script for every such request costs more
(to maintain, document and keep working across macOS and Linux) than asking.

What stayed in [`bin`](..) is what an agent is no good at replacing:

- scripts other scripts or config call (`userdir`, `figl`, `pbcopy`, `urlencode`)
- visual or stateful things (`fishies`, `xmas`, `lights`, `watchcow`)
- things that must be fast, offline and the same every time (the clipboard
  and buffer helpers, `later`)

A few scripts here were retired for other reasons: they needed tools that are
not in this repo, served a workflow no longer used (Alacritty, OBS clips,
Spotify, the Android tools that moved to the `activeirl` repo) or were
already broken.

## Bringing one back

Each script is still here as it was. If you want one again, move it back to
`bin`, add its row to [`bin/README.md`](../README.md) and run `./check`.
Often it is quicker to ask an agent for what the script did.
