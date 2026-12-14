# Handoff: funeral 3-11 samples r2 · waiting Bo on q + skin (2026-11-05 06:41)

**Why**: Bo typed /forward in MM DM. Context ~25%. Bo angry earlier (big files, noise, too many versions) → explained by measurement, cleaned up.

## FIRST ON RETURN
1. MM DM (`mm-zxbf5ks4gbrf7jz4zzaqk97pfy`): "✅ พร้อมทำงาน · รับ handoff <this file>" + SELF-CHECK + drift + DEV block (keep short).
2. Check whether Bo answered the 2 questions below (read his DM since 06:40). Don't render the full set until he has.

## Waiting on Bo (both asked in MM)
- **q**: q95 (1.6–2.2 MB, near his LR 1.84) or q90 (~1.0 MB). `EXPORT` in `scripts/lightcraft/club_s_job.py:24` is q90 now.
- **skin**: preset as-is (skin chroma ~29, warm) or skin point_colors back on for the whole set (~19). scenes.json has `skin_pc: false` on all 88.

## State (`/Volumes/Club S/3-11-2026/`)
- `_job/scenes.json` = current values: 2 WB (5100/20 indoor, 6700/4 outdoor), coffin hall 74–88 one value (hero s78 +1.05, others camera-EV offset), skin_pc off, `bo_removed: [95]` (= DSC00727, verified). Backup before sync: `scenes.before_hall_sync.json`. Reasons: `SCENE_NOTES.md`.
- `_job/samples/` (88, q90, r2) · `_job/crops_100pct/` · `_job/to_bo_r2/` (sent) · `_job/noise_check/` (S-164 old vs new) · `_job/q_test/` (3 ISO × q99/95/93/90).
- `_old/` = delivered_2048, _v2, _v3, samples_r1, crops_r1 (moved, 2.0 GB). Live folder = `03.11.26_Funeral` (OLD 4.46 MB set, 206 files) until v4 replaces it.

## After Bo answers
1. Set q in `EXPORT` (and skin_pc if asked) → `uv run scripts/lightcraft/club_s_job.py render "/Volumes/Club S/3-11-2026" 03.11.26_Funeral_v4` (206 frames, 2 at a time, ~2 min).
2. Must PASS `delivery_gate.py` (runs automatically) + look at ≥2 top-ISO frames at 100%.
3. Move `03.11.26_Funeral` → `_old/`; rename v4 → `03.11.26_Funeral` (STANDARD §5.5: one live folder). Send Bo a few + crops. Nothing to customer before Bo OKs.

## Measured facts (for questions)
- Old set: 4.46 MB avg, noise 8.16 · LR ref: 1.98 MB, 6.25 · new samples: 1.02 MB, 4.98.
- LC no-sharpen q99 = 3.5–4.3 MB; first set delivered_2048 was q97 2.72 MB; LR q99 1.84. All 4:4:4. Why LC > LR at same q: unknown.
- Face metrics r2: face_L median 64.6 (35/73 below 64, darkest s5 39); 47/88 neutral R−B out of −5…+3. Not acted on — Bo didn't ask; mention only if he says "dark".

## Done this session (commits)
- 4868062f focus · cf6e6328 STANDARD §5.5 one live delivery folder + mistake row.
- Retro: ψ/memory/retrospectives/2026-11-05_06-41_funeral-samples-r2-q-size-truth.md · Arra learning f8c4e5ba.

## Still open from before
Tamahiyo poster v2 (customer) · Drive sync 1/2/3 · archive 37 old photo scripts? · backup rotation bug (No.1) · main ahead ~18 unpushed · dirty: No.5's mm bridge/slash_router/shutdown.sh edits + plist no2 + tflite (not mine, leave).
