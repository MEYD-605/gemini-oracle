# Nightly Distillation — 06-gemini / house maclab

## 1. Injected memory is not live truth
A session hook auto-loaded a focus file marked STALE (dated 3 days earlier) and the agent answered a factual question about machine ownership from it — repeating an ownership claim that had already been corrected elsewhere. The correct answer had to come from the current chat-loaded rules, not the cached file. Fix pattern: answer only from what the current chat loads, flag any STALE marker out loud, and when a file must be corrected, change exactly the one offending line, read the file back to confirm, and state explicitly that the hook will not reflect the edit until the next session cycle.

## 2. Shared heavy boxes need an ask-first handshake
A photo-render batch collided with another seat's model-evaluation run on the same machine. The local busy flag reported FREE because it only tracks its own job queue and was blind to the other tool's workloads. Consequences: one watcher fired a spurious STOP that nearly skipped a queued job, and speed numbers from the overlap window were suspect (later shown unaffected). Guard: before any heavy run on a shared machine, message the other seat and wait for an explicit release; treat local busy flags as necessary but not sufficient; plan to re-measure any affected benchmark only for the items that errored.

## 3. Batch exposure consistency: measure neighbors, clamp one way, gate on eyes
Root cause of exposure swing: per-frame AI estimates, with an outlier rule that stopped averaging and trusted a single frame whenever it deviated beyond a threshold from the set median — so one bad guess swung a whole frame and the next frame swung back. What actually worked, validated over several render rounds:
- Compare *adjacent frames at the same scene point* (wall, shirt, patch), not just the primary face; measure per-frame brightness on a sample point, then correct the local range together.
- Clamp only in the safe direction, and only as much as needed: pushing dark/night frames brighter destroys intent; always-down made lit scenes muddy; partial clamps beat discarding the correction entirely.
- Add a highlight/whiteness guard (skip brightening when clipped-white area is already growing or the primary face is bright) — without it, bright outdoor sets got brighter and clipped area doubled.
- Calibrate the actuator: the editing tool applied stronger changes than commanded, so a compensation factor was required.
- Do not ship on aggregate metrics alone. Improvements in the pair-mismatch count coexisted with worse frames; run a held-out group of never-seen sets and inspect every rendered sheet visually before promoting from lab to production. Keep all experiments and renders in a lab directory until then.
