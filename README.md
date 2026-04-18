# Kryptic Haven Git Challenge

This repository contains my submission for the Kryptic Haven challenge.

The project source was provided as a Rust codebase together with an existing
`.git` directory. The supplied Git history already contained the challenge
branches `master` and `dev`, so the first step was to preserve that history and
publish it to my public GitHub repository.

## Repository

- Public repository: `https://github.com/andreilopes11/kryptic-haven-challenge`
- Default branch: `master`
- Challenge branches found locally:
  - `master`
  - `dev`

## Security Check

Before running merge, rebase, commit, checkout, or push commands, I inspected the
local Git configuration and found that the challenge `.git/config` had a custom
hooks path:

```bash
git config --local --get core.hooksPath
```

The value was:

```text
.git/objects/interrupt/
```

That directory contained hooks for `pre-commit`, `pre-push`, `pre-rebase`,
`pre-merge-commit`, and `post-checkout`. The hooks attempted to download and run
external scripts. To avoid executing untrusted code from Git hooks, I disabled
the custom hooks path before continuing:

```bash
git config --local --unset-all core.hooksPath
```

## Why I Chose Merge Instead of Rebase

I chose a merge-based workflow because the challenge history already contained
two meaningful branches created by Kryptic Haven. A merge preserves the original
branch topology and keeps the challenge commits intact.

Rebase would rewrite commits from the supplied history. That can be useful for a
private cleanup, but for this submission preserving the original evidence trail
is clearer and safer.

## Commands Used

### 1. Inspect the supplied repository

```bash
git status --short --branch
git branch --all --verbose
git log --oneline --graph --decorate --all
git config --local --list
git config --local --get core.hooksPath
```

### 2. Disable untrusted Git hooks

```bash
git config --local --unset-all core.hooksPath
git config --local --get core.hooksPath
```

The second command should print nothing after the hooks path is removed.

### 3. Configure my author identity

```bash
git config user.name "Andrei Lopes"
git config user.email "50174284+andreilopes11@users.noreply.github.com"
```

### 4. Connect the local challenge repository to GitHub

```bash
git remote add origin git@github.com:andreilopes11/kryptic-haven-challenge.git
git fetch origin
```

If `origin` already exists, update it instead:

```bash
git remote set-url origin git@github.com:andreilopes11/kryptic-haven-challenge.git
git fetch origin
```

### 5. Publish the original challenge branches first

The GitHub repository was created with an initial commit that was unrelated to
the supplied challenge `.git` history. Because of that, I replaced the remote
`master` branch with the challenge `master` branch using `--force-with-lease`.

```bash
git push --force-with-lease -u origin master:master
git push -u origin dev:dev
```

### 6. Merge `dev` into `master`

```bash
git merge --no-ff dev
```

The merge produces conflicts in:

```text
constants.rs
instructions/withdraw.rs
```

Because the task was to submit the Git challenge without changing the Rust
source behavior, I resolved the conflicts by preserving the current `master`
version of those files:

```bash
git restore --ours constants.rs instructions/withdraw.rs
git add constants.rs instructions/withdraw.rs
git commit -m "Merge branch 'dev' into master"
```

### 7. Add this submission README

```bash
git add README.md
git commit -m "docs: add challenge submission notes"
```

### 8. Push the final submission

```bash
git push origin master
git push origin dev
```

## Final Verification

```bash
git status --short --branch
git log --oneline --graph --decorate --all
git remote --verbose
```

The expected final state is:

- `master` is pushed to GitHub.
- `dev` is pushed to GitHub.
- `master` contains a merge commit that records `dev` being merged.
- The original challenge history is preserved.
- The untrusted Git hooks path is disabled locally before any sensitive Git
  operation is executed.
