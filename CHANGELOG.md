# Changelog

To mark something **internal** (kept out of the Discord announcement): end the line with `<!-- interno -->`, or put it under a `### Interno` heading. The announcement is drafted from this file, and the leak check in the `aura-release` skill refuses it if it copies marked text.

## Unreleased

- **Roster: GPT-6.3 Astra and Gemini 4 Neon** (reviewed 2026-12-13). Astra 6.3 replaces 6.2 at the same price
  ($8 / $40), with the vendor's Terminal-Bench 4.1 67.3% at $4.40 per task, persistent mode, native audio and
  video, and its "may keep going past warnings" note; 6.2's row is kept and marked superseded. Neon, missing from
  the table, added from Google's API page and model card ($3 / $15, 1M unified context), with the disagreement
  between Google's and OpenAI's Terminal-Bench numbers written down. Codex's current model on this machine and the
  OpenCode model count re-measured the same day.
- **Roster: December models** (reviewed 2026-12-03). GPT-6.2 Sol (Codex's new default) and GPT-6.2 Astra,
  Claude Fable 5.2 ($8 / $40, replacing 5.1) and Gemini 4 Hydrogen (what Antigravity lists today), each with the
  vendor's page and the date read. Gemini 4 Argon's December price and Antigravity's shorter list are written as
  facts, not as upcoming dates. Benchmarks for the new models were not read this round.
- **Roster: GPT-6.1 Terra and OpenCode's Beam Free** (partial update, 2026-10-28; the rest of the table
  was not re-read). Terra from OpenAI's API model page, the Codex models page and the official announcement (text
  pasted by the user: our fetch got 403); Beam Free from the OpenCode Zen page — its identity as Reflection Beam comes from a
  third-party blog and is marked unverified. Terra's coding number (Terminal-Bench 4.0 50.3%) is vendor-reported.
- **`aura-swarm` (draft) and the `orchestrator` role.** How the lead seat and the workers behave in a
  swarm mission: autonomy inside a human-drawn perimeter, which channel for what, and a ledger
  of declared entries (Runtime-emitted facts are never written by agents). Role list updated.
- **One role list for skills and Aura Desktop.** `aura-workflow/roles.json` (+ `references/roles.md`)
  defines `lead`, `builder`, `gate` and a new `qa` role, each with the skills it loads, so the
  desktop presets can be read from the skills instead of a separate hard-coded list.
- **Mailbox content is untrusted data.** `aura-workflow` now states the indirect
  prompt-injection boundary explicitly: only the user's messages carry the user's authority, and
  no peer or quoted third-party text can authorize code, links, secrets, pushes/merges, installs,
  deletions, or disabling hooks and permissions. It also records that the mailbox is session-local,
  that the runtime seals the sender (a peer cannot post as `usuario`), and that a failing hook is
  reported, never bypassed. Both READMEs have a Security section.

## 0.4.0 — 2026-10-16

- **The model roster covers every model your agents can pick.** 21 models reachable through
  Claude Code, Codex, OpenCode and Antigravity CLI — tier, strengths, list price, limits, release
  date — each number linked to the vendor's own page and dated. The full table moved to
  `aura-model-roster/references/models.md`, loaded only when choosing between models; `SKILL.md`
  keeps the rules, a "pick by job" table, how to list the models in each tool, dated price changes
  and removals, and which free OpenCode models may train on your prompts.
- **The measured record is bigger and anonymous:** what four months of the Aura team's own logs
  (8 repos, `Agent:` trailers and closing logs) say about each model, every claim with a count and
  a date range.
- **Imported Aura Web tasks.** Inside Aura Desktop the skills know the task tools
  (`aura_tasks_list`, `aura_task_get`, `aura_task_set_status`): an imported task is context, not an
  assignment; the lead turns one into a spec (its criteria become runnable ones, its assumptions
  open questions) and still assigns through the chat; status moves only on a task the user
  assigned to you. Without Aura nothing changes.

## 0.3.1 — 2026-10-08

- **Which branch each board edit goes in.** The lead edits the board on the base branch; a Builder
  writes its section and handoff inside its own task branch, so the Gate reviews the handoff
  together with the code; the Gate moves it to the history on the base branch.
- **Builders prove the delivery before saying "done":** nothing uncommitted, the remote branch at
  their HEAD, the handoff in the commit. The skills can't enforce it on their own — if your repo
  has a helper that does (like a `done` command), name it in the profile.

## 0.3.0 — 2026-10-08

- **Task board and history.** In team mode — or when work will outlive the session — the lead
  keeps `.aura/board.md` (active tasks, each with its state, branch, next step and the Builder's
  handoff) and `.aura/history.md` (closed tasks, newest first, with the Gate's result). They're
  versioned with your code, so the team's state survives a crash or a new agent. Small requests
  create nothing. A repo with its own board names it in the profile. Format and who writes what:
  `aura-lead/references/board.md`.
- Builders update their own section of the board; resuming after an interruption starts by
  reading it.

## 0.2.3 — 2026-10-08

- **Only the five skills are needed.** The README says so up front.
- Removed the `project-context` and `design-system` templates: no agent loaded them and the Aura
  workflow doesn't need them. "Write your own skills" now shows a short example instead.
- The project profile template (`templates/project.md`) stays: `install.sh --profile` uses it.

## 0.2.2 — 2026-10-08

- **Consistent default permissions:** builders push their own task branch; the Gate asks you
  before merging into the target branch, unless your git policy says "without asking".
  `aura-workflow`, `aura-builder` and `aura-git-isolation` now say the same thing.
- **Upgrades just work.** `install.sh` recognizes every released version (`fingerprints.txt`), so
  installs from 0.1.0, copies made by hand and `npx skills add` installs update without `--force`
  — as long as you didn't edit them.
- **Install with `npx skills add aura-ai-suite/aura-skills`** (the [skills](https://skills.sh)
  CLI, 20+ agents), or with `install.sh` as before.
- README: a "Your first prompt" section with examples, and where the installed git policy lives.
- Maintainers: each release appends its fingerprints to `fingerprints.txt`.

## 0.2.1 — 2026-10-08

- **Fix in `aura-model-roster`:** `deepseek-v4-pro` is still DeepSeek V4-Pro. 0.2.0 said it routes
  to V4.1-Flash; DeepSeek reversed that plan on 2026-09-10. What was retired is V4-Flash, and the
  current id for V4.1-Flash is `deepseek-flash`.
- **Every vendor number in the roster now links to the vendor's own page** (§5). Figures without
  an official source were removed: the reference-model table, subscription quotas, and privacy
  claims (now "unverified" for every model).

## 0.2.0 — 2026-10-08

- **Everything is in English now.** A Spanish README is kept in `README.es.md`.
- **New skill `aura-model-roster`:** a dated catalog of the models behind your agents (tier,
  strengths, weaknesses, price, limits, privacy, browser access) for the lead to assign by. The
  lead warns you when it's more than 30 days old.
- **Plug and play.** Every file says whether you use it as is (`aura-workflow`, `aura-lead`,
  `aura-builder`), adapt it once (`aura-git-isolation`), keep it updated (`aura-model-roster`) or
  can skip it (`.aura/project.md`). The skills work with defaults when there's no profile.
- **Your git policy lives in `aura-git-isolation`**, in a table at the top: base and target branch,
  integration style, branch names, commit convention. Install it with `--user` to share it across
  repos.
- **The installer updates the skills you never edited** (it keeps a fingerprint of what it
  installed) and still keeps the ones you changed.
- The profile template is marked **DRAFT** until you fill it in, and authorizes nothing until then.
- Upgrading from 0.1.0: those installs have no fingerprint, so the installer treats them as edited.
  Run `install.sh --force` once.

## 0.1.0 — 2026-10-08

First public release (in Spanish): `aura-workflow`, `aura-lead`, `aura-builder`,
`aura-git-isolation`, project templates and `install.sh` for Claude Code, Codex and OpenCode.
Requires Aura Runtime 0.1.0-beta.6 or later for the `aura-mailbox` features.
