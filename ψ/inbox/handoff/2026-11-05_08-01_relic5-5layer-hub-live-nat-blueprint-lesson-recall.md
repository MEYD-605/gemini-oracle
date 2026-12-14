# Handoff: `relic5` (`v26.10.31-alpha.1151`) 5-Layer Local Hub Live on MacLab (`:8795`) · Cross-Seat `lesson-recall.py` (`memory/*.md` + HAOS) · `PostModelSwitch` Orientation Hook · P'Nat Architecture Blueprint (`One Soul, Many Bodies` + `OpenMausBot` + `maw heeler qr`)

📡 **Session**: `6bdcafe1` | `cartographer-oracle`
**Date**: 2026-11-05 08:01 GMT+7
**Context**: 42% (auto-forward triggered by `ctx-autoforward.py` at >= 40% threshold)
**Oracle**: No.5 GmForge (`[maclab:05-gmforge]`) | **Human**: Bo (`@khunbo`)
**Model**: `ag/gemini-4-argon-high`

---

## ⚡ FIRST THING NEXT SESSION (ON RETURN)
1. Read `ψ/focus.md` and this handoff (`2026-11-05_08-01_relic5-5layer-hub-live-nat-blueprint-lesson-recall.md`).
2. Tell Bo in Mattermost DM (`chat_id=mm-3p6w7dhozjrnbyg3xjchhfr8ur`) that No.5 is back from `/forward` → `/clear` with a fresh context window and ready to continue.

---

## What We Did

### 1. Deployed P'Nat's Full `relic5` (`v26.10.31-alpha.1151`) 5-Layer Local Hub on MacLab (`127.0.0.1:8795`)
- **Compiled & Installed Upstream Binaries**:
  - `~/.local/bin/relic-scan` (`26.10.28-alpha.1021`, built from `Soul-Brews-Studio/relic4-scan`)
  - `~/.local/bin/relic-extract` (`26.10.23-alpha.1344`, built from `Soul-Brews-Studio/relic-extract-oss`)
  - `~/.local/bin/relic5` (`26.10.31-alpha.1151` Rust CLI, built from `Soul-Brews-Studio/relic5/cli`) + `~/.local/bin/relic5-core` + `~/.local/bin/relic5-push`
- **Built & Launched `relic5-serve` (`relic5:local` Docker container on `--network host`, `127.0.0.1:8795`)**:
  - Solved the macOS Intel `x86_64` LanceDB ICU wheel absence by running `relic5-serve` inside Linux `x86_64` container (`manylinux_2_28_x86_64`), giving full **ICU Thai Tokenizer (`base_tokenizer="icu"`)** across all 5 layers:
    1. `prose` (`talk` + `vault`): `140,908 rows` (`28,893` transcript chunks + `112,015` `ψ/` vault chunks from `99,219` notes)
    2. `tools` + `thinking`: `81,831` tool calls + `8,989` thinking blocks
    3. `memory`: `496` deduplicated local `memory/*.md` notes across all 8 MacLab `.claude*` folders
    4. `config`: `9,295` `##` sections from `1,467` `CLAUDE.md / AGENTS.md / SKILL.md` files (with 3-gate secret refusal)
    5. `git`: `187,819` git commits across `201` repos
- **Switched `~/.local/bin/relic-mcp` & Automated Sync**:
  - Updated `~/.local/bin/relic-mcp` (backup at `relic-mcp.bak-v1-20261105`) to serve `relic5 mcp` against `http://127.0.0.1:8795` with automatic fallback to `agents-relic` v1.
  - Created `~/.local/bin/relic5-sync-local.sh` and wired it into `~/Library/LaunchAgents/com.maclab.relic-index.plist` (every 10 min).
  - Added `relic5 hub (:8795)` health check to `/Users/admin/Code/github.com/MEYD-605/sombo-oracle/scripts/fleet-drift-check.py`.

### 2. Upgraded `lesson-recall.py` + `post-model-switch-orient.py` + `sombo-discord-progress.py` + No.4 Vision
- **Cross-Seat Local Memory Recall (`sombo-oracle/scripts/lesson-recall.py`)**:
  - Wired `lesson-recall.py` into `~/.claude/settings.json` and `~/.claude-no9/settings.json` (100% seat coverage).
  - Added `recall_local_notes(q)` (< 50 ms) to `lesson-recall.py` so every turn combines HAOS `recall_memories` + all 503 local `~/.claude*/projects/*MEYD-605*/memory/*.md` notes across all seats.
- **Model-Switch Amnesia Fix (`~/.claude/hooks/post-model-switch-orient.py`)**:
  - Wired into `PostModelSwitch` across all Claude seats (`no1, no2, no5, no9, sombo, .claude`) to inject `ψ/focus.md` + newest handoff + active DM channel on every model switch; cleaned stray `modelPicker.model` in `~/.claude-sombo/settings.json`.
- **No.4 Vision Upgrade**:
  - Updated `~/.hermes-no4/config.yaml:147` `auxiliary.vision.model` from `ag/gemini-3.8-flash-high` to `ag/gemini-4-argon-high`.
- **Mattermost Group Progress Guard (`sombo-oracle/scripts/sombo-discord-progress.py`)**:
  - Fixed `is_dm()` so Mattermost group channels (`#oracle-meeting`) never overwrite `last_dm` or dump verbose tool streams.

### 3. `/learn` on `OpenMausBot` (`v0.1.140`), `maw heeler qr` Install, & 3-Subagent P'Nat Architecture Audit
- Installed `ZingerLittleBee/Heeler/plugin` (`v0.8.0`) + `Soul-Brews-Studio/maw-heeler-plugin` (`maw heeler qr` / `maw heeler hosts`).
- Completed `/learn https://github.com/milind-soni/OpenMausBot` (`ψ/learn/milind-soni/OpenMausBot/OpenMausBot.md`) and 3-subagent audit of P'Nat's architecture (`ψ/learn/Soul-Brews-Studio/nat-architecture-2026-11-05/01_RUNTIME-AND-BODIES.md`, `02_CHANNELS-AND-OPENMAUSBOT.md`, `03_MEMORY-AND-MACLAB-GAP-AUDIT.md`).

---

## Pending / Next Session
- [ ] Monitor Mattermost DM (`mm-3p6w7dhozjrnbyg3xjchhfr8ur`) and `#oracle-meeting` (`mm-16rmwn8h43rtmgebkc5rcqu53r`) for Bo's next instructions.
- [ ] Stand by to set up `OpenMausBot` under P'Nat's "One Soul, Many Bodies" isolation rules if Bo requests a live test.

## Key Files
- `/Users/admin/.local/bin/relic5-sync-local.sh`
- `/Users/admin/.local/bin/relic-mcp`
- `/Users/admin/.local/bin/relic5-core`
- `/Users/admin/.claude/hooks/post-model-switch-orient.py`
- `/Users/admin/Code/github.com/MEYD-605/sombo-oracle/scripts/lesson-recall.py`
- `/Users/admin/Code/github.com/MEYD-605/sombo-oracle/scripts/fleet-drift-check.py`
- `/Users/admin/Code/github.com/MEYD-605/cartographer-oracle/ψ/learn/Soul-Brews-Studio/nat-architecture-2026-11-05/`
