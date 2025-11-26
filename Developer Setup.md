# Developer Setup

Compact setup for consistent commits and formatting.

## Contents
- [[Code Style]] (IDE + auto-format)
- [[Developer Setup#git-hooks|Git Hooks]] (prepare-commit-msg)

## Git Hooks

Short guide for the `prepare-commit-msg` hook that enforces signed-off commits and derives co-authors from `@username` mentions.

### Why

- Automatically appends `Signed-off-by` for the committer.
- Converts `@username` in the commit message into `Co-Authored-By` trailers based on `.coauthors`.
- Prevents manual `Co-Authored-By` lines to avoid mistakes.

### Install

```bash
cp scripts/git-hooks/prepare-commit-msg .git/hooks/prepare-commit-msg
chmod +x .git/hooks/prepare-commit-msg
```

or use
`./scripts/setup-hooks.bat` / `./scripts/setup-hooks.sh`

Prereqs: `git config user.name` and `git config user.email` set. Co-author mapping lives in `.coauthors` (format: `github-username=Full Name <email>`).

### Use

- Write commits normally, add collaborators as `@username` in the commit message.
- The hook strips the `@mentions`, adds matching `Co-Authored-By` lines, then adds your `Signed-off-by`.
- If an `@username` is not in `.coauthors`, you get a warning; merges/squashes are skipped.
- Do not type `Co-Authored-By` manually—the hook will block the commit.

### Quick Test

```bash
git commit -m "feat: improve metrics reporter @someuser"
git log -1 --format=%B   # should show Co-Authored-By + Signed-off-by trailers
```
