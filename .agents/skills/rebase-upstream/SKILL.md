---
name: rebase-upstream
description: Rebase this Superpowers fork's current branch onto upstream main and resolve conflicts.
disable-model-invocation: true
---

# Rebase upstream

Rebase the checked-out branch of `rubenderaeve/superpowers` onto `obra/superpowers`'s `main`. `origin` is the fork, not upstream. Keep the result local.

## Prepare and rebase

1. Check `git remote get-url origin`, `git branch --show-current`, and `git status --untracked-files=all`. Proceed only in this fork, on a named branch, with a clean worktree and no Git operation in progress. Otherwise report the blocker. Leave uncommitted work alone.
2. Fetch with `git fetch --no-tags https://github.com/obra/superpowers.git refs/heads/main`. Stop if it fails. Record the fetched commit with `git rev-parse --verify 'FETCH_HEAD^{commit}'` and the original tip with `git rev-parse HEAD`. Use these exact commits as `$upstream` and `$before` below, even across shell calls.
3. Find the old base with `git merge-base "$upstream" "$before"` and inspect the replay list with `git log --oneline "$upstream..$before"`. Stop if there is no common base, the replay list contains merge commits, or it is unclear which commits belong to the fork. Save a recovery branch before rewriting, for example `git branch "backup/rebase-upstream-$(date -u +%Y%m%dT%H%M%SZ)" "$before"`. Record its name and stop if creation fails.
4. Start the rebase:

   ```bash
   git -c rerere.enabled=false rebase --no-autostash --no-fork-point --no-update-refs --reapply-cherry-picks --empty=stop "$upstream"
   ```

## Resolve each stop

- Read `git status`, `git rebase --show-current-patch`, and `git ls-files -u`. At an unmerged path, stage 1 is the base, stage 2 is the rebased side (upstream plus any already replayed commits), and stage 3 is the commit being replayed. Inspect the available versions and nearby references, including where a renamed or deleted file's behavior moved.
- Preserve upstream changes and the intent of the local patch. For skill moves, check links, invocation metadata, and harness registration. Don't accept one side wholesale without checking what the other contributes.
- Stage only the resolved paths with `git add -- <path>` or `git rm -- <path>`. Once `git ls-files -u` is empty and `git diff --cached --check` passes, run `GIT_EDITOR=true git -c rerere.enabled=false rebase --continue`. Repeat at each conflict.
- If the resolution would choose between incompatible behaviors, a commit becomes empty, or Git stops for something other than a conflict, report the reason and leave the rebase paused for the user. Never skip or abort on the user's behalf. To abandon a paused rebase, the user can run `git rebase --abort`.

## Verify and report

Confirm `git status` shows the original branch, no rebase in progress, and a clean worktree. Check `git merge-base --is-ancestor "$upstream" HEAD` and `git diff --check "$upstream" HEAD`. If commits were replayed, review `git range-diff "$base..$before" "$upstream..HEAD"` (where `$base` is the old base) for unexpected changes or omissions. Run the checks relevant to the resolved files. Report the upstream and final commits, backup branch, conflict resolutions, and check results. Do not push.
