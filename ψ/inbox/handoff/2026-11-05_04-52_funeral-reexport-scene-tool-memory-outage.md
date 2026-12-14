# Handoff: funeral re-export via club_s_job.py · memory outage root-caused (2026-11-05 04:52)

**Why**: context 38% (rule 40%). Bo very tired/angry tonight ("เหนื่อยมากเลยนะเว้ยเพื่อน"); told him to rest, I'd finish and have samples ready.

## FIRST ON RETURN
1. Return report in MM DM (`mm-zxbf5ks4gbrf7jz4zzaqk97pfy`), short — Bo is exhausted.
2. Continue funeral re-export (below). Don't send anything to the customer.

## Funeral 3-11-2026 re-export (in progress)
- Bo found: 4.5 MB/file, noise, back-to-back frames edited differently. Causes: export sharpen glossy/high on top of Sharpness 40 (LR has none), q99, per-frame EV guesses (27/35 scenes), thumbnail-only looking.
- Bo deleted Club S-95 himself (dup) → current delivery = 206. Bo hasn't picked q: I chose **q90** (~1.3 MB; he said "ปกติแค่ 1MB").
- Tool: `scripts/lightcraft/club_s_job.py` (uv run). Done: `scenes` (from delivery_map_v3.csv — 51 delivered RAWs live in `_pipeline_state/_rejected/{near_duplicate,awkward_transition}`), `seed` from recipes_v3 median, `sheets` (all frames, 4-wide). State: `/Volumes/Club S/3-11-2026/_job/` (scenes.json 88 scenes after splitting 47 indoor/outdoor, SCENE_NOTES.md, scene_sheets/, _previews/).
- NEXT: look at remaining multi-frame sheets → notes · `bo_removed: [95]` in scenes.json (map index; check numbering matches v3 order) · `samples` (1/scene + 100% crops) · send Bo a small set + crops · after OK `render JOB 03.11.26_Funeral_v4` → must PASS `delivery_gate.py` (needs --map, SCENE_NOTES before render, 3 fresh crops).
- Untested: `samples`/`render` paths of club_s_job.py; `skin_pc` majority from old recipe (112/207 had pc).
- Old Gemini call: wrong ("harsh edges") — numbers + 100% crops are the eye (STANDARD §5a).

## Done tonight (commits)
e6416ec2 no output sharpen · 7a049ce8/515c0c2c/6fb5dec7 delivery_gate (size, noise, EXIF, scene consistency, notes+crops) · 3549c4e4 STANDARD §1 same-scene rule · 5d73c69a §5a how to read a photo · 46b00c1e editor research (stay on LightCraft — Bo ruling) · 4a1c6fa9 drift-check "lesson recall alive" + club_s_job + system map.
- Tamahiyo poster v2 sent (`Class_Posters_4/Tamahiyo_Class_Halloween_2026_v2.jpg`, script `_pipeline_state/render_tamahiyo_rev2.py`), waiting customer.
- **Memory outage**: lesson-recall injected 0 lessons/day 10-29..11-04 — HAOS cf-embed-proxy didn't come back after 10-28 shutdown (No.5: plug pulled 15:14 during AC repair + 20:20→20:48 shutdown). Fixed ~04:38 (by someone). No.1 asked to add embedder to post-boot/shutdown script. No.5 wired lesson-recall into its own settings.
- Arra remember ×2 (6d35aff3 photo export, c581d970 memory outage).

## Open
- Google Drive: 207 funeral copied to My Drive (now 206 locally after Bo's delete? — Drive copy still has 207), sync paused; resume would also upload 11.9 GB dupes from Clubs Back Up (md5-verified). Bo never picked 1/2/3. Screen locked → I can't click Drive. Low priority vs photo fix.
- Backup rotation bug `~/.maw/maclab-backup-gdrive.sh` → No.1.
- Bo offered idea: photo editing as a lab/lane not a skill → proposed archive of 37 old scripts (move, not delete) — waiting his OK.
