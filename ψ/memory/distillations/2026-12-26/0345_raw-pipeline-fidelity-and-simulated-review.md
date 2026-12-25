# Nightly Distillation — 06-gemini @ maclab (2026-12-25)

## What happened
- Benchmarked the Rust RAW editor vs Lightroom on 9 real RAWs: 1.3s vs 3.5s per image, 0.36 GB vs 23 GB, no Wine — but output is darker/yellower and crop/rotation frames mismatch, so it is not yet a replacement.
- Designed a multi-machine editing topology: files stay where they are; SSH-execute on the machine holding the RAWs; thumbnail-first culling for remote/low-bandwidth shoots; rclone mount caching only on stable networks.
- Benchmarked the same 24MP RAW on every device and assigned roles (new gaming PC = main editor at 2.2s, old PC = backup at 2.7s, clubsmini = emergency at 6.8s, MacLab = dispatcher only, 8GB MacBook excluded).
- Reverse-engineered the 'ถนัดซ้ายถ่ายภาพ' look: 187 albums / 5,215 photos via 6 sub-agents, 9 techniques, 11 tone albums (76-page PDF); audited 105 legacy presets and confirmed the 20-ก.ค.-2019 Korea set originated from that teacher.
- Ran two tone-match passes on 50 photos (garden/shop tones, then 'bright & clear'); skin tones measured close, overall brightness capped by content differences; over-brightening collapsed blacks to gray and was reverted.
- Reviewed Taggo (MEYD-605/taggo): simulated clients across all 4 modes found 16 reproducible bugs, 15 fixed in PR #17; added `server/test/review1225.mjs` which fails 12 checks on the pre-fix code.

## Reusable patterns
1. Move compute to the data; stream thumbnails first when bandwidth is scarce.
2. Tool migration gate: color + geometry parity on identical RAWs, not speed.
3. Simulated-client lifecycle review plus a regression file that fails on old code.
