# BUILD_PLAN — `rasa.module.auto-pilot`

The v0.1.0 specification + design record. Author-time documentation; not
installed into consumer projects.

## Why this module exists

The user asked for it directly (2026-07-10): *"the tenant will take over for
the user in talking/chatting with an element via a session. the tenant will
get bound to the session and they will communicate back and forth (n) times.
the tenant will be given an objective or goal to work towards during the
conversation, essentially monitoring and managing the session's progress for
the user"* — plus *"a folder for all auto-pilot sessions to get logged and
documented to keep an audit trail and history."*

That is two capabilities, and they carry equal weight:

1. **Pilot** — objective-driven, budget-bounded delegation of the user's side
   of a session conversation to the tenant.
2. **Audit** — a permanent, verbatim, folder-per-run history of everything
   auto-pilot said and did in the user's name.

## The entity model

- **Run** (`AP-NNN` + slug) — one engagement; a folder under
  `auto-pilot/sessions/`.
- **Target** — the Element session being piloted; must match the seam's
  `allowed_targets`.
- **Charter** — objective + checkable success criteria + hard turn budget n +
  explicit pre-authorizations. Fixed at start; amended only by the user,
  dated.
- **Turn** — one exchange pair + its progress assessment. `1..n`.
- **Outcome** — the terminal report: criteria vs results, remainder, wrong
  turns, staged handoff.

Lifecycle: `chartered → active ⇄ paused → concluded(reason) → archived`,
reasons `objective-met | budget-exhausted | escalated | aborted`.

## Design decisions (and why)

1. **Delegation of attention, not authority.** The single most important
   framing. Auto-pilot acts in the user's name, so the rails are structural,
   not advisory: hard budget ceiling, fixed objective, escalate-on-
   irreversible, append-only transcript, one-pilot-per-session, no
   self-piloting, honest outcomes. The seam may *extend* the forbidden list,
   never relax it — an asymmetry chosen deliberately.
2. **The seam hard-stop is `allowed_targets`.** Every module in this family
   refuses exactly one inference (`module.tasks`: what "done" means;
   `module.research`: where findings graduate). For auto-pilot it is *who it
   may speak for*. An unfilled seam means no runs, full stop.
3. **Transport-agnostic.** The kernel session API (the real binding) is
   downstream Phase work — the module would be stillborn if it waited, and
   wrong if it coupled to today's stopgap (agent bridge / manual relay). So
   the spine specifies the invariants (charter, loop, stop conditions, rails,
   audit shape) and names the transports without depending on any. The
   litmus: *a transport that can't support verbatim transcript capture can't
   host a run.*
4. **Four files per run, not one.** Charter (README, mutable frontmatter),
   transcript (append-only verbatim), progress (append-only assessments),
   outcome (written once at conclusion). Separating the verbatim record from
   the assessments keeps the audit trail incorruptible while letting the
   analysis breathe. Mirrors `module.research`'s five-file topic shape.
5. **Futility stop.** Two consecutive turns with no criterion movement →
   escalate. Without it, a stuck loop silently burns the whole budget — the
   exact failure a monitoring module exists to prevent.
6. **One skill, many operations.** `/auto-pilot` carries
   start/loop/escalate/pause/resume/status/conclude/list-archive as
   operations (the `module.tasks` `/task` pattern) rather than a skill per
   verb — the loop is one coherent discipline, not six features.

## The skill contract

`/auto-pilot` executes `auto-pilot-rules.md`; it never redefines it. Hard
behaviors: seam hard-stop; charter-before-turn-1; verbatim logging before
acting on a reply; status changed in README + INDEX together; escalate early;
stage handoffs, never write durable targets; never auto-commit.

## The version plan

- **v0.1.0 (this)** — full working module: spine, seam, skill, session
  template, seeded registry + sessions folder, standard element skills,
  canon-required plumbing.
- **v0.2.0** — hardening after a first real consumer: seam field adjustments,
  richer progress/outcome conventions, an archive-sweep operation, and —
  if the kernel session API has landed — the first-class binding notes.
- **v1.0.0** — charter format + run structure + rails locked after two real
  verticals run the loop unchanged.

## Open questions (tracked, not blocking)

- **Multi-session runs** — one objective driven across several target
  sessions (e.g. a frontend + a kernel session). Out of scope for v0.1.0;
  today that's N runs with one shared objective in their charters.
- **Budget denominations** — turns are the v0.1.0 budget unit; wall-clock or
  token budgets may matter for kernel-hosted runs later.
- **Cross-run analytics** — "how much budget do runs against target X
  typically need?" — an INDEX rollup concern; revisit at v0.2.0 with real
  data.
