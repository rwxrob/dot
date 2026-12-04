# Global rules

These apply to every OpenCode session on this machine. This file lives in the
dot repo at `config/opencode/AGENTS.md` and is symlinked into place by
`config/opencode/setup`. Edit it there.

## Git and GitHub

- Never commit or push directly to `main`. Work on a branch and open a pull
  request.
- Merge only through a pull request, using squash
  (`gh pr merge --squash --delete-branch`), and only when asked to.
- When creating a repo, run `gh protect OWNER/REPO` after the first push to
  enable squash-only merging and protect the default branch.
- If an existing repo lacks these settings, say so. Do not change them without
  asking.
