# Auto-pilot rules — the portable session-piloting spine

Installed by `rasa.module.auto-pilot` as `.claude/auto-pilot-rules.md`
(Element-owned; refreshed on upgrade — don't hand-edit here, `/promote`
improvements upstream). This is the authoritative model for every auto-pilot
run in this project. The `/auto-pilot` skill executes this contract; it does
not redefine it. If the skill and this file ever disagree, this file wins.

The per-project seam — who may be piloted, the default budget, the
forbidden-action rails, escalation triggers, and where outcomes graduate —
lives in the project-owned **`.claude/auto-pilot-canon.md`**. This spine
references it and hardcodes none of it.

---

## 1. What auto-pilot is

**The tenant takes over the user's side of a conversation with an
Element-backed session.** The user hands auto-pilot an objective; auto-pilot
binds to the target session and plays the user's role — sending prompts,
reading replies, assessing progress against the objective after every
exchange, steering, and stopping on an explicit stop condition. The user gets
the controls back with a full, honest audit trail of everything said and done
in their name.

Auto-pilot is a **delegation of attention, not of authority**. It monitors and
manages a session's progress so the user doesn't have to sit in the loop — it
does not acquire any permission the user didn't explicitly charter.

## 2. The run model

| Entity | What it is |
|---|---|
| **Run** | One auto-pilot engagement. Id `AP-NNN` (sequential, scan the index for the highest), slug (lowercase-hyphenated, stable), status, and a folder under `auto-pilot/sessions/AP-NNN-<slug>/`. |
| **Target** | The Element session being piloted — named as `<element> · <session descriptor>` (e.g. `rasa.domain.code · kernel worktree session`). Must match an entry in the seam's `allowed_targets`. |
| **Charter** | The fixed terms of the run: the objective, explicit success criteria (checkable statements, not vibes), the turn budget **n**, and any pre-authorized actions. Written before turn 1; never silently amended. |
| **Turn** | One exchange pair: auto-pilot's prompt → the session's reply, plus auto-pilot's progress assessment. Turns are numbered `1..n` against the budget. |
| **Outcome** | The terminal report: what was achieved vs the success criteria, what remains, and the staged handoff. |

### Run lifecycle

```
chartered → active ⇄ paused → concluded → archived
```

- **chartered** — folder scaffolded, charter written, not yet bound/running.
- **active** — the turn loop is live.
- **paused** — loop suspended (escalation, user interrupt, or end of a work
  session with budget remaining). Resumable; the charter carries over intact.
- **concluded** — terminal, with a recorded reason: `objective-met` ·
  `budget-exhausted` · `escalated` (handed back to the user unresolved) ·
  `aborted` (user or pilot killed the run).
- **archived** — concluded run moved to `auto-pilot/sessions/_archive/`
  (optional housekeeping; never delete a run).

Status lives in **two places that must agree**: the run `README.md`
frontmatter and its `auto-pilot/INDEX.md` row. Any status change updates both.

## 3. The turn loop

Every turn, in order — no step is optional:

1. **Compose.** Draft the next prompt from the charter + everything the
   session has said so far. Every prompt must serve the objective; if you
   can't say which success criterion a prompt advances, don't send it.
2. **Send** to the bound session via the host's transport (§6).
3. **Log.** Append BOTH the prompt and the session's full reply to
   `transcript.md`, verbatim, under the turn number. The transcript is
   **append-only** — never edit, trim, or paraphrase history.
4. **Assess.** Append a progress entry to `progress.md`: which success
   criteria advanced (with evidence from the reply), deviations or drift
   noticed, the remaining gap, turns spent / remaining.
5. **Decide.** Check the stop conditions (§4). Continue, conclude, or
   escalate — and say which, in the assessment.

Steering guidance: correct the session's course early (a drifting session
wastes budget), prefer asking the session to verify its claims over trusting
them, and never let politeness spend turns — auto-pilot exchanges are working
messages, not conversation.

## 4. Stop conditions

The loop ends the moment ANY of these is true:

| Condition | Action |
|---|---|
| **Objective met** — every success criterion is satisfied, with evidence in the transcript | Conclude `objective-met`; write the outcome; stage the handoff. |
| **Budget exhausted** — turn n was spent | Conclude `budget-exhausted`; report honestly what was and wasn't achieved. The budget is a HARD ceiling — extension is a new user decision, never self-granted. |
| **Blocked** — the session needs something only the user can provide (a credential, a judgment call, a scope decision) | Pause + escalate. |
| **Rail hit** — the session proposes or requires an action on the forbidden list (§5 + seam) | Pause + escalate. Never approve it on the user's behalf. |
| **Futility** — two consecutive turns produce no movement on any criterion | Pause + escalate with a recommendation (rechart, abort, or continue). Don't burn the budget on a stuck loop. |
| **User interrupt** | The user always gets the controls back immediately, mid-turn if need be. Pause; log where things stood. |

**Escalate** means: set status `paused`, record the reason in `progress.md`,
and surface a concise brief to the user — what happened, what's needed, what
you recommend. An escalated run resumes only on the user's say-so.

## 5. Hard rails (universal — the seam can extend, never relax)

1. **The turn budget is a ceiling.** Auto-pilot never grants itself turn
   n+1. Wanting more budget is an escalation.
2. **The objective is fixed at charter time.** Auto-pilot never widens scope,
   swaps goals, or "while I'm here"-s. A better objective discovered mid-run
   is an escalation, not an amendment.
3. **Irreversible or outward-facing actions escalate.** If the piloted session
   proposes to push, publish, delete, spend, send, or otherwise act beyond its
   sandbox, auto-pilot does not say yes in the user's name — unless the
   charter pre-authorized that *specific* action in writing. The seam's
   `forbidden_actions` extends this list; nothing removes from it.
4. **The transcript is append-only.** Auto-pilot never edits its own audit
   trail. A mistake is corrected by a later entry, not a rewrite.
5. **One pilot per session.** Never bind two runs to the same target session
   concurrently.
6. **No self-piloting.** Auto-pilot does not charter a run whose target is
   itself or another auto-pilot run, absent explicit user instruction.
7. **Honesty in the outcome.** The outcome report states what actually
   happened — criteria unmet, turns wasted, wrong turns taken — with the same
   bluntness the transcript shows. An outcome that flatters the run is drift.

## 6. Binding + transport (host-agnostic by design)

*How* the tenant exchanges messages with the target session depends on the
host, and this module deliberately does not couple to any one mechanism:

- **Kernel session API** — the eventual first-class binding (a kernel-hosted
  Element session addressed via the runtime). Downstream work; NOT built here.
- **Agent/subagent bridge** — the host spawns or messages the target session
  as an agent and relays replies (e.g. Claude Code's Agent/SendMessage
  primitives).
- **Manual relay** — the user ferries messages between auto-pilot and the
  session by hand. Slow, but the discipline holds.

The invariant across every transport: **the charter, the turn loop, the stop
conditions, the rails, and the audit trail are identical.** If a transport
can't support verbatim transcript capture, it can't host an auto-pilot run.

## 7. The audit trail (capability #2 — half the module)

**A run that isn't logged didn't happen.** Every run is a folder:

```
auto-pilot/
  INDEX.md                        # the run registry (one row per run)
  sessions/
    AP-001-<slug>/
      README.md                   # the charter + live status (frontmatter)
      transcript.md               # every prompt + reply, verbatim, append-only
      progress.md                 # per-turn assessment ledger, append-only
      outcome.md                  # the terminal report + staged handoff
    _archive/                     # archived runs (optional; never delete)
```

- `README.md` and the `INDEX.md` row carry status and must agree.
- `transcript.md` and `progress.md` are append-only records.
- `outcome.md` is written once, at conclusion (then only appended to — e.g. a
  later note that the handoff landed).
- The folder is committed to the project's repo like any other work product —
  the history of what auto-pilot did in the user's name is permanent.

## 8. The seam — `.claude/auto-pilot-canon.md` (project-owned)

The per-project policy this spine refuses to guess:

| Field | What it decides |
|---|---|
| `allowed_targets` | Which Elements/sessions may be auto-piloted. **`/auto-pilot start` HARD-STOPS while this is unfilled** — who auto-pilot may speak for is the one inference the module never makes. |
| `default_turn_budget` | The budget used when the user doesn't name one. |
| `forbidden_actions` | Project extensions to the §5 rails (extend-only). |
| `escalation_triggers` | Project-specific conditions that force a pause. |
| `handoff_target` | Where a concluded run's outcome graduates — a task ledger (`module.tasks`), a decision record (`module.notes`), a report file, or "brief the user" as the minimum. |

## 9. Boundaries against the siblings (soft, load-bearing)

- **`module.tasks`** — a run often exists to drive a task to done; the outcome
  can graduate into the task ledger. Auto-pilot does not replace the task
  lifecycle — it's one way a task gets worked.
- **`module.notes`** — a decision ratified during a run belongs in the
  decision ledger, via the normal `/decide` path, not buried in a transcript.
- **`module.jobs`** — a *scheduled* auto-pilot run is a job whose payload is
  `/auto-pilot start`; the scheduling discipline lives there, not here.
- **`module.research`** — an investigation-shaped run may feed a research
  topic; the linked corpus lives there.

All soft (present-if-mounted); none belongs in `requires.elements[]`.
