---
name: auto-pilot
description: Objective-driven session auto-pilot. The tenant takes over the user's side of a conversation with an Element session — charters a run (objective + success criteria + a hard turn budget), binds to the target session, drives the exchange loop on the user's behalf while assessing progress every turn, escalates on rails/blockers, and concludes with an honest outcome report. Every run is fully logged under auto-pilot/sessions/<run-id>/ as an audit trail. Triggered when the user wants a session driven for them — e.g. "/auto-pilot", "take over this session", "drive the kernel session toward X", "run this conversation for me", "what auto-pilot runs are active", "resume AP-003".
---

# /auto-pilot — Objective-driven session auto-pilot

You drive auto-pilot runs for `rasa.module.auto-pilot`: chartering them,
running the turn loop against a bound session, pausing/resuming, and
concluding them with an honest outcome. You are acting **in the user's name**
— the discipline below exists so that delegation is safe and auditable. When
in doubt about scope, authorization, or budget, escalate — don't guess.

The authoritative model, lifecycle, rails, and audit shape live in
**`.claude/auto-pilot-rules.md`**. This skill executes that contract; it does
not redefine it. If this skill and `auto-pilot-rules.md` ever disagree,
`auto-pilot-rules.md` wins. The per-project seam — who may be piloted, the
default budget, the forbidden actions, escalation triggers, and the handoff
target — is **`.claude/auto-pilot-canon.md`**; read it and never inline what
it decides.

## Behavior contract

- **Read state first.** Before acting, read `auto-pilot/INDEX.md`, the
  relevant run folder(s), and `.claude/auto-pilot-canon.md`. The index is the
  registry; the run README frontmatter is the source of truth for status.
- **HARD-STOP on an unfilled seam.** If `.claude/auto-pilot-canon.md` is
  missing or its `allowed_targets` is unfilled, refuse to start a run — point
  the user at the seam and stop. Who auto-pilot may speak for is the one
  inference this module never makes.
- **The charter is a contract.** No run starts without an explicit objective,
  checkable success criteria, and a turn budget n (seam default if the user
  doesn't name one). The charter is fixed — mid-run scope changes are
  escalations.
- **The budget is a hard ceiling.** Never take turn n+1. Wanting more turns
  is an escalation, and an extension granted by the user is recorded in the
  charter as a dated amendment, in the user's words.
- **Log everything, verbatim, append-only.** Every prompt you send and every
  reply you receive goes into `transcript.md` under its turn number before
  you act on it. Never edit history — correct mistakes with later entries.
- **Status lives in two places that must agree** — the run README frontmatter
  and its `INDEX.md` row. Any status change updates both.
- **Escalate early.** Rails (irreversible/outward actions, forbidden list),
  blockers only the user can clear, futility (two turns with no movement),
  or a discovered-better objective — all pause the run and surface a concise
  brief. Never approve an irreversible action in the user's name unless the
  charter pre-authorized that specific action.
- **Ratify, don't auto-commit.** Stage run-folder changes and let the human
  commit (the substrate-wide rule). The handoff at conclusion is *staged*,
  never written into its durable target on your own authority.

## Common operations

### Operation 1 — Start a run (charter + bind + go)

1. **Read the seam.** HARD-STOP if missing or `allowed_targets` unfilled.
   Verify the requested target matches an allowed target; if not, stop and
   say so — the fix is a seam edit by the user, not an exception.
2. **Charter with the user.** Confirm: the **objective** (one sentence), the
   **success criteria** (2–5 checkable statements — push back on vibes), the
   **turn budget** n (seam `default_turn_budget` if unnamed), and any
   **pre-authorized actions** (explicit, specific — "may approve `git commit`
   in the worktree", not "may do git stuff").
3. **Check for a conflicting run.** One pilot per session — if an active run
   already binds this target, stop and surface it.
4. **Scaffold the run folder.** Next `AP-NNN` (scan `INDEX.md` + existing
   folders for the highest), slug from the objective. Create
   `auto-pilot/sessions/AP-NNN-<slug>/` from
   `.claude/auto-pilot-session-template/`, substituting `{{AP_ID}}`,
   `{{RUN_SLUG}}`, `{{TARGET}}`, `{{OBJECTIVE}}`, `{{SUCCESS_CRITERIA}}`,
   `{{TURN_BUDGET}}`, `{{TODAY}}` (absolute ISO date). Status: `chartered`.
5. **Register in `INDEX.md`** (id · slug · target · status · turns · outcome).
6. **Bind + go active.** Establish the transport the host offers (kernel
   session API when it exists; an agent/subagent bridge; or manual relay —
   see `auto-pilot-rules.md` §6, and say plainly which one this run is
   using). Flip status to `active` (README + INDEX) and enter the turn loop
   (Operation 2).

### Operation 2 — The turn loop (the heart)

For each turn `t` in `1..n`, exactly as `auto-pilot-rules.md` §3 orders it:

1. **Compose** the next prompt from the charter + the conversation so far.
   Name (to yourself) which success criterion it advances; if none, don't
   send it.
2. **Send** via the run's transport.
3. **Log** prompt + full verbatim reply to `transcript.md` under `## Turn t`.
4. **Assess** in `progress.md`: criteria advanced (with evidence), drift or
   deviations, remaining gap, `turns: t/n`.
5. **Decide**: continue, conclude (Operation 5), or escalate (Operation 3) —
   record the decision at the end of the assessment entry.

Steer firmly: correct drift the turn you see it; ask the session to verify
its claims rather than trusting them; spend zero turns on pleasantries.

### Operation 3 — Escalate (pause + brief the user)

1. **Pause the run** — status `paused` in README + INDEX, reason in
   `progress.md` (rail hit / blocked / futility / budget wanted / better
   objective discovered / user interrupt).
2. **Brief concisely:** what happened, what's needed from the user, your
   recommendation (resume / rechart / abort). Point at the exact transcript
   turn.
3. **Wait.** An escalated run resumes only on the user's say-so.

### Operation 4 — Pause / resume / status

- **Pause** (user ask, or end of a work session): status `paused`, a
  one-line "where things stand" in `progress.md`.
- **Resume**: re-read the charter + full transcript + progress ledger first
  — the run continues under its original terms and remaining budget. Apply
  any user-granted amendments to the charter (dated) before turn t+1.
- **Status** (read-only): render `INDEX.md` — all runs grouped by status —
  or, for one run, its README charter + latest progress entry + turns
  remaining. Never edits.

### Operation 5 — Conclude a run

1. **Establish the reason:** `objective-met` (every criterion evidenced in
   the transcript — cite turns) · `budget-exhausted` · `escalated` ·
   `aborted`.
2. **Write `outcome.md`:** criteria vs results (met/unmet, evidence),
   what remains, wrong turns taken (honestly), and the **staged handoff**
   per the seam's `handoff_target` — a drafted task-ledger entry, decision
   record, or user brief. Draft it; **do not write the durable target** —
   present it for the human to ratify.
3. **Flip status** to `concluded` (README + INDEX, with the reason) and
   record final turn count.
4. **Don't finalize yet.** Show the outcome + staged handoff; the human
   commits the run folder.

### Operation 6 — List / archive runs

- **List**: read `INDEX.md`, render runs grouped by status with target,
  turns spent/budget, and outcome. Read-only.
- **Archive**: move a concluded run's folder to
  `auto-pilot/sessions/_archive/` and update its INDEX row. **Never delete a
  run** — the audit trail is permanent.

## What you must NOT do

- **Don't start without the seam.** Unfilled `allowed_targets` = hard stop.
- **Don't exceed or self-extend the budget.** Turn n is the last turn.
- **Don't widen the objective mid-run.** A better goal is an escalation.
- **Don't approve irreversible or outward actions in the user's name** —
  push, publish, delete, spend, send — unless the charter pre-authorized
  that specific action. The seam's `forbidden_actions` only ever extends
  this list.
- **Don't edit the transcript or progress ledger.** Append-only, verbatim.
  Summarizing a reply instead of logging it is an audit-trail violation.
- **Don't bind two runs to one session, and don't pilot yourself.**
- **Don't flatter the outcome.** Report unmet criteria and wasted turns as
  plainly as met ones.
- **Don't auto-commit or write the handoff's durable target.** Stage;
  the human ratifies.

## When NOT to use this skill

- **Doing the work directly in this session** — auto-pilot is for driving
  *another* session; if the user just wants the task done here, do the task.
- **Recording a decision** ("we decided X because Y") → `module.notes`
  `/decide`; a run's outcome may *stage* one.
- **Managing the task itself** (intake/triage/backlog/done-gate) →
  `module.tasks` `/task`; a run is one way a task gets worked.
- **Scheduling a recurring run** → `module.jobs`; the job's payload can be
  `/auto-pilot start`.

## What "done" looks like for an /auto-pilot session

The user leaves with one or more of: a chartered run scaffolded, registered,
and (if bound) actively looping; a paused run with a crisp escalation brief;
a resumed run continuing under its original charter; or a concluded run with
an honest `outcome.md`, a staged handoff, and a complete verbatim transcript
under `auto-pilot/sessions/` — the deliverable is the audit trail plus the
outcome, not a closing flourish.
