# `rasa.module.auto-pilot` — content

What this module ships and where it installs. This file is author-time
documentation (not installed into consumer projects).

## The one-liner

The **auto-pilot** module: the tenant takes over the user's side of a
conversation with an Element session, drives it toward a chartered objective
for a bounded number of turns, and logs every exchange as a permanent audit
trail under `auto-pilot/sessions/`.

## What installs where

| Source | Installs to | Policy | What it is |
|---|---|---|---|
| `content/auto-pilot-rules.md` | `.claude/auto-pilot-rules.md` | file-replace | The spine — run model, lifecycle, the turn loop, stop conditions, the universal hard rails, the audit-trail requirements, the transport contract. Element-owned; refreshed on upgrade. |
| `content/session-template/` | `.claude/auto-pilot-session-template/` | directory-mirror | The four per-run skeleton files (charter README / transcript / progress / outcome) `/auto-pilot start` instantiates into `auto-pilot/sessions/AP-NNN-<slug>/`. Element-owned. |
| `content/skills/` | `.claude/skills/` | directory-mirror | `/auto-pilot` + the standard `/whoami`, `/sync`, `/promote`. Element-owned. |
| `seed/auto-pilot-canon.md.template` | `.claude/auto-pilot-canon.md` | skip-if-exists | **The seam** — `allowed_targets` + `default_turn_budget` + `forbidden_actions` + `escalation_triggers` + `handoff_target`. Project-owned; `/auto-pilot start` hard-stops until `allowed_targets` is filled. |
| `seed/auto-pilot/INDEX.md.template` | `auto-pilot/INDEX.md` | skip-if-exists | The run registry. Project-owned; also creates the `auto-pilot/` root. |
| `seed/auto-pilot/sessions/.gitkeep` | `auto-pilot/sessions/.gitkeep` | skip-if-exists | The session-log folder — every run's audit trail lives here. |
| `seed/rasa.lock.json.template` | `.claude/rasa.lock.json` | init-only-with-sha | Connection-Contract lockfile, SHA-stamped at init. |
| `seed/rasa-deployment.md.template` | `.claude/rasa-deployment.md` | skip-if-exists | The SA-025 deployment identity layer. Project-owned. |

## The two capabilities (the reason it exists)

1. **Pilot** — charter (objective + checkable success criteria + hard turn
   budget n + explicit pre-authorizations) → bind to the target session →
   the turn loop (compose → send → log verbatim → assess → decide) → stop
   condition (`objective-met` / `budget-exhausted` / blocked / rail hit /
   futility / user interrupt) → outcome + staged handoff. Lifecycle:
   `chartered → active ⇄ paused → concluded → archived`.
2. **Audit** — folder-per-run under `auto-pilot/sessions/AP-NNN-<slug>/`
   with a fixed four-file structure, registered in `auto-pilot/INDEX.md`.
   Transcript and progress ledger are verbatim + append-only. A run that
   isn't logged didn't happen.

## The shape

Toolkit module, `requires.parent_kind: [domain, tenant]`. Pure Element-layer
convention — no kernel engine. Transport is host-agnostic (kernel session API
downstream; agent bridge or manual relay today). Cross-refs to `module.tasks`
(runs drive tasks), `module.notes` (decisions graduate there), `module.jobs`
(scheduled runs), and `module.research` (investigation-shaped runs) are all
soft (present-if-mounted; never in `requires.elements[]`).

## See also

- [`BUILD_PLAN.md`](BUILD_PLAN.md) — the full spec + design record.
- `content/auto-pilot-rules.md` — the installed spine (the discipline).
- Canon `ELEMENT_CONTRACT.md` §7 — install policies.
