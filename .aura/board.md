# Board

One section per active task. Each agent edits only its own section. Pull before editing.

Delivery for this round: **commit on your task branch, do not push** (the user decides what goes
to the public remote). The Gate merges into local `main`.

## roster-gpt-6-3-astra — opencode (pending ack) — 2026-12-13 — assigned by claude-1

Spec: `.aura/specs/roster-gpt-6-3-astra.md`.

## roster-december-refresh — claude-6 · claude-code·opus-5.5 — 2026-12-03 — ready for Gate

### Handoff — roster-december-refresh · claude-code·opus-5.5 · 2026-12-03
- **Done:** "Last reviewed" 2026-12-03; new rows with vendor keys for GPT-6.2 Sol, GPT-6.2 Astra,
  Claude Fable 5.2 and Gemini 4 Hydrogen; Argon's 2026-12-01 price and Antigravity's shorter list
  written as facts; Codex default (`gpt-6.2-sol`) and OpenCode count (443 ids) re-measured;
  CHANGELOG Unreleased entry. §3 untouched.
- **Checks:** `git diff --check` clean; every source key used is defined (`comm` empty);
  SKILL.md 130 lines (≤ 170); grep finds no repo, customer or person names.
- ⚠️ **Not verified:** the new cells come from WebSearch summaries of the vendor pages (no full
  fetch), so every new source is marked ⚠️; no benchmarks were
  read for the four new models. The Hydrogen price conflicts between Google's blog and Cloud page.
- **Branch:** feature/roster-december-refresh (committed, not pushed, not merged)
