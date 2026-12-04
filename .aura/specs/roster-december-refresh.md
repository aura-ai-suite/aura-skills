## roster-december-refresh — the vendor tables, re-read for December

**Goal:** `aura-model-roster` says what a user can pick today and what each new model costs and
claims, from vendor pages read on 2026-12-03. Public part only.

**Method:**
1. What each tool offers today, measured on this machine: `opencode models`, `~/.codex/config.toml`
   + `~/.codex/models_cache.json`, `agy models`, Claude Code's `/model`.
2. Vendor pages only for every new number (model page, pricing page, announcement), with the date
   read. Search summaries are marked ⚠️ until the page is fetched.

**Acceptance criteria:**
- [ ] "Last reviewed" is 2026-12-03 in `SKILL.md`; `references/models.md` says what was re-read.
- [ ] New models since 2026-10-28 that a user of the four tools can pick have a row with a vendor
  source key: GPT-6.2 Sol, GPT-6.2 Astra, Claude Fable 5.2, Gemini 4 Hydrogen.
- [ ] Past-dated notes are rewritten as facts (Argon's 2026-12-01 price, Antigravity's 2026-11-02
  removals); the Codex default and the OpenCode catalog count are re-measured.
- [ ] Every source key used in the table is in the sources list.
- [ ] Nothing from any project's own history is added: no repo, customer or person names, no
  new measured counts. §3 is untouched.
- [ ] `SKILL.md` ≤ 170 lines.

**Area:** `skills/aura-model-roster/SKILL.md`, `skills/aura-model-roster/references/models.md`,
`CHANGELOG.md` (Unreleased) · **Depends on:** nothing · **Needs a browser:** no
**Verification:** the Gate re-opens the new sources and checks the numbers.
**Out of scope:** §3 (measured record), other skills, benchmarks of our own.
