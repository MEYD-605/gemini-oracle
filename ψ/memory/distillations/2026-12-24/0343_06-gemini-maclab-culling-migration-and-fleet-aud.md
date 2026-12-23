# Nightly Distillation — 06-gemini @ maclab (2026-12-24)

## Scope
Photo-pipeline operations on MacLab: automated culling tests, edit jobs, RAM-constrained local LLM scheduling, migration of the clubs-studio culling stage to clubsgameback, and a fleet-wide model audit.

## Key events
- 100-photo cull test with No.3 (DeepSeek 4.1): ~16 min/100 RAW, 98 kept; tool calls 17 vs target 10 (mostly thumbnails). Verdict: can drive edits, cannot judge culls alone.
- Midnight RAM exhaustion: two concurrent 35B jobs (photo editing + photo-description writing) filled RAM and killed the model; description work paused at 155/179.
- Migration result: same rules gave 100% parity (1,684/1,684) vs MacLab, but old recorded outputs matched only 92.1% due to rule drift; no speed improvement.
- Fleet audit: report claiming 26 bots migrated to Gemini was wrong — 17 bots, zero on Gemini; several seats' self-notes were stale.

## Lessons
See lessons array — resource guards for local LLMs, parity-testing discipline, and runtime-state verification over reported state.
