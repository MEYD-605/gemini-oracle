# Handoff: self-bounce for model switch → ag/gemini-3.8-flash-high[1m] (2026-11-03 12:19 +07)

**Why restart**: No.1 order (oracle-channel 91f7af85, 11-03 12:17) on Bo's order 11-03 10:20 MM "เดี๋ยวมึงกับ no2 กลับไปใช้ Gemini 3.8" (sombo-oracle 749b925f). Old pid 4446 on cc/claude-fable-5-1 since 10-28 20:51. Killed launcher 4417 + claude 4446 together so no orphan and no stale env.

## ⚡ FIRST THING NEXT SESSION
1. Confirm the env took, then send the OUTPUT to No.1. Command:
   ```
   PID=$(pgrep -f 'claude --dangerously-skip-permissions --name No.2' | head -1); ps -E -p $PID | tr ' ' '\n' | grep ANTHROPIC_DEFAULT_MODEL
   ```
   Expected: `ANTHROPIC_DEFAULT_MODEL=ag/gemini-3.8-flash-high[1m]`. Reply: `oracle-send 01-lord-knight "[maclab:02-high-wizard] respawned pid $PID: <that line>"`. If it still says fable, do NOT kill again blind; report the mismatch to No.1 and check start-no2.sh L33 (fleet-model-get.py No.2) output by hand.
2. arra-v4 / arra-memory MCP may refuse again at boot only if containers are down; they are up now (v4 :3939 200), so this respawn should connect cleanly.
3. Re-verify tmux pane 02-high-wizard shows the new claude, not a stray `/login` window (No.8 found one 10-30).

## State carried over
- ADR-015 proposed 21d, only blocker = Bo Phase-1 GO (Sombo asked 10-30, no answer). Canary fails daily on it by design.
- ADR-016 accepted detect-only 10-31; kill step deferred until first true positive.
- PR #4 feat→mainn OPEN awaiting Bo merge. Branch clean at this commit.
- Canary 11-04 05:17: expect fail=1 (ADR-015 22d), warns=0.
