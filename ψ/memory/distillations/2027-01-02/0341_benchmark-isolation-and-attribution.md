# Nightly Distillation — maclab / 06-gemini

## What changed
- Tuned a batch workload from default 512 to 8192 after isolated, steady-state benchmarking: about 17% faster with no TDP increase.
- Confirmed a local LLM service was already well tuned; perceived slowness came mainly from cold-start and first-turn overhead, not power limits.
- Traced an unexpected 22W limit to a GUI TDP slider using the OS power manager over D-Bus, not to a script or stale bug.
- Completed an exhaustive search with a defensible negative result using positive controls and scope limits.

## Reusable operating patterns
1. Never accept a performance result from a busy machine or a very short run.
2. Change power/TDP only after tracing the setting’s source and proving the bottleneck.
3. For exhaustive or negative searches, prove the detector works and state the exact tested scope.

## Open guardrail
Benchmark only when the accelerator is idle, run long enough to reach steady state, repeat multiple times, and discard warm-up results before changing a default.
