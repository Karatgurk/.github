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

- [`AGENTS.md`](AGENTS.md) — the operating loop, conventions, and
  engineering principles. The brain.
- [`LESSONS.md`](LESSONS.md) — cross-project engineering lessons.
- [`pull_request_template.md`](pull_request_template.md) — the shared PR
  template; GitHub applies it org-wide automatically.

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

## Roadmap

- Reusable CI workflows under `.github/workflows/` that each project calls,
  so the "CI must gate" principle in `AGENTS.md` is enforced, not just
  described.
- `SECURITY.md` / `CONTRIBUTING.md` — also propagate org-wide if added here.
