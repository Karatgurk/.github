# Karatgurk org defaults

GitHub serves a repository named `.github` as the **default provider** for
every other repository in the Karatgurk organization. This repo holds two
things:

1. **Shared community-health files that propagate automatically** —
   `pull_request_template.md` applies to every repo in the org that does not
   define its own.
2. **The engineering brain** — `AGENTS.md` and `LESSONS.md` — the canonical
   statement of how we work. These do *not* auto-propagate; each project
   references them.

## Contents

- [`AGENTS.md`](AGENTS.md) — the operating loop, conventions, guardrails,
  and engineering principles. The brain.
- [`LESSONS.md`](LESSONS.md) — cross-project engineering lessons.
- [`pull_request_template.md`](pull_request_template.md) — the shared PR
  template; GitHub applies it org-wide automatically.
- [`SECURITY.md`](SECURITY.md) — how to report a vulnerability; also
  propagates org-wide.
- [`.github/ISSUE_TEMPLATE/config.yml`](.github/ISSUE_TEMPLATE/config.yml)
  — keeps GitHub issues open for product work and routes security reports
  to private reporting.

## How a project consumes this

- **PR template** — automatic. A repo inherits it unless it defines its own.
- **The brain** — each project's `CLAUDE.md` / `AGENTS.md` carries a
  one-line pointer to [`AGENTS.md`](AGENTS.md) here, and adds only
  project-specific bindings (stack, test commands, tracker prefix, design
  system, infra IDs).

When a project file and `AGENTS.md` appear to conflict, the project file
wins only for project-specific facts — never for the operating loop.

## Changing a practice

Edit it here. This repo is the single source of truth for how we work.

## Roadmap — the enforcement layer

Deliberately not switched on yet: enforcement gates change how fast work
moves, so flipping them on is a conscious decision, not a default.

- Reusable CI workflows under `.github/workflows/` that each project calls,
  so the "CI must gate" principle in `AGENTS.md` is enforced, not just
  described.
- Org rulesets — require a PR and passing checks before merge to `main`,
  and block force-pushes — applied org-wide from organization settings.
