# Global rules

These apply to every OpenCode session on this machine. This file lives in the
dot repo at `config/opencode/AGENTS.md` and is symlinked into place by
`config/opencode/setup`. Edit it there.

A reference copy of this file lives in the terminal-velocity repo at
`$GHREPOS/terminal-velocity/docs/opencode/global-agents.md`. Whenever you add,
change or remove a rule here, copy this file over that one in the same task
(`cp "$DOTFILES/config/opencode/AGENTS.md"
"$GHREPOS/terminal-velocity/docs/opencode/global-agents.md"`), check they are
identical with `cmp`, and tell the user the copy changed and still needs a
commit in that repo. Never edit the copy by itself, because it is only a
snapshot of this file.

## Command-line parity

The user reads the command lines you run to understand and check your work, so
a command must do the same thing for them as for you.

- Every shell command you run must behave identically when the user types it at
  their own terminal: same program, same arguments, same result. Do not rely on
  anything that exists only in your shell (a `PATH` entry, environment variable,
  alias, shell function, or tool version). If you must, say so before running it.
- Show the whole command. Do not hide behavior in options you cannot see in the
  command line, such as config files or environment variables that change what
  a tool does.
- Prefer plain, widely known commands (`grep`, `sed`, `awk`, `jq`, `find`,
  `git`) with their flags visible over wrappers or throwaway scripts that hide
  what happens. Use a short script when the job needs real logic, and show it.
- Formatters run on the files you write or edit, so a file can differ from what
  you wrote. Re-read a file before editing it again, and never hand-format
  code or fight a formatter. OpenCode does no linting, so to check your work
  run the project's own lint, test and check commands and show them.
- The user's dotfiles and tools always match OpenCode's defaults for
  `"formatter": true`. When you set up, add or change a formatter, use the one
  OpenCode runs by default with its default arguments; do not invent a custom
  one or override a built-in in the OpenCode config, and say so if the editor
  or another tool disagrees.
- Your `grep` and `glob` tools are not command lines. When the exact search
  matters, run the shell equivalent so the user can reproduce it.

## Git and GitHub

- Never commit or push directly to `main`. Work on a branch and open a pull
  request.
- Sign every commit. Never disable or bypass signing (such as with
  `--no-gpg-sign`); if signing fails, stop and say so.
- Merge only through a pull request, using squash
  (`gh pr merge --squash --delete-branch`), and only when asked to.
- When creating a repo, run `gh protect OWNER/REPO` after the first push to
  enable squash-only merging and protect the default branch, including required
  signed commits and linear history.
- If an existing repo lacks these settings, say so. Do not change them without
  asking.
