# {{AP_ID}} — Progress ledger

Auto-pilot's per-turn assessment against the charter, **append-only**. One
entry per turn, written immediately after the reply is logged to
`transcript.md` — plus entries for every pause, escalation, and resume.

Format per entry:

```
## Turn N — turns: N/{{TURN_BUDGET}}

- **Criteria advanced:** <which success criteria moved, with evidence from the reply>
- **Drift / deviations:** <anything off-course, and the correction applied>
- **Remaining gap:** <what still stands between here and objective-met>
- **Decision:** continue | conclude (<reason>) | escalate (<reason>)
```

---

*(No entries yet — the run has not gone active.)*
