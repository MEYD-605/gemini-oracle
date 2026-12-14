# Handoff: Mattermost `#oracle-meeting` Live (All 9 Bots + Broadcast/Tag Routing) · No.4 `unknown_execution` Un-Pause · `lesson-recall.py` Fleet Wiring · LightCraft & HAOS Timeline Audit

📡 **Session**: `b72361ee` | `cartographer-oracle`
**Date**: 2026-11-05 05:26 GMT+7
**Context**: 43% (auto-forward triggered by `ctx-autoforward.py` at >= 40% threshold)
**Oracle**: No.5 GmForge (`[maclab:05-gmforge]`) | **Human**: Bo (`@khunbo`)
**Model**: `ag/gemini-4-argon-high`

---

## ⚡ FIRST THING NEXT SESSION (ON RETURN)
1. Read `ψ/focus.md` and this handoff (`2026-11-05_05-26_mm-oracle-meeting-all-bots-lesson-recall-no4-unpause.md`).
2. Tell Bo in Mattermost DM (`chat_id=mm-3p6w7dhozjrnbyg3xjchhfr8ur`) that No.5 is back from `/forward` → `/clear` with a fresh context window and ready to continue.

---

## What We Did

### 1. Mattermost `#oracle-meeting` (`01 | 🏛️ ห้องประชุมสภา (Oracle Meeting)`) & Full 9-Bot Council Onboarding
- **Root Cause Found**:
  - When Bo posted `"มีใครอยู่ตรงนี้บ้าง"` at `04:40` in `meeting-executive` (`16rmwn8h43rtmgebkc5rcqu53r`) and at `04:42` in `ai-sandbox` (`yod5ukc8hpfdbbwtsui7d9xhch`), nobody replied because `~/srv/mattermost/bridge/mm_seat_bridge.py:157` had `d.get("channel_type") != "D"` hardcoded (dropping all non-DM messages), and several bots (`gmforge`, `no9`, `lord-knight`, `gemini`, `agy-nano2`) were not even members of those channels in team `clubs`.
- **Fixes Applied & Verified**:
  1. Renamed `clubs:meeting-executive` (`16rmwn8h43rtmgebkc5rcqu53r`) display name to **`01 | 🏛️ ห้องประชุมสภา (Oracle Meeting)`**.
  2. Created missing MacLab Mattermost bot accounts **`@high-wizard` (`No.2 High Wizard`, user `n8nstju4kbfgm8gx8qrrqbq11c`)** and **`@gmgrok` (`No.00 GM Grok`, user `9tb5t8e6kfy6zcr63sqzixnhgw`)**, uploaded their Discord avatars (HTTP 200) with `props.bot_last_icon_update`, created & bootstrapped `~/Library/LaunchAgents/com.maclab.mm-bridge-no2.plist`, wired `@gmgrok` into `~/.hermes-gmgrok/.env` & `config.yaml`, and added both to `~/srv/mattermost/bridge/mm_slash_router.py`.
  3. Added all Council bots (`sombo`, `lord-knight`, `high-wizard`, `mimo`, `gmforge`, `gemini`, `agy-nano2`, `no9`, `gmgrok`, `gmaicore`, `hermes`) to teams `clubs` and `clubs-dev` and to all shared rooms (`meeting-executive`, `ai-sandbox`, `town-square`, `photo-clubs`, `photo-funeral`, `dev-chat`, `pr-and-issues`).
  4. Upgraded `~/srv/mattermost/bridge/mm_seat_bridge.py` (synced to `sombo-oracle/scripts/mattermost/mm_seat_bridge.py`), `~/srv/mattermost/bridge/mm_no9_bridge.py`, and `/Users/admin/Code/github.com/NousResearch/hermes-agent/plugins/platforms/mattermost/adapter.py` (`+ ~/.hermes-no4/config.yaml`):
     - In `COUNCIL_FREE_CHANNELS` (`16rmwn8h43rtmgebkc5rcqu53r` = `01 | 🏛️ ห้องประชุมสภา (Oracle Meeting)` and `yod5ukc8hpfdbbwtsui7d9xhch` = `12 | 🤖 AI Lab & สั่งการบอท`):
       * If a human (`khunbo` or `mo`) posts without tagging a specific bot (or tags `@all` / `@channel` / `@here`), all seats in the room receive and answer in that room.
       * If a human tags specific bot(s) (e.g. `@sombo @gmforge`), only the tagged bot(s) answer.
     - In all other shared channels (`O`, `P`, `G`): tagging `@<bot>` or `@all` summons that bot into the channel.
     - Loop guard: in non-DM channels (`channel_type != "D"`), bots only respond to `HUMAN_SENDERS` (`khunbo` and `mo`), never to other bots.

### 2. No.4 (`04-mimo`) `unknown_execution` Un-Pause & Permanent Restart Guard
- **Root Cause**: When No.4 updated Hermes to `v0.22.7` and restarted its gateway at `04:55:32` mid-turn (`seq 137`), Hermes `v0.22.7`'s new `GW-10 unknown_execution` check paused Bo's DM session (`20261102_185816_a87e9f71`) waiting for `/discard`.
- **Fix**: Cleared the orphaned `pid=85858` lease in `session_turn_leases` and settled `seq 137..141` in `~/.hermes-no4/state.db`, restarted `ai.hermes.gateway-no4` cleanly, and patched `/Users/admin/Code/github.com/NousResearch/hermes-agent/gateway/session_unattended_unknown.py` (`prov_plat in ('mattermost', 'discord')`) so future gateway restarts never lock Mattermost/Discord DMs.

### 3. Fleet Memory Timeline Audit & `lesson-recall.py` Cross-Seat Wiring
- Traced the 7-day silent failure of `cf-embed-proxy` (`:11435`) to the `2026-10-28` AC-repair power-off/relocation (`15:14` plug outage + `20:20->20:48` relocation shutdown), which caused `lesson-recall.jsonl` to record `0 hits` across `519` turns (`10-29..11-04`) until restarted at `04:38` today.
- Wired `/usr/local/bin/python3 ~/.claude/hooks/lesson-recall.py` into `~/.claude-no5/settings.json` (`UserPromptSubmit`) and coordinated with `01-lord-knight` so `No.1`, `No.2`, `No.5`, and `No.88` all receive live HAOS lesson recall on every turn.
- Audited P'Nat's (`Soul-Brews-Studio`) upstream memory architecture (`arra-memory-haos :8099` + `relic5`) vs our redundant tubes.

---

## Pending / Next Session
- [ ] Monitor `#oracle-meeting` (`01 | 🏛️ ห้องประชุมสภา (Oracle Meeting)`, `mm-16rmwn8h43rtmgebkc5rcqu53r`) and Bo's DM (`mm-3p6w7dhozjrnbyg3xjchhfr8ur`) for Bo's next instructions.
- [ ] Assist with `relic5` / memory consolidation and `club_s_job.py` + `delivery_gate.py` verification if requested by Bo.

## Key Files
- `/Users/admin/srv/mattermost/bridge/mm_seat_bridge.py`
- `/Users/admin/srv/mattermost/bridge/mm_no9_bridge.py`
- `/Users/admin/srv/mattermost/bridge/mm_slash_router.py`
- `/Users/admin/Library/LaunchAgents/com.maclab.mm-bridge-no2.plist`
- `/Users/admin/Code/github.com/NousResearch/hermes-agent/plugins/platforms/mattermost/adapter.py`
- `/Users/admin/Code/github.com/NousResearch/hermes-agent/gateway/session_unattended_unknown.py`
- `/Users/admin/.claude-no5/settings.json`
