# Board

One section per active task. Each agent edits only its own section. Pull before editing.

Delivery for this round: **commit on your task branch, do not push** (the user decides what goes
to the public remote). The Gate merges into local `main`.

## roster-gpt-6-3-astra — opencode · deepseek-v4.1-flash — 2026-12-13 — assigned by claude-1

Spec: `.aura/specs/roster-gpt-6-3-astra.md`. Status: **built, committed, not pushed** (handoff below).

### Handoff — roster-gpt-6-3-astra · deepseek-v4.1-flash · 2026-12-13
- **Done:** `GPT-6.3 Astra` (`gpt-6.3-astra`) row in `references/models.md`: tools (Codex picker + this
  machine's `config.toml` at 272K/run; OpenCode `openai/` and `openrouter/`), $8 / $40 ($0.40, unchanged
  vs 6.2), the vendor's benchmarks with their cost per task, persistent mode, native audio/video, release
  2026-12-13, `[O-63-ann]`/`[O-63-model]`. GPT-6.2 Astra's row kept and marked superseded at the same
  price. `SKILL.md`: "Last reviewed" 2026-12-13, frontier row now Opus 5.5 + 6.3 Astra (Terminal-Bench
  4.1 67.3% at $4.40 vs 65.8% at $14.30, said to be vendor-reported), one-line watch-out for
  "continue despite warnings", a frontend bullet, a Neon bullet, OpenCode count re-measured (403 ids).
  Gemini 4 Neon was missing: added from Google's API model page and model card. CHANGELOG Unreleased line.
- **Not done:** no other skill needed a change (`grep -rn "6.2 Astra\|6.2-astra" skills/` returns only
  `aura-model-roster`); `skills-lock.json` not regenerated (the previous roster commits didn't either);
  skills not re-installed into the repos — that is the Gate's step after the merge.
- **Failed:** `https://deepmind.google/models/gemini-4-neon/` is 404; used `ai.google.dev` + the model
  card instead.
- ⚠️ **Not verified:** no model was run. The medium-effort AA figures (57.2 / 54.9 / 48.3 at $1.01 /
  $1.90 / $2.45) come from the charts in the user's paste, which the page did not transcribe — marked
  ⚠️ in the row. Google and OpenAI disagree on Neon's Terminal-Bench 4.1 score (65.2% "cheating
  adjusted" vs 61.2%): written down, not resolved. Persistent-mode numbers (78.5% vs 67.3%, KernelGen
  76.5% vs 60.8%) are the vendor's internal evals.
- **Checks:** `git diff --check` clean · every source key used is defined (`comm` empty) · SKILL.md 140
  lines (≤ 170) · all 39 table rows in `models.md` have 7 columns · §3 diff empty · `bash -n install.sh`
  ok · no person, customer or repo names in `skills/`.
- **Files:** `skills/aura-model-roster/references/models.md`, `skills/aura-model-roster/SKILL.md`,
  `CHANGELOG.md`, this section.
- **Deviations from the spec:** the spec also asked for a frontend/visual row in the pick table; there
  was none, so that fact is a bullet under the table instead of a new row.
- **Branch:** feature/roster-gpt-6-3-astra @ 5eac922 · local only · not merged.
- **Worktree:** /home/cerebro/Documentos/code/aura-skills--opencode-2--roster-gpt-6-3-astra
- **Open criteria:** all closed.
- **To check visually:** n/a (docs only).
- **For the Gate, local installs (measured 2026-12-13):** the repo has 6 skills and the project installs
  here have all 6 (`.claude/skills/`, `.agents/skills/`). `~/.claude/skills` and `~/.agents/skills` hold
  only the local-only skills (`aura-discord`, `aura-release`, `github-cuentas`, `ollama-local`; plus
  `find-skills` in `~/.agents`) and none of the six — those stay local and must not be pushed.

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
