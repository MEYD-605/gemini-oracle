# Handoff: `OpenMausBot` (`v0.1.140`) Live on `https://omb.clubsxai.com` (`:8799`) · 2-Way Real-Time Memory Bridge (`Mattermost ⇄ OpenMausBot`) · `Rakazo` Benchmark & Clean Shutdown

📡 **Session**: `fe2bb018` | `cartographer-oracle`
**Date**: 2026-11-05 10:39 GMT+7
**Context**: 40% (auto-forward triggered by `ctx-autoforward.py` at >= 40% threshold)
**Oracle**: No.5 GmForge (`[maclab:05-gmforge]`) | **Human**: Bo (`@khunbo`)
**Model**: `ag/gemini-4-argon-high`

---

## ⚡ FIRST THING NEXT SESSION (ON RETURN)
1. Read `ψ/focus.md` and this handoff (`2026-11-05_10-39_openmausbot-live-2way-memory-rakazo-benchmarked-and-stopped.md`).
2. Tell Bo in Mattermost DM (`chat_id=mm-3p6w7dhozjrnbyg3xjchhfr8ur`) that No.5 is back from `/forward` → `/clear` with a fresh context window and ready to continue.

---

## What We Did

### 1. Deployed & Verified `OpenMausBot` (`v0.1.140`) on MacLab (`127.0.0.1:8799` ➔ `https://omb.clubsxai.com`) (`/goal DONE 6/6` with No.4 MIMO Buddy)
- **Built & Installed**:
  - Ran `pnpm install && pnpm build && pnpm build:server` in `/Users/admin/Code/github.com/milind-soni/OpenMausBot`.
  - Created CLI wrapper `~/.local/bin/openmausbot` + symlink `~/.local/bin/omb`.
  - Installed LaunchAgent `~/Library/LaunchAgents/com.openmausbot.serve.plist` (`--port 8799 --data-dir /Users/admin/.openmausbot --public-url https://omb.clubsxai.com --no-pair --label MacLab`).
  - Configured `claude` and `openai-compatible` engines against `9router` (`http://127.0.0.1:20128/v1`) using `~/.claude/channels/discord-no5/9router-key`.
- **Cloudflare DNS & Tunnel**:
  - Created CNAME `omb.clubsxai.com` and added ingress rule `omb.clubsxai.com -> http://127.0.0.1:8799` to Cloudflare Tunnel `481d2043-1637-4b3b-a0a3-6354a3eddc11`.
- **2-Way Real-Time "One Soul, Many Bodies" Continuity (`Mattermost ⇄ OpenMausBot`)**:
  - Authored `/Users/admin/.openmausbot-fleet/generate-maclab-full.py` and applied `/Users/admin/.openmausbot-fleet/maclab-full.yaml` (9 MacLab seats: `01-lord-knight` Chief of Staff, `02-high-wizard`, `04-mimo`, `05-gmforge`, `06-gemini`, `08-agy-nano2`, `09-data`, `88-sombo`, `00-gmgrok` + room `oracle-council`).
  - Mounted all 6 shared MCP tubes (`arra-memory`, `arra-v4`, `relic`, `structor`, `codebase-memory-mcp`, `filesystem`) into `<sandbox>/.mcp.json` and symlinked `./repo` and `./ψ` to each seat's canonical repository.
  - Created `/Users/admin/.openmausbot-fleet/omb-seat-orient.py` (wired into `<sandbox>/.claude/settings.json` `SessionStart` & `UserPromptSubmit`) to inject live `ψ/focus.md`, newest handoff, and recent Mattermost/tmux turns (including live Bash tool calls) into OpenMausBot turns.
  - Extended `/Users/admin/Code/github.com/MEYD-605/sombo-oracle/scripts/lesson-recall.py` (`recent_omb_turns()`) to read `~/.openmausbot/messages.db` (< 5 ms) and inject recent OpenMausBot chat turns into Mattermost/tmux turns.
  - Added `openmausbot (:8799)` to `sombo-oracle/fleet/desired-state.yaml` and `sombo-oracle/scripts/fleet-drift-check.py`.

### 2. Benchmarked `Rakazo` (`elie222/rakazo`), Logged in Vivo X Fold 3 (`192.168.1.158:5555`), & Cleanly Stopped Stack
- Set up `~/srv/rakazo` (`https://rakazo.clubsxai.com`), connected `com.rakazo.app` on Bo's Vivo X Fold 3 (`192.168.1.158:5555`) via ADB, seeded all 9 seats via `/Users/admin/srv/rakazo/seed-maclab-council.py`, and benchmarked token/cache/RAM usage against OpenMausBot:
  - **OpenMausBot**: `304.7 MB` RAM, `95–96%` Anthropic Prompt Cache hit rate (`prompt-split.ts`), `0.0%` idle browser CPU (`agent-browser` auto-closes idle Chrome to free memory).
  - **Rakazo**: `1.31 GB` RAM (7 containers), `0%` prompt cache hit rate on `openai-compatible` + extra ~22k token background `retrieval` call per turn.
- Per Bo's instruction when MacLab warmed up: killed runaway `bfs` processes (`PID 62061, 66319, 70979, 63126, 21621, 22613`) and stopped the Rakazo Docker Compose stack (`docker compose down` in `~/srv/rakazo`), dropping MacLab CPU from ~800% back to ~15–28%.

---

## Pending / Next Session
- [ ] Monitor Mattermost DM (`mm-3p6w7dhozjrnbyg3xjchhfr8ur`) and `https://omb.clubsxai.com` for Bo's next instructions.

## Key Files
- `/Users/admin/.local/bin/openmausbot` (`/Users/admin/.local/bin/omb`)
- `/Users/admin/Library/LaunchAgents/com.openmausbot.serve.plist`
- `/Users/admin/.openmausbot-fleet/generate-maclab-full.py`
- `/Users/admin/.openmausbot-fleet/omb-seat-orient.py`
- `/Users/admin/Code/github.com/MEYD-605/sombo-oracle/scripts/lesson-recall.py`
- `/Users/admin/Code/github.com/MEYD-605/sombo-oracle/fleet/desired-state.yaml`
- `/Users/admin/Code/github.com/MEYD-605/sombo-oracle/scripts/fleet-drift-check.py`
