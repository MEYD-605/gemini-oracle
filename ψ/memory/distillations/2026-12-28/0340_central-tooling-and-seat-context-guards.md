# Nightly Distillation — Central Tooling, Scoped Color Adjustments, and Seat-Context Verification

## 1. Stop ad-hoc scripts; fix the central program
Repeated photo-editing regressions were caused by stacking one-off scripts (v2 → v3 → v4) instead of using the existing central editing program. Every fix path should go through the central codebase once, with versioned presets, so results stay reproducible and comparable. Ad-hoc overrides silently diverge from the canonical pipeline.

## 2. Scope color adjustments to the category being corrected
Switching a global color base profile (e.g., Adobe Color) plus boosting calibration/split toning affected the whole set: backlit frames looked fine, but non-backlit shots shifted orange and lost the original look. Guard: apply profile and toning changes only to the failing category (e.g., non-backlit frames), measure skin-tone deltas against the previous approved version, and never change baseline settings that already work for other categories.

## 3. Verify seat context and names from the loaded docs, not memory
A chat inherits the working folder and docs (CLAUDE.md/GEMINI.md/SOUL) of the seat that opened it — not necessarily your own seat. Before answering questions about rules or ownership, check pwd and which seat's .md was loaded, answer from those loaded files first, then verify against git-tracked sources of truth (workflow docs, fleet maps, live URLs). Naming drift between docs and reality (machine names, app URLs, old vs new device labels) should be corrected in the seat config only after confirming the canonical values, with a backup and read-back after edit.

## Operational guards
- Treat alerts explicitly marked as tests as no-op; acknowledge silently, do not investigate or respond.
- Before merging to a repo, compare against the true remote default branch, back up pending tracked-file edits, and never reset/force/clean or push main directly.
- Apply config edits through the app's own tools, back up first, change only the stale lines, and read back to confirm.
