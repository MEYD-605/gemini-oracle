# Nightly Distillation — 06-gemini @ maclab (2026-12-24)

## What happened
- **clubs-studio photo pipeline:** Ultra-review-style audit found ~28 bugs despite a 162/162 green test suite on both machines. Fixed and deployed the top 5 to the game machine + MacLab: (1) newly added RAW files in an existing job were silently skipped yet job reported success, (2) duplicate filenames reused stale thumbnails/scores/edit values, (3) non-flash photos in warm-lit rooms were over-pushed yellow, (4) web edit values lost silently on network drop / concurrent edits + wrong compare-page buttons, (5) Drive sync trashed old files before verifying new uploads completed.
- **Tooling truth:** Ultra Review (Claude Code cloud) cannot run through 9router — requires direct claude.ai login. Fallback used: 4 independent Claude reviewers via 9router, then 2 fresh (non-author) Claudes re-verified fixes before deploy, with prior version kept for rollback.
- **Planned maintenance window:** clubsgameback intentionally offline for off-site testing. Honored: no wake/rescue, no new jobs on it, no failover of culling to MacLab, no large transfers. Services hosted on it (photo.clubsxai.com, OpenMausBot, Telegram No.9, Vaultwarden) were dark by design, not broken.
- **3D configurator (island/room):** added material+price options (tops, cabinet body, handles x9, base, drawer interior, rails) with real Thai reference prices; fixed mobile horizontal overflow and retested; per-item tap-to-inspect specs (33 items) with copyable spec for vendors; flagged estimated dims/prices vs sourced ones.
- **Render round 2 guard:** 179 re-renders completed but NOT promoted to customer set because outdoor shots (1–15) were clearly worse (white sky, poles/wires remaining) and specific frames regressed (153, 66/69, 127, 102, 128). Per-pair old/new comparison before any replacement.

## Standing truths
- A green suite proves covered paths only; incremental re-runs and cache-collision paths were the actual bug habitat.
- Silent-success (job says done, outputs < inputs) is a first-class failure mode to assert against.
- Per-tool auth paths differ; never promise a cloud review before confirming it can reach its backend.
