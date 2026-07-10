# Rasa · Module · Auto-Pilot

**Canonical name:** `rasa.module.auto-pilot`
**Repo / folder:** `module-auto-pilot`
**Kind:** `module` (canon Spec §6)
**Contract:** Element Contract v1.3.0
**Version:** 0.1.0 (full working module — spine + seam + skill + session template)
**Status:** Live — pushed to [RasaOS/module-auto-pilot](https://github.com/RasaOS/module-auto-pilot) (public), `main` + tag `v0.1.0` (2026-07-10).

## What this is

A portable **session auto-pilot**, mountable into any domain or tenant. The
tenant takes over the user's side of a conversation with an Element session:
give it an objective, success criteria, and a turn budget **n**, and it drives
the exchange back and forth — monitoring and managing the session's progress
on the user's behalf — then hands back the controls with a full audit trail.

## The two capabilities

### 1 — Pilot

A **run** is chartered, bound, looped, and concluded:

```
charter (objective + success criteria + turn budget n + pre-authorizations)
  → bind to the target session (host transport)
  → turn loop ×n: compose → send → log verbatim → assess progress → decide
  → stop condition: objective-met | budget-exhausted | blocked | rail hit | futility
  → outcome report + staged handoff
```

Lifecycle: `chartered → active ⇄ paused → concluded → archived`.

**Hard rails** (universal; the seam extends, never relaxes): the budget is a
ceiling, the objective is fixed, irreversible/outward actions escalate,
the transcript is append-only, one pilot per session, no self-piloting,
honest outcomes.

### 2 — Audit

Every run is a folder — the permanent history of what auto-pilot said and did
in the user's name:

```
auto-pilot/
  INDEX.md                    # run registry (one row per run)
  sessions/
    AP-001-<slug>/
      README.md               # the charter + live status
      transcript.md           # every prompt + reply, verbatim, append-only
      progress.md             # per-turn assessment ledger, append-only
      outcome.md              # terminal report + staged handoff
    _archive/                 # archived runs (never deleted)
```

## The skill

| Skill | Does |
|---|---|
| `/auto-pilot` | charter a run, drive the turn loop, escalate, pause/resume, status, conclude (stage handoff), list/archive |

(Plus the standard element skills: `/whoami`, `/sync`, `/promote`.)

## The seam (the per-project things)

Who may be piloted (`allowed_targets`), the default turn budget, the
forbidden-action extensions, escalation triggers, and where an outcome
graduates (`handoff_target`) are project-owned, in
`.claude/auto-pilot-canon.md` (seeded skip-if-exists). **`/auto-pilot start`
hard-stops until `allowed_targets` is filled** — who auto-pilot may speak for
is the one inference the module refuses to make.

## Boundary (read this)

- **Transport-agnostic.** The kernel session API is the eventual first-class
  binding (downstream; not built here). Today a run rides whatever the host
  exposes — agent/subagent bridge, session-to-session message, or manual
  relay. The discipline (charter, loop, rails, audit) is invariant.
- **Not a task manager** — `module.tasks` owns the task lifecycle; a run is
  one way a task gets worked, and outcomes can graduate into the ledger.
- **Not a decision ledger** — a decision ratified during a run belongs in
  `module.notes` via `/decide`, not buried in a transcript.
- **Not a scheduler** — a recurring run is a `module.jobs` job whose payload
  is `/auto-pilot start`.

## Install

`bin/init [target-dir]` reads `rasa.json` and applies each `element.files[]` /
`seed.files[]` entry by its declared policy (no hardcoded file list). Installs
the spine + session template + skills into `.claude/`, seeds the seam + run
registry + `sessions/` folder + lockfile, clones the `/kit` reference copy,
and stamps the SA-025 identity layer.

## See also

- `content/auto-pilot-rules.md` — the installed spine (the discipline).
- `content/BUILD_PLAN.md` — the full spec + design record.
- `../module-tasks/` · `../module-notes/` · `../module-jobs/` ·
  `../module-research/` — the soft-referenced siblings.
- `../REGISTRY.md` — the live workspace snapshot.
