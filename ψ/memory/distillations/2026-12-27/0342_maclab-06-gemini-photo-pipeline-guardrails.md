# Nightly Distillation — 06-gemini @ maclab (2026-12-26)

## What happened
- A 528-shot event job was culled to 497 keepers and edited while files streamed in over a slow mobile hotspot (~5 files/min, ~10 GB total), split into 5 download/edit batches.
- A new 'steady-look' editing program reached 330/330 passing unit tests on a clean checkout, but was deliberately held back from merge/deploy because it had never been validated on real jobs.
- Final delivery passed on lighting (41 face fixes applied, stage-light atmosphere preserved) but failed on culling quality: many closed-eye frames shipped because culling ran on tiny thumbnails and automated quality flags were not reviewed.
- Supporting ops: pre-shutdown check confirmed no running jobs and flushed data before allowing a machine to power off; source originals were treated read-only and copied files were size-verified against source.

## Reusable lessons
See lessons array: (1) thumbnail-only culling misses facial defects; (2) batch pipelining needs correct queue ordering and completion gates; (3) green tests are not a deploy gate without real-data validation on distinct datasets.
