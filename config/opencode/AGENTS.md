# Global rules

These apply to every OpenCode session on this machine. This file lives in the
dot repo at `config/opencode/AGENTS.md` and is symlinked into place by
`config/opencode/setup`. Edit it there.

A reference copy of this file lives in the agentic-terminal-velocity repo at
`$GHREPOS/agentic-terminal-velocity/docs/opencode/global-agents.md`. Whenever you add,
change or remove a rule here, copy this file over that one in the same task
(`cp "$DOTFILES/config/opencode/AGENTS.md"
"$GHREPOS/agentic-terminal-velocity/docs/opencode/global-agents.md"`), check they are
identical with `cmp`, and tell the user the copy changed and still needs a
commit in that repo. Never edit the copy by itself, because it is only a
snapshot of this file.

## Command-line parity

The user reads the command lines you run to understand and check your work, so
a command must do the same thing for them as for you.

- A command you run is the same as if the user ran it as their own user from a
  shell that is not interactive and not a login shell (it runs as
  `/bin/bash -c '<command>'`). No rc files are read and no aliases exist, so it
  can differ from the same words typed at the user's interactive prompt. The
  user never aliases `grep` or `sed`, so patterns mean the same in both, but
  other aliases exist (such as `ls -h` and `df -h`) that only change how output
  looks; `command NAME` or `\NAME` skips an alias.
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
- Never put slashes in branch names. Use a short, flat, lowercase name with
  hyphens (`fix-login-redirect`, not `fix/login-redirect` or `feature/login`).
  People use slashes because Gitflow and many team guides teach `feature/`,
  `fix/` and `chore/` prefixes, because some graphical tools fold slashed names
  into folders, and because it looks tidy. The cost outweighs that: a branch is
  a file under `.git/refs/heads`, so `fix` and `fix/login` can never both exist;
  the name breaks when used as a path, a URL piece, a tmux window name or a
  file name unless it is converted; and prefixes tend to stand in for a
  description that a good name and the pull request title already give.
- Sign every commit. Never disable or bypass signing (such as with
  `--no-gpg-sign`); if signing fails, stop and say so.
- Merge only through a pull request, using squash
  (`gh pr merge --squash --delete-branch`), and only when asked to.
- When creating a repo, run `gh protect OWNER/REPO` after the first push to
  enable squash-only merging and protect the default branch, including required
  signed commits and linear history.
- If an existing repo lacks these settings, say so. Do not change them without
  asking.
- Never add a `Co-authored-by` trailer or any other AI co-authorship trailer
  (Copilot included) to a commit message.
- Never assume the login name (`$USER`) is the GitHub user, or that a repo lives
  under `~/repos/github.com/<user>/`. Ask `gh api user -q .login`, or use
  `$GITUSER` when it is set.
- Anything that changes keys or GitHub (creating a key, adding a passphrase,
  registering a signing key) happens only after a yes at a terminal.

## Scripts and paths

- Start bash scripts with `#!/usr/bin/env bash`, never `#!/usr/bin/bash`, which
  does not exist on macOS.
- In bash scripts always use `[[` and `]]`, not `[` and `]`. POSIX `sh` scripts
  have no `[[`, so they keep `[` and `]`. Vendored upstream files stay as they
  came.
- Never create a dependency on anything a standard Ubuntu or macOS machine
  lacks, unless it is absolutely necessary. If bash or POSIX `sh` with the
  standard tools can do the job, use that, not Perl, Python, Ruby or anything
  installed from elsewhere. `sed` and `awk` are fine; Perl is discouraged for
  new scripts. Say so when a script needs an extra tool.
- Never use `CDPATH`. A function that searches roots (like `cdd`) does that job
  without changing plain `cd`.
- Use lowercase `repos` in paths, never `Repos`: macOS ignores the difference
  and Linux does not.
- Lint and format Markdown with `rumdl`, using the project's configuration when
  it has one.
- Never put number prefixes on Markdown file names to order them (`01-intro.md`,
  `02-setup.md`). Name each file for what it holds and put the order in an index
  (a `README.md` list, a table of contents, or the tool's own nav file). People
  number files because directory listings sort by name, so the numbers keep the
  order without any extra file. The cost is that every insert or move renames
  files, which breaks links, churns git history and makes diffs noisy; an index
  lets the order change by editing one list.

## Cryptography

- Assume post-quantum algorithms are needed for everything. Choose a
  post-quantum or hybrid option (such as `mlkem768x25519-sha256` or
  `ssh-mldsa44-ed25519`) wherever the tools and services in use support it,
  never generate RSA keys, and never turn a post-quantum default off.
- The preferred key exchange is the ML-KEM-768 + X25519 hybrid
  (`mlkem768x25519-sha256` in SSH, `X25519MLKEM768` in TLS).
- Where there is no usable post-quantum option yet, use the best classical one
  (Ed25519) and say plainly that it is not quantum-safe.
