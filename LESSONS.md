# Cross-project engineering lessons

Hard-won, project-agnostic. Each entry is a rule plus the reason behind it.
Project-specific lessons belong in that project's own docs, not here.

## Git & worktrees

- **Edit through the checkout you are in.** In a git worktree, an absolute
  path into the main repo writes to the *main* working copy, not the
  worktree. Use paths relative to the worktree you are operating in.
- **A parallel agent can move the branch under you.** If your work appears
  to have vanished, check `git branch --show-current` in every checkout
  before concluding anything is lost — a sibling session may have switched
  branches in a shared checkout.
- **Squash merges hide commit messages.** `git log --grep` will not find
  work that was squash-merged. Use `git log -S` (pickaxe) or grep the files
  before declaring a commit lost.
- **Rebase before push, and re-check after the PR opens.** On parallel work
  a pre-push rebase is not enough — a sibling can land on top afterward.
  Check the PR's mergeable state once it is open.

## Testing

- **No wall-clock-dependent fixtures.** A test that derives a precondition
  from `now()` against a hardcoded fixture flips silently when CI's clock
  crosses a boundary. Assert the logic's decision, not a time-derived
  precondition.
- **An untestable design is a design smell.** If a criterion cannot be
  pinned without a device or a heavy mock, extract a pure function and test
  that. The test difficulty is telling you where the seam belongs.
- **Test the requirement, not the code.** A test written after the
  implementation tends to assert what the code does. Derive the test from
  the ticket so it asserts what the code *should* do.

## CI hygiene

- **CI minutes are finite.** Batch pushes, run the local suite before
  pushing, and use `[skip ci]` only for genuinely safe docs-only changes.
- **A noisy baseline disables the gate.** If lint/analyzer already reports
  hundreds of issues, a real new one is invisible. Keep the baseline at
  zero so the gate can do its job.

## Security

- **Never run credentials pasted into chat.** If a secret is exposed,
  treat it as compromised: have it rotated, and do not echo it back.
