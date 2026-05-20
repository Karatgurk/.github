# Engineering brain — Karatgurk

Portable engineering practice, shared across every Karatgurk project. This
file carries *how we work* — never *what a project is*. Project-specific
config (stack, test commands, design system, tracker prefix, infrastructure
IDs) stays in each repo's own `CLAUDE.md` / `AGENTS.md`, which references
this file.

> This is the canonical copy, in the `Karatgurk/.github` org repo. Every
> project references it rather than restating it — see [`README.md`](README.md).

## The operating loop

Every tracked unit of work — for an AI agent or a human — runs this loop:

1. **Pickup** — claim a ready ticket from the tracker, set it In Progress.
2. **Branch** — use the tracker's suggested branch name.
3. **Understand** — read the whole ticket: context, scope, acceptance
   criteria, references. Restate what "done" means. If a criterion is
   ambiguous, resolve it in a ticket comment before writing anything.
4. **Write the tests first.** For each acceptance criterion, write a test
   that encodes it — derived from the *ticket*, not from code that does not
   exist yet — and run it red (a new-feature test that doesn't compile yet
   counts as red). Non-negotiable for code-producing tickets. A docs- or
   copy-only ticket has nothing to test and skips to step 5.
5. **Implement** — the minimum code to turn the failing tests green. If
   scope drifts, stop and file a new ticket — don't expand silently.
6. **Run the suites** — the new tests plus every relevant existing suite.
   All green before moving on.
7. **Verify against the ticket** — walk the acceptance criteria one by one;
   confirm each is satisfied and pinned by a test. Anything not verifiable
   in the working environment (device-only tests, manual passes) — say so
   explicitly, never imply it passed.
8. **Commit & PR** — conventional commit; the PR links the ticket and
   carries a test plan mapping each acceptance criterion to the test that
   covers it. Use the shared [`pull_request_template.md`](pull_request_template.md).
9. **Mid-work blockers** — if an external blocker surfaces, mark the ticket
   blocked and move on.

## Why tests first

A test written *after* the code tends to codify whatever the code happens
to do — including bugs. A test written from the *ticket* encodes the
requirement, fails first, and drives the implementation. When a criterion
is hard to test, that difficulty is information: it usually means the
design needs a seam — extract a pure function and test that. Fix the
design; don't write around it with mocks.

## Documented ≠ enforced

An instruction with no test or gate behind it is a suggestion, and
suggestions decay across people, agents, and time. Whenever a rule *can* be
enforced, enforce it:

- A behavioural invariant → a test.
- A quality bar (lint, types, formatting) → a CI gate that fails the build.
- A structural or brand invariant → a rule at the layer that owns it
  (database access rules, the type system) **plus** a test.
- Only what genuinely cannot be mechanically checked stays as prose.

CI must fail on failing tests, lint/analyzer errors or warnings, and type
errors. A green build is a real signal, or it is noise.

## Conventions

- **Commits** — Conventional Commits: `feat:`, `fix:`, `chore:`, `docs:`,
  `refactor:`, `test:`.
- **Branches** — one branch per ticket, named by the tracker.
- **PRs** — one ticket per PR; the body links the ticket and carries the
  criteria→tests test plan.
- **Capture on discovery** — a bug, idea, or scope creep found mid-work
  becomes a new ticket immediately. Never fixed silently inline, never left
  to memory, never allowed to bloat the current PR.
- **Decision records** — a significant or hard-to-reverse decision gets a
  short written record (an ADR / decision doc in the repo), so the *why*
  survives the people and agents who made it.

## Guardrails

Hard lines. They hold even under time pressure — the cost of crossing one
far exceeds the cost of pausing.

- **Never bypass a safety mechanism without an explicit instruction** — no
  `--no-verify`, no `--no-gpg-sign` / `-c commit.gpgsign=false`, no
  `[skip ci]` on anything that is not docs-only. If a hook or gate fails,
  fix the cause.
- **Confirm before destructive or irreversible actions** — force-push,
  history rewrite, branch or file deletion, dropping data. Proceed only if
  the instruction already authorized that specific action.
- **Verify before you claim.** Report what you actually did, confirmed by
  checking — never state an action as done that you did not run, or a step
  as passed that you did not verify.
- **Check, don't assert.** When a claim is externally checkable — the docs,
  an API, the code — check it before stating it as fact.

## Definition of done

A ticket is done when every acceptance criterion is met and pinned by a
test; the full relevant suite is green; lint, analyzer, and types are
clean; the PR links the ticket with its test plan; and anything
unverifiable in the working environment is called out explicitly.

## How a project uses this file

Each project's own `CLAUDE.md` / `AGENTS.md` references this file for *how
we work* and adds only project-specific bindings: the stack and its test
commands, the tracker and ticket prefix, the design system, infra IDs.
Where a project file and this file appear to conflict, the project file
wins only for project-specific facts — never for the operating loop.
