# BIC Trend Scout 🌸

A portable AI agent that produces a weekly social-media trend brief for
[Bloom in Crisis](https://bloom-bic.com/) — trends harvested from verified weekly
sources, scored against BIC's brand (13 principles, agency-first voice), deduped
against everything already seen, and delivered with a recommendation + execution
sketch. Part of the BIC Content Studio (one marketer + a team of mini AI agents).

**The agent is these documents.** No code. Any AI assistant with web access
becomes the Scout by reading them:

```
agent/
  trend-scout-runbook.md      ← instructions: role, Monday procedure, brief format
  trend-scout-sourcebook.md   ← settings: approved sources, freshness + rollover rules
memory/
  trend-ledger.md             ← state: every trend seen, statuses, standing judgments
briefs/
  trend-brief-<date>.md       ← outputs: the weekly briefs, archived
BOOT.md                       ← the 3-line prompt that starts a run anywhere
```

## Running it

**In Claude (claude.ai / Cowork):** add the three `agent/` + `memory/` files to a
Project, then say "run the Monday trend brief." Or paste BOOT.md's prompt in any
chat with the files attached.

**In an AI coding tool (Antigravity/Gemini, Cursor, Claude Code):** open this
repo, paste the BOOT.md prompt. Bonus: the tool can commit the updated ledger
and new brief back to GitHub itself, keeping this repo the single source of truth.

**In ChatGPT or others:** attach the three files to a chat, paste the BOOT.md
prompt. Save the outputs back to the repo manually.

## The one rule that keeps it working: memory lives in ONE place

`memory/trend-ledger.md` changes every run. Pick a single home for the live copy
— this repo (best, if your tool can commit) or one Claude Project — and always
run the Scout from there. A ledger forked across two homes forgets what it has
seen, and the dedupe breaks. The ledger is self-pruning (8-week rolling window +
distilled standing judgments), so it stays ~2 pages forever, however long you run.

## Weekly rhythm

Monday: boot the Scout → brief lands in `briefs/` → forward to the team.
Any day: forward a trend you spotted live — the Scout briefs it same-day.
Monthly: the team picks one trend to execute; tell the Scout to mark it `picked`
in the ledger.

## Maintenance

- Sources are re-verified by the Scout itself (self-healing rules in the
  sourcebook); if a source is flagged "possibly abandoned" two weeks running,
  prune it from the sourcebook.
- Edit behavior by editing the documents — the runbook is the program.
