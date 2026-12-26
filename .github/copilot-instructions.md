# Copilot repository instructions

Follow [AGENTS.md](../AGENTS.md), [CONTRIBUTING.md](../CONTRIBUTING.md)
and [README.md](../README.md). Those files define the public synthetic-only
boundary, isolated contribution workflow and canonical public Brain skill
pointer. They do not depend on a developer's personal home-directory policy.

This is a starter with no runtime (instructions and a synthetic default-deny
base), not an installed runtime or authorized
private Brain source. Do not infer access, installation or deployment permission
from these instructions.

## Mandatory branch cleanup after merge

Once you have verified that this session's task branch is merged into
authoritative `main` (the pull request is merged, or the branch tip is an
ancestor of `origin/main`), in the same session delete your own remote
branch, delete your own local branch, remove your own task worktree, and
run `git fetch --prune`. Work is not complete until cleanup is done or a
blocker is reported.

GitHub "Automatically delete head branches" is enabled. A remote branch
already gone after merge counts as success; still delete the local branch
and remove the worktree.

Never delete a branch that is dirty, has unpushed commits ("pending
flush"), has an open PR, is protected (`main` or the default branch), is
checked out in another worktree, or was not created by this session. Never
force-delete unmerged work (`git branch -D` on unmerged). Never use
`--no-verify`. Report those cases as pending.
