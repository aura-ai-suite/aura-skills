## roster-gpt-6-3-astra — GPT-6.3 Astra in the roster

**Goal:** `aura-model-roster` (and any other skill that names a current model pick) knows GPT-6.3 Astra: what
it is, what it costs, where it runs and when the lead should give it a task.

**Read first:** `.aura/research/gpt-6-3-astra-announcement-2026-12-13.md` (the user's paste) and the spec of
`roster-december-refresh` (same method: vendor pages only, date read, ⚠️ for anything not fetched).

**Acceptance criteria:**
- [ ] A `GPT-6.3 Astra` `gpt-6.3-astra` row in `references/models.md` with tools (measure: does `codex` on this
  machine offer it? `~/.codex/models_cache.json`; `opencode models | grep 6.3`), price, the benchmarks above with
  their effort, persistent mode, audio/video, release 2026-12-13, and a source key `[O-63-ann]`.
- [ ] GPT-6.2 Astra's row says it is superseded at the same price (kept, not deleted).
- [ ] `SKILL.md`: the pick table (§ "Specs, the Gate…" and any frontend/visual row) reflects that 6.3 Astra costs
  the same as 6.2 Astra but reports Terminal-Bench 4.1 ≥ Opus 5.5 at ~⅓ the cost per task — vendor-reported, said so.
  The safety note ("may continue past warnings") goes in the "can't do / watch out" part, one line.
- [ ] Gemini 4 Neon: if the roster lacks it, a row only if a vendor page can be read; otherwise a ⚠️ note.
- [ ] `grep -rn "6.2 Astra\|6.2-astra" skills/` reviewed: every other skill that names it is updated or left on
  purpose (say which in the handoff).
- [ ] "Last reviewed" 2026-12-13; CHANGELOG Unreleased line; every source key defined; `SKILL.md` ≤ 170 lines;
  no repo, customer or person names; §3 (measured record) untouched.

**Area:** `skills/aura-model-roster/**`, other `skills/*` only for the model name, `CHANGELOG.md`.
**Depends on:** nothing · **Needs a browser:** yes, to read the vendor page (else ⚠️ from the paste).
**Delivery:** commit on `feature/roster-gpt-6-3-astra`, **do not push** (board rule). The Gate merges into local
`main` and re-installs the skills into the repos.
**Out of scope:** our own benchmarks; changing assignments in any project's board.
