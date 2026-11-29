# Parallel Dispatch (Worktree Isolation)

Part of superpowers:subagent-driven-development.

SKILL.md's task loop is serial by default. When the plan's tasks are
genuinely independent (disjoint files, no ordering dependency), you may
dispatch multiple implementers **in parallel**, each in its own isolated
git worktree (`isolation: "worktree"`). This requires the discipline below
— without it, parallel agents silently corrupt each other through the
shared parent working tree.

## Pre-Dispatch Checklist

Run this check **before every parallel dispatch batch**:

1. **The plan's workspace is invisible to a worktree.** A worktree checks out from a git commit, so untracked and git-ignored files in your working tree do not exist there. The plan's workspace (`.superpowers/sdd/<plan-basename>/`) is git-ignored, so a worktree-isolated implementer can neither read a brief there nor write a report there, and one that reaches back to your path has broken isolation. You own the workspace; the implementer never touches it:
   - **Brief:** paste the task's full brief text inline in the prompt, not a brief-file path.
   - **Report:** have the implementer return its full report in its final message, and write it to the task's report file yourself. Fix-round reports are appended the same way. Edit the filled implementer prompt to match: in "After Review Findings" and "Report Format", replace every instruction to write to or name the report file, and the 15-line limit, with "put the full report in your final message", and keep the status line and commit list.
   - **Review package:** run `bash scripts/review-package PLAN_FILE BASE <agent branch head>` by its absolute path from your own working tree. Worktree branches share the repository's objects, so the range resolves there.
   - **Anything else the prompt names** must be tracked and committed; check with `git status`.

2. **Verify isolation after dispatch.** When the subagent returns, check the tool result for a `worktreePath` and `worktreeBranch`. If these are missing but the agent reports making commits, assume isolation failed — the agent likely operated on the parent working tree, and when multiple agents are dispatched in parallel, may have cross-contaminated with sibling agents. Signs of broken isolation:
   - Agent reports `Branch: master` (or whatever the parent branch is) instead of a `worktree-agent-*` branch.
   - Agent's Bash commands use `cd /path/to/parent/repo` instead of the worktree path.
   - The worktree directory doesn't exist on disk after the agent completes.
   - Uncommitted changes appear in the parent working tree matching the agent's reported work.
   - Merges fail with `not something we can merge` — the `worktree-agent-*` branch the agent claimed to commit on never existed because isolation failed.
   - One agent's commit includes files that were only staged by another sibling agent (cross-contamination via the shared parent tree).

   If you see any of these signs, stop and investigate before dispatching more parallel work.

3. **Recovery if isolation fails.** If an agent operated on the parent tree:
   - Check `git status` in the parent for the agent's changes.
   - Verify tests pass on those changes.
   - Commit them manually with the planned commit message.
   - Do **not** re-dispatch — the work is done, just in the wrong place.

4. **Permission allowlist must live in global settings.** When subagents are dispatched with `isolation: "worktree"`, their cwd becomes a linked worktree whose `.git` file makes it its own root. Claude Code's permission resolution searches upward for `.claude/settings.local.json` but stops at that boundary — it does **not** find the outer project's `.claude/settings.local.json`. Effect: project-local grants like `Bash(*)` don't apply to worktree subagents, and they stall on permission prompts that the user can't see (especially under `run_in_background: true`). Put broad grants in `~/.claude/settings.json` (global user settings) so they apply everywhere including worktrees:

   ```json
   { "permissions": { "allow": ["Bash(*)"] } }
   ```

## Post-Dispatch: Merging Parallel Branches

When a wave of parallel implementers all return cleanly, each on its own `worktree-agent-*` branch with disjoint files:

**Cherry-pick for linear history.** Cherry-pick each agent's commit onto the base branch rather than merging each branch with `--no-ff`:

```bash
git cherry-pick <sha1> <sha2> <sha3> ...
```

This produces a clean linear history, conflict-free as long as each worktree touched different files. `git merge --no-ff` per-branch generates a merge commit per branch — noisy and unnecessary when the branches are each base + 1 commit.

**Cleanup after merge.** Remove the worktrees and delete the branches, or worktree scratch accumulates inherited cruft and the branch list gets messy:

```bash
for w in agent-X agent-Y agent-Z; do
  git worktree remove --force <worktrees-dir>/$w
  git branch -D worktree-agent-$w
done
```

**CRITICAL pitfall — never `git add -A` while worktrees exist.** If the worktrees directory contains active worktrees, `git add -A` from the parent working tree picks them up as **embedded git repositories** (gitlinks) and silently adds them to the index. Committing then pollutes the branch with submodule references that don't resolve.

If it happens:
```bash
git reset --soft HEAD~1                  # undo the bad commit, keep staging
git restore --staged <worktrees-dir>/    # unstage the gitlinks
git commit -m "..."                      # re-commit the legitimate changes
```

Prevent it by staging files explicitly (`git add file1 file2 ...`) while worktrees are alive. Once worktrees are removed, `git add -A` is safe again.

**The loop still runs per task.** Each parallel task keeps its own review,
fix rounds, and ledger lines — parallelism changes when implementers are
dispatched, not what a task must pass to be complete. Record BASE per task
before its dispatch, and append that task's ledger lines as it lands.

**Reviews can be parallel too.** The task reviewer is read-only — after all implementers return, dispatch all task reviewers in parallel (one per task), then handle their findings. No contention.
