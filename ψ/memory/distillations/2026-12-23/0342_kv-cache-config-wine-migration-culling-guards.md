# Nightly Distillation — seat 06-gemini @ maclab (2026-12-22 → 12-23)

## Scope of the day
- **clubs-studio photo pipeline passed full validation**: 100-RAW run → 98 outputs in both sizes, 24 min total (Lightroom ~8, skin retouch ~7, transfer ~2); resumable and idempotent; matched MacLab reference (max pixel diff 11/255); kept on branch `port-game-1222` until verified, then accepted.
- **Fixed LLM serving KV-cache misses on `clubsgameback`**: root cause was `--session-max-tokens 32768` < real 42–67k agent prompts, so sessions were never parked and every turn re-prefilled 45–67k tokens (57–86s). Config-only fix (`--session-slots 2 --session-max-tokens 98304`) → re-read only 19–27 tokens (0.6–0.9s) after restart.
- **Migrated game-machine stack to new `clubsgameback`**: Lightroom+wineprefix 23.8GB, clubs-studio+models 4.3GB; diagnosed startup crash `c0000409` down to wineprefix path/identity coupling (missing `/home/bazzite` symlink, Thai-named user folders, catalog outside prefix). Ended with `ready` in 23s, 498 presets, no re-login.
- Operational: warned user when photo drive `/Volumes/1` unmounted (don't format if prompted); estimated further ~7–8 min savings via parallelizing skin retouch, overlapping RAW transfer, and not restarting Lightroom between light-fix passes.

## Distilled patterns
1. Cache/session configs must be sized to real workload maxima, and edits are inert until service restart — verify cache-hit evidence in the live service.
2. Wine prefixes are not portable: usernames, home symlinks, and localized folder names must be replicated on the target machine.
3. Culling deliberately favors false-keeps over false-cuts; pipelines must be idempotent, resumable, and verified from artifacts (not re-runs).
