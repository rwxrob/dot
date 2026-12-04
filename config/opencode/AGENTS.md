# Global rules

These apply to every OpenCode session on this machine. This file lives in the
dot repo at `config/opencode/AGENTS.md` and is symlinked into place by
`config/opencode/setup`. Edit it there.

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
