# claude-discord-channel Learning Index

## Source
- **Origin**: `./origin/` (`/Users/admin/.no6-home/ghq/github.com/Soul-Brews-Studio/claude-discord-channel`)
- **GitHub**: https://github.com/Soul-Brews-Studio/claude-discord-channel (`HEAD: 6c2c50e`, Apache-2.0)
- **Authors**: Built by Laris Labs Oracle for Soul Brews Studio / Ajarn Nat (`nazt`) — fork of `discord@claude-plugins-official` `0.0.4`
- **Related Book**: Book #18 in P'Nat Master Playbook Index (`Claude Code Channel ปะทะ Hermes Gateway` / `01-discord-channel-internals.pdf`)

## Explorations

### 2026-11-12 1558 (default)
- [[2026-11-12/1558_ARCHITECTURE|Architecture]]
- [[2026-11-12/1558_CODE-SNIPPETS|Code Snippets]]
- [[2026-11-12/1558_QUICK-REFERENCE|Quick Reference]]

**Key insights**:
1. **Multi-Bot Discord Server & Repo-Room Operating System for Claude Code**: Extends Anthropic's official `discord@claude-plugins-official` `0.0.4` plugin (which only listens to static channels and replies inline) with guild-wide policies (`guilds: { "<id>": policy }`), automatic thread creation (`threadOnMention`, `!!<name>`, `!!summon @Bot`, `!thread on|off`), temporary room unlock (`!here` / `!lock`), role calls (`roleCall`), and automated server provisioning (`!!setup` + `just guild-setup`).
2. **One Bot = One Listener + `forwardTo` / `mirrorTo` + `!ears`**: Enforces strict single-gateway-listener discipline per bot token while enabling multi-worktree and multi-machine routing:
   - `forwardTo`: Host bot holds the single Discord gateway connection and forwards messages via `herdr` into a worktree agent matched by `cwd` (`wt/<slug>`), which replies send-only via REST (`just say` / `discord-say.sh`).
   - `mirrorTo`: Sends a non-blocking (20s timeout) read-only copy to another session or machine (`machine:<label>:<abs path>`) without triggering duplicate Discord replies.
   - `!ears off|on`: Per-machine room/thread mute stored in `access.local.json` (never committed or overwritten by `access-sync`), re-read on every message with zero restart.
3. **Modular `laris/` Repo-Room Slash Suite (`2026-11-08` sync)**: Splits repo-room management into `plugins/discord/laris/{rooms,work,promote,archive,ids}.ts`, providing ephemeral instant-ack Discord slash commands (`/wt`, `/soul`, `/close`, `/done`, `/status`, `/office`, `/lean`, `/ls` with 💤 sleep / ☀️ wake, `/work`, `/archive`, `/promote`, `/git`, `/recent`, `/ids`, `/help`) plus a live auto-updating Kanban board (`📋・board` via `board.json`, refreshed 5s after thread changes).
4. **Hard-Earned Production Traps Fixed in `server.ts`**:
   - **Token-less session poisoning fix (Athena)**: Upstream exits when `DISCORD_BOT_TOKEN` is unset, causing Claude Code to cache `plugin:discord:discord` as failed in `~/.claude/mcp-needs-auth-cache.json` for 15 minutes across all sessions. The patch connects as an empty MCP server with no tools when no token is set.
   - **3-second Discord interaction rule**: Slash commands (`/wt`, `/soul`, `/done`, `/work`, `/promote`, `/archive`, `/close`, `/lean`, `/ls`, `/git`, `/recent`) are answered or deferred (`deferReply({ ephemeral: true })`) immediately by the plugin itself and spawn `maw soul ...` detached, preventing `"The application did not respond"` when an agent is busy.
