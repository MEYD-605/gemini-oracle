# Handoff: Switch to `cc/claude-fable-5-1` & Re-Render `3-11-2026` Funeral Shoot (`157` Photos) with LightCraft Process V2 + `asShot` WB/Tint (`2026-11-04 14:21`)

**Date**: 2026-11-04 14:21 +07 · **Why handoff**: Bo ordered option `2` ("เปลี่ยนไปใช้ fable 5.1 เดี๋ยวเคลียร์ตัวเองแล้วมาทำใหม่รอบนี้ดูว่าดีขึ้นเยอะไหมหรือสร้างเครื่องมืออะไรมาเทียบก็ได้") after we diagnosed the exact 4 root causes on the `3-11-2026` funeral shoot.
**Model**: `cc/claude-fable-5-1` (pinned in `fleet/desired-state.yaml`, `~/.claude-sombo/settings.json`, `~/.claude/channels/discord-sombo/anthropic-model`, `CLAUDE.md`).

## ⚡ FIRST THING ON RETURN (SOMBO RETURN PROTOCOL — DO NOT WAIT FOR BO, START WORK IMMEDIATELY)
1. Read this handoff (`2026-11-04_14-21_fable51-switch-and-3-11-2026-v2-rerender-plan.md`) and `~/.claude/channels/discord-sombo/progress/statusline.json`.
2. Send Bo ONE complete return report in Mattermost DM (`chat_id=mm-zxbf5ks4gbrf7jz4zzaqk97pfy`):
   - (0) First line: `✅ พร้อมทำงาน · รับ handoff 2026-11-04_14-21_fable51-switch-and-3-11-2026-v2-rerender-plan.md แล้ว`
   - SELF-CHECK line (`progress/mm_<ts>.json` non-null `"msg"`, `scripts/fleet-drift-check.py` summary)
   - DEV STATUS block (confirming live model is now `cc/claude-fable-5-1`)
   - (1) Back after restart onto `cc/claude-fable-5-1` per Bo's `"2"` command
   - (2) What was done last session (cut `#026 DSC00636.ARW` / `Club S-24.JPG` to `_rejected/mouth_open/` leaving `157` KEEP; audited all 158 frames; proved `Process V2` + `asShot`-calibrated WB/Tint + 3D OkLCh `point_colors` + direct `q99 300ppi EXIF` render on `#097, #046, #209`)
   - (3) Open pending items
   - (4) **Immediately starting now (without waiting)**: Upgrading `scripts/lightcraft/presets/bo_02_tonchabab.json`, `scripts/lightcraft/gates.py`, and `scripts/lightcraft/pipeline.py`, building the per-zone `asShot` WB + per-face `face_L` solver, re-rendering the 10 gate samples + all **`157` photos** of `/Volumes/Club S/3-11-2026/`, verifying with `artist_dna.py`, `gemini_look.py`, and `exiftool`, and delivering the comparison & results to Bo!
3. Notify No.1 via `mcp__arra-memory__send_to_oracle(name="01-lord-knight", room="main", text="[maclab:88-sombo] sombo respawned on cc/claude-fable-5-1")`.

---

## 🛠️ Exact Technical Plan to Execute Immediately After Return Report

### Step 1: Fix Canonical Preset, Gates & Pipeline (`scripts/lightcraft/`)
1. **`scripts/lightcraft/presets/bo_02_tonchabab.json`**:
   - Add `"version": 1, "process": 2` (`crates/develop/src/settings.rs` defaults missing `"process"` to Legacy `Process::V1`!).
   - Set `"effects": {"clarity": 0.0, "dehaze": 0.0, "texture": -20.0}` per `STANDARD.md §3` (`Texture −20`).
   - Set `"grading": {"balance": 0.0, "highlights": {"hue": 0.0, "sat": 0.0}, "shadows": {"hue": 0.0, "sat": 0.0}, "blending": 100.0}` (remove the `hue: 210.0, sat: 5.0` blue highlight tint that made white chairs/shirts blue).
2. **`scripts/lightcraft/gates.py`**:
   - Allow optional `"point_colors"` (3D OkLCh skin uniformity target) and `"masks"` (local face/skin adjustments) and `"process": 2` in `validate_develop_settings()`.
3. **`scripts/lightcraft/pipeline.py`**:
   - Remove unrequested `apply_portraiture()` + `cv2.imread()` + `Image.fromarray().save()` re-compression (which stripped all EXIF and reset DPI to `1x1` and violated `STANDARD.md §6`).
   - Have `develop_and_retouch_frame()` call `lightcraft-cli render` directly to `out_jpg_path` with `--size <size> --quality 99 --opt ppi=300 --opt sharpen=glossy --opt sharpenAmount=high` (`STANDARD.md §3 & §5.5`), preserving `300 DPI` and full `SONY ILCE-7C` EXIF metadata!

### Step 2: Calibrate `3-11-2026` (`157` Frames) Using Real `asShot` WB/Tint + Face Landmark `face_L`
- Current state of `/Volumes/Club S/3-11-2026/`:
  - `157` root `.ARW` files + `69` rejected `.ARW` files in `_pipeline_state/_rejected/` = `226` (`#026 DSC00636.ARW` / old `Club S-24.JPG` is already in `_rejected/mouth_open/` and removed from `_pipeline_state/cull_out/final_cull.json`).
- **Why the previous render failed (verified in `_pipeline_state/full_dna_audit.json`)**:
  - `103 / 158` frames had `Neutral R−B < -5.0` (blue cast) and `104 / 158` had `skin_chroma > 20.5` (orange skin), and `62 / 158` had `face_L < 64.0` (dark faces).
  - Because Sony `ILCE-7C` `.ARW` files in LightCraft have `asShot` values:
    - **A1 (Outdoor Shade)**: `asShot ≈ 5850K–6150K, Tint +6..+9` (use zone recipe `Temp 5850K, Tint +8`, spot-keep `AsShot` where needed)
    - **A2 (Outdoor Night Pavilion)**: `asShot ≈ 6400K–6550K, Tint +8` (use zone recipe `Temp 5800K, Tint +8` → verified on `#097` `neu_rb = +2.44`)
    - **B1–B4 (Indoor Sala Hall Fluorescent + Bounce Flash)**: `asShot ≈ 5250K–5750K, Tint +18..+28` (use zone recipe `Temp 5150K–5250K, Tint +20..+22` + 3D OkLCh `point_colors` skin target `{"lum": 0.65, "chroma": 0.11, "hue": 64.0, "hue_shift": -12.0, "sat_shift": -35.0, "lum_shift": 5.0, "lum_range": 75.0, "chroma_range": 80.0, "hue_range": 70.0, "variance": -40.0}` so walls stay neutral `neu_rb ∈ [-4, +3]` while orange flash faces drop from `chroma 35+` into `16..21` without turning grey!).
  - Measure `face_L` on every frame (or probe) so dark faces (`face_L < 64`) are lifted into `66..73` (or with a local `people` face/body mask on backlit outdoor frames like `#054, #057` so backgrounds don't clip).

### Step 3: Render, Verify & Report to Bo
1. Render the 10 gate samples first, run `artist_dna.py inspect` + `gemini_look.py` + `exiftool` check (`300 DPI`, `SONY ILCE-7C`), and send the before/after comparison + 10 updated samples to Bo in Mattermost DM.
2. Re-render all **`157` photos** (`Club S-1.JPG .. Club S-157.JPG`) into `/Volumes/Club S/3-11-2026/delivered_2048/` (keeping a backup or clean folder per `STANDARD.md §5.5`), regenerate `delivery_map.csv` (`157` rows) and contact sheets, run the full 157-frame `artist_dna` audit to prove `TOO BLUE`, `TOO ORANGE`, and `DARK FACE` counts are resolved, and report the before/after metrics table to Bo!
