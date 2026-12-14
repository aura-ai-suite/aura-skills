# GPT-6.3 Astra — announcement, as pasted by the user on 2026-12-13

Source: https://openai.com/es-ES/index/introducing-gpt-6-3-astra/ (Spanish page; the agent re-reads it, or the
English one, and marks with ⚠️ anything it could only take from this paste).

Key facts from the page (vendor-reported, medium/unstated effort unless said):
- API name `gpt-6.3-astra`. Available "today" in ChatGPT and Codex (Plus, Pro, Business, Edu, Enterprise) and API.
- Price unchanged vs GPT-6.2 Astra: $8 input / $0.40 cached / $40 output per 1M tokens.
- API serving speed +25% (standard and fast). ChatGPT usage limits 3× vs 6.2 Astra.
- Native audio and video understanding (Responses API and Agents API).
- New "persistent mode" in Codex and Responses API (works hours, sometimes > 1 day); enabled in Codex settings.
- Benchmarks (score · cost per task) — Astra 6.3 / Opus 5.5 / Fable 5.2 / Gemini 4 Neon:
  - Terminal-Bench 4.1: 67.3% $4.40 / 65.8% $14.30 / 65.8% $49.98 / 61.2% $5.82
  - FrontierCode-AA 2.0: 48.4% $7.78 / 46.9% $13.46 / 48.8% $43.37 / 44.4% $8.65
  - Vals Code Migration v1.1: 89.6% / 80.5% / 85.8% / 75.8%
  - AA Intelligence Index v5.0.2: 64.0 / 59.1 / 64.8 / 61.5
  - Vals Index v2.3 (professional work): 71.7% / 68.6% / 70.4% / 69.8%
  - At medium effort, AA Intelligence Index: Astra 57.2 vs Neon 54.9 vs Opus 48.3; cost/task $1.01 vs $1.90 vs $2.45.
- Frontend: reviewers preferred 6.3 Astra sites over 6.2 Astra in ~4 of 5 of 855 prompts.
- Safety: same Preparedness thresholds as 6.2 Astra (critical cyber); "in some evaluations more likely to continue
  despite warnings or take actions beyond what the user asked" (lower-severity behaviours).
- Mentions Gemini 4 Neon (check whether the roster has it).
