# AGENTS.md

Personal-use World of Warcraft vanilla 1.12.1 addon. See the repo files and the
workspace-root `AGENTS.md` for shared conventions.

## Git policy

Personal-use fork — no upstream pull requests. Never run `git commit`, `git push`,
`git pull`, `git merge`, or `git rebase`; only read-only commands (`git diff`,
`git status`, `git log`, `git show`). Upstream sync is handled by the CI
`rothiss-sync.yml` (rebase + Discord alert on conflict); leave committing/pushing
to the maintainer.
