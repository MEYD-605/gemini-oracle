# Architecture: `Soul-Brews-Studio/claude-discord-channel`

## 1. Overview & Purpose
`claude-discord-channel` is Soul Brews Studio / Laris Co's production fork of Anthropic's official Claude Code Discord channel plugin (`discord@claude-plugins-official` `0.0.4`, Apache-2.0).

While upstream only lets a single bot listen in explicitly listed channels and answer inline, `claude-discord-channel` turns a Discord guild into a full **Multi-Oracle Repo-Room Operating System** where:
- Every repository has its own Discord room (`📦・<owner>∕<repo>`).
- Every worktree (`wt/<slug>`) or summoned Oracle Soul (`🧬 <oracle>-oracle`) gets its own dedicated Discord thread inside that repo room.
- A live Kanban board (`📋・board`) tracks open offices, active souls, worktrees, recent talk, and room lifecycle events in real time without polling the Discord REST API.

---

## 2. Repository Layout
```text
claude-discord-channel/
├── .claude-plugin/
│   └── marketplace.json          # Plugin marketplace manifest ("soul-brews" -> ./plugins/discord)
├── docs/
│   ├── PATCHES.md                # Detailed specification of all Laris Co patches & operational lessons
│   ├── UPSTREAM-README.md        # Original unmodified Anthropic discord 0.0.4 README
│   └── upstream.patch            # Unified diff against upstream 0.0.4 server.ts
├── plugins/
│   └── discord/
│       ├── .claude-plugin/       # Plugin metadata
│       ├── .mcp.json             # MCP stdio server entry point (bun server.ts)
│       ├── ACCESS.md             # Access control guide
│       ├── package.json          # Dependencies (@modelcontextprotocol/sdk, discord.js)
│       ├── server.ts             # Core MCP channel + Discord gateway + command router (3,290 lines)
│       ├── skills/               # Bundled access & configure skills
│       └── laris/                # Modular repo-room orchestration suite (added 2026-11-08)
│           ├── rooms.ts          # 📋・board updater, /office, /close, /status, /lean, /recent, /soul picker
│           ├── work.ts           # /work repo report & ☀️ Wake sleeping souls
│           ├── promote.ts        # /promote talk thread -> GitHub repo + repo room
│           ├── archive.ts        # /archive & --unarchive repo rooms
│           └── ids.ts            # Guild-wide ID <-> Name index (STATE_DIR/ids.json) & /ids search
└── tests/
    └── ears-test.ts              # Unit test for !ears on|off atomic access.local.json state transitions
```

---

## 3. Core Subsystems

### 3.1 Three-Layer Access & Per-Machine Override (`access.json` + `access.local.json`)
Each bot maintains its state in `DISCORD_STATE_DIR` (`~/.claude/channels/<name>/`):
1. `access.json`: Generated from `oracles/access-defaults.yaml` + `oracles/<name>/config.yaml` + `oracles/<name>/access.jsonl` via `just access-sync <name>`. Supports:
   - `guilds: { "<guildId>": <policy> }` for server-wide defaults.
   - `groups: { "<channelOrThreadId>": <policy> }` for room/thread overrides (`requireMention`, `threadOnMention`, `historyBackfill`, `forwardTo`, `mirrorTo`, `deny`, `repo`, `layout: 9`, `souls`, `threads`).
2. `access.local.json`: Per-machine override merged key-by-key over `access.json` on every message (never committed, never overwritten by `access-sync` or `saveAccess`). Powers `!ears off` (`{ "deny": true, "earsOff": true }`) and `!ears on`.
3. `joined.json` & `modes.json`: Persists joined threads (`!!summon`, thread mentions, role calls) and per-room `!thread on|off` mode across restarts.

### 3.2 Message Routing: `forwardTo` & `mirrorTo`
To obey **"One bot = one body"** (only one process holds a bot's Discord Gateway token):
- **`forwardTo`**: The host bot (`LarisCo`, `host: true`) holds the gateway connection. When a message arrives in a thread/room with `forwardTo: "/abs/path/to/repo/wt/<slug>"`, the plugin resolves the running `herdr` agent whose `cwd` matches that path, injects the message into that pane, and reacts `📨`. The worktree agent replies via send-only REST (`discord-say.sh`).
- **`mirrorTo`**: Sends a read-only copy of delivered messages to additional local or remote `herdr` panes (`machine:<label>:<abs path>`) with a 20-second background timeout. The recipient is instructed not to reply on Discord.

### 3.3 Thread & Room Lifecycle Commands (`plugins/discord/laris/`)
All repo-room slash commands are intercepted and acknowledged (`deferReply` / `reply` ephemeral) directly by `server.ts` within Discord's 3-second window, delegating heavy Git/GitHub/worktree operations to `maw soul` and `laris-team/tools/*.sh` in detached background processes:
- **`/wt [name]`**: Opens a new worktree + thread (when run in a room) or binds to the current thread (`/wt here` when run inside a thread), or summons a soul if `name` matches `<name>-oracle`.
- **`/soul`**: Interactive select menu + `Add` / `Remove` / `List all` buttons; supports reviving sleeping souls and prefixing thread names with the soul's emoji icon.
- **`/done`**: Smart thread/room completion — if a worktree has uncommitted or unpushed commits, instructs its agent to commit, push, and open a PR; if clean, unlinks and removes the worktree and archives the thread; if a soul thread, puts the soul body to sleep (`💤`) and archives the thread.
- **`/close` & `/lean`**: `/close` archives a thread (or renders a Discord Components v2 interactive list / CheckboxGroup modal in a room). `/lean` detects threads idle > 24h, offices idle > 6h, and `STALE` checkouts, closing them in one click.
- **`/office`**: Toggles the room's `office` thread. Closing posts a participation summary to the room; opening reuses the archived `office` thread and runs `maw soul work <repo> --post=<thread> --yes`.
- **`/promote`**: Converts a `!!<name>` talk thread into a real GitHub repository + `📦・<owner>∕<repo>` room (detecting existing close-match repos via exit code 3 before creating a new one).
- **`/work` & `/archive`**: `/work` generates a repo status report and offers a `☀️ Wake souls (N)` button for sleeping soul worktrees (`herdr` check against `.discord/launch.sh`). `/archive` moves a finished repo room to `🗄️ Archive` and puts its souls/threads away.
- **`/ls`, `/git`, `/recent`, `/ids`**: Read-only inspection commands for `maw ls` (with interactive sleep/wake menus), multi-org Git search (`git-slash.sh`), snowflake-derived recent activity (`recentLines` / `recentRooms`), and guild ID mapping (`ids.json`).
