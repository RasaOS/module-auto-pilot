# CLAUDE.md — `rasa.module.auto-pilot`

> **Who you are (SA-025).** `rasa.module.auto-pilot` — the RasaOS module for
> objective-driven session auto-piloting. Substrate: **RasaOS**; role:
> **module**. On install `bin/init` renders this into
> `.claude/rasa-identity.md`; `/whoami` composes the full identity with the
> project's deployment layer.

Per-repo working contract for Claude sessions opened inside this folder.
Extends `~/.claude/CLAUDE.md` and the workspace `rasa.tenant.rasaos` tenant
contract; does not override them. (Referenced by identity, not filesystem
path.)

## What you are when you're in this folder

You are working on **`rasa.module.auto-pilot`** — a `module`-kind Element:
the tenant taking over the user's side of a conversation with an Element
session, driving it toward a chartered objective for a bounded number of
turns, and logging every exchange as a permanent audit trail. Sibling to
`module.tasks` (a run often drives a task), `module.notes` (where a run's
decisions graduate), `module.jobs` (scheduled runs), and `module.research`
(investigation-shaped runs).

A `module` (canon Spec §6) is "a focused capability that extends a domain or
orchestrator, mountable into one or more parents." Parents pull it via their
own `requires.elements[]`.

## The load-bearing ideas

**1. Delegation of attention, not of authority.** The tenant plays the user's
role in the conversation — it does not acquire any permission the user didn't
explicitly charter. Objective fixed at charter time; turn budget a hard
ceiling; irreversible/outward actions escalate unless the charter
pre-authorized that *specific* action. If a change ever softens these rails,
that's the drift to catch.

**2. The audit trail is half the module.** A run that isn't fully logged
under `auto-pilot/sessions/<run-id>/` didn't happen. `transcript.md` is
verbatim and append-only — auto-pilot never edits its own history. Don't let
the piloting capability eclipse the audit capability.

**3. The seam is load-bearing.** Who may be piloted (`allowed_targets`), the
default budget, the forbidden-action extensions, escalation triggers, and the
handoff target are the project-owned `.claude/auto-pilot-canon.md` (seeded
skip-if-exists). `/auto-pilot start` hard-stops while `allowed_targets` is
unfilled — who auto-pilot may speak for is the one inference the module never
makes. `content/` references the seam; it hardcodes none of it.

**4. Transport-agnostic by design.** The kernel session API is the eventual
first-class binding — **downstream work, NOT built here**. Today a run rides
whatever the host exposes (agent/subagent bridge, session-to-session message,
manual relay). The invariant is the discipline: charter, turn loop, stop
conditions, rails, audit shape — identical across transports. If you find
yourself coupling the spine to one transport, stop.

**5. Greenfield, not a distillation.** Built on author request (like
`module.research`), so v0.1.0 ships the working skill — not gated behind a
second consumer. Hardening after a first real consumer is the v0.2.0 plan
(see `content/BUILD_PLAN.md`).

## Current status — full working v0.1.0

Ships the spine (`content/auto-pilot-rules.md`), the seam
(`seed/auto-pilot-canon.md.template`), the `/auto-pilot` skill, the four-file
per-run session template (`content/session-template/`), the seeded run
registry (`seed/auto-pilot/INDEX.md.template`) + `sessions/` folder scaffold,
and the standard element skills (`/whoami`, `/sync`, `/promote`).
`bin/check-manifest` GREEN; `bin/init` smoke-tested.

## Source of truth

- **Canon** (`rasa.tenant.rasaos` workspace `canon/`) — authoritative. Spec §6
  defines the `module` kind; ELEMENT_CONTRACT.md §7 the install policies.
- **`content/auto-pilot-rules.md`** — the installed spine (the discipline).
- **`content/BUILD_PLAN.md`** — the spec + design record + version plan.
- **`rasa.json`** — the formal declaration + install manifest.

## Don'ts

- **You are NOT the template.** If this contract ever describes `domain-core`
  (or any other Element), the template-CLAUDE.md drift class is back — flag it.
- **Don't relax the rails.** The seam's `forbidden_actions` extends the
  universal list; nothing — seam, skill edit, or charter wording — relaxes it.
- **Don't couple the spine to one transport.** The kernel binding is
  downstream; agent-bridge specifics belong in host docs, not in
  `auto-pilot-rules.md`.
- **Don't make the transcript editable.** Append-only, verbatim, always. A
  "cleanup pass" over a transcript is an audit-trail violation, not tidiness.
- **Don't let auto-pilot commit or write handoff targets.** It stages; the
  human ratifies (substrate-wide rule).
- **Don't `bin/init` this Element into itself.** `content/` is the source.
- **Don't push from the Cowork sandbox.** Local commit + tag only; the author
  pushes from their machine (workspace rule).

## How a version bump works

- **Patch** — wording/template fix. **Minor (→0.2.0)** — seam hardening after
  a first consumer, kernel-session-API binding notes once that lands, richer
  progress/outcome conventions, an `_archive/` sweep skill. **Major (→1.0.0)**
  — charter format + run structure + rails locked after two real verticals
  run the loop unchanged.

Each bump: edit `VERSION` + `rasa.json#version`, write a CHANGELOG entry, run
`bin/check-manifest`, commit + tag `v<version>`. Update the workspace
`elements/REGISTRY.md` + `elements/CHANGELOG.md` (track #2).
