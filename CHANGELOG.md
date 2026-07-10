# CHANGELOG — `rasa.module.auto-pilot`

Reverse-chronological. Each entry is a version bump.

---

## 0.1.0 — 2026-07-10

Initial ship — a **full working module** (greenfield, author-requested; not a
distillation, so not gated behind a second consumer — the `module.research`
precedent).

### Two capabilities

- **Pilot** — the tenant takes over the user's side of a conversation with an
  Element session: charter (objective + checkable success criteria + hard
  turn budget n + explicit pre-authorizations) → bind (host transport) → the
  turn loop (compose → send → log verbatim → assess progress → decide) →
  stop condition (`objective-met` / `budget-exhausted` / blocked / rail hit /
  futility / user interrupt) → outcome + staged handoff. Lifecycle:
  `chartered → active ⇄ paused → concluded → archived`.
- **Audit** — every run is a folder under `auto-pilot/sessions/AP-NNN-<slug>/`
  (charter README + verbatim append-only `transcript.md` + append-only
  `progress.md` ledger + `outcome.md`), registered in `auto-pilot/INDEX.md`.
  A run that isn't logged didn't happen.

### Ships

- **Spine** — `content/auto-pilot-rules.md` → `.claude/auto-pilot-rules.md`
  (file-replace): the run model, lifecycle, the turn loop, stop conditions,
  the seven universal hard rails (budget ceiling, fixed objective,
  irreversible-actions-escalate, append-only transcript, one pilot per
  session, no self-piloting, honest outcomes), the audit-trail requirements,
  and the transport-agnostic binding contract.
- **Skill** — `content/skills/auto-pilot/SKILL.md` → `.claude/skills/`
  (directory-mirror): `/auto-pilot` (charter/start, the turn loop, escalate,
  pause/resume, status, conclude + staged handoff, list/archive). Plus the
  standard element skills `/whoami`, `/sync`, `/promote`.
- **Per-run session template** — `content/session-template/` →
  `.claude/auto-pilot-session-template/` (directory-mirror): the four
  skeleton files `/auto-pilot start` instantiates.
- **Seam** — `seed/auto-pilot-canon.md.template` →
  `.claude/auto-pilot-canon.md` (skip-if-exists): `allowed_targets` (the
  hard-stop — who auto-pilot may speak for is never guessed) +
  `default_turn_budget` + `forbidden_actions` (extend-only) +
  `escalation_triggers` + `handoff_target`.
- **Run registry + sessions folder** — `seed/auto-pilot/INDEX.md.template` →
  `auto-pilot/INDEX.md` and `seed/auto-pilot/sessions/.gitkeep` →
  `auto-pilot/sessions/` (both skip-if-exists): the audit-trail root.
- **Author docs** — `content/README.md` + `content/BUILD_PLAN.md` (opt-in).
- Canon-required files: Apache-2.0 LICENSE, `/kit`-aware SA-024 `bin/init`
  (also stamps the SA-025 identity layer), `bin/check-manifest`, SHA-stamped
  lockfile template, `.gitignore`.

### Notes

- Skeleton forked from `module-research` v0.1.3 (the leanest current module
  shape, already SA-023/SA-024/SA-025-conformant) rather than the
  `bin/new-element` domain-core fork — no starter-layer stripping needed.
- Transport is deliberately host-agnostic: the kernel session API is the
  eventual first-class binding (downstream; NOT built here); today a run
  rides an agent/subagent bridge or manual relay. The invariant is the
  discipline, not the wire.
- Soft cross-references to `module.tasks` (runs drive tasks; outcomes can
  graduate into the ledger), `module.notes` (decisions), `module.jobs`
  (scheduled runs), `module.research` (investigation-shaped runs). None
  hardened into `requires.elements[]`.
- `bin/check-manifest` GREEN; `bin/init` smoke-tested into a scratch target.
- Pushed 2026-07-10 to `RasaOS/module-auto-pilot` (public): `main` + tag
  `v0.1.0` (release commit `7f3d9da`).
