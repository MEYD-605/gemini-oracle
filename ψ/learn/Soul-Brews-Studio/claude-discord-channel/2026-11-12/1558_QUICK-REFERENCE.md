# Quick Reference: `Soul-Brews-Studio/claude-discord-channel`

## 1. Installation Modes (Pick ONE per machine)

### Mode A: Marketplace Plugin (`discord@soul-brews`)
```bash
/plugin marketplace add Soul-Brews-Studio/claude-discord-channel
/plugin install discord@soul-brews
claude plugin disable discord@claude-plugins-official

DISCORD_BOT_TOKEN=... DISCORD_STATE_DIR=~/.claude/channels/<name> \
  claude --dangerously-load-development-channels plugin:discord@soul-brews
```

### Mode B: Overlay `server.ts` onto Official Plugin (`discord@claude-plugins-official`)
```bash
/plugin install discord@claude-plugins-official
cp -r plugins/discord/server.ts plugins/discord/laris ~/.claude/plugins/cache/claude-plugins-official/discord/0.0.4/
DISCORD_BOT_TOKEN=... DISCORD_STATE_DIR=~/.claude/channels/<name> \
  claude --channels=plugin:discord@claude-plugins-official
```

---

## 2. Chat Bang Commands (`!` / `!!`)

| Command | Behavior |
|---|---|
| `!!<name> [@Bot...]` | Host opens/reuses public thread `<name>`, adds trusted humans + tagged bots |
| `!!summon @Bot [@Bot...]` | Tagged bots share one thread named after their slugs (`#oracles` / `summonRooms`) |
| `!!setup` | Host provisions `#townhall`, `#oracles`, per-bot command threads, and prints `just guild-setup` lines |
| `!thread <name>` | Opens a thread `<name>` on that message and answers inside it |
| `!thread on` / `!thread off` | Toggles room between thread mode (🧵) and inline mode (💬) in `modes.json` |
| `!here [30m\|2h]` / `!lock` | Unlocks room (🔓) for untagged messages with idle timer (default 10m); `!lock` locks immediately (🔒) |
| `!ears off` / `!ears on` | Silences (🙉) or restores (👂) bot in this room/thread on this machine only (`access.local.json`) |
| `!leave` / `!kick @Bot\|@role` | Removes all or specified bots/roles from a joined thread (`joined.json`) |

---

## 3. Repo-Room Slash Commands (`plugins/discord/laris/`)

| Slash Command | Purpose |
|---|---|
| `/wt name:<slug>` | In room: creates new worktree + thread; in thread: binds current thread (`/wt here`); `name:<oracle>-oracle` brings in a soul |
| `/soul` | Ephemeral picker to Add / Remove / List souls in the repo room or thread (adds soul icon prefix) |
| `/done` | Finishes thread/room properly: dirty wt -> commit/push/PR; clean wt -> unlink + remove wt + archive; soul -> 💤 sleep + archive |
| `/close` | Archives current thread, or shows interactive Components v2 Close table in a room |
| `/status` | Lists open threads + local worktree checkouts (`room-status.py`) + `Tidy N stale` button |
| `/office` | Opens/reopens `office` thread (and triggers `/work` report) or closes it with a participation summary |
| `/lean` | Detects threads idle > 24h, office idle > 6h, and `STALE` checkouts; one `Lean ✓` button cleans them up |
| `/work [repo:<url\|#room\|.>]` | Runs `maw soul work --dry`, shows plan + soul picker + `☀️ Wake souls` button |
| `/archive [room:<#id>]` | Archives a finished repo room (`🗄️ Archive`, souls out, threads archived) or unarchives it |
| `/promote [name:<owner/repo>]` | Promotes a `!!<name>` talk thread into a GitHub repo + `📦・<owner>∕<repo>` room |
| `/ls` | Shows `maw ls` `herdr` spaces (marks current repo with `👉`) + interactive Sleep (`💤`) / Wake (`☀️`) menus |
| `/git [kind:all] [find:<query>]` | Read-only git view of room's repo (or all user/org repos with `kind:all`) |
| `/recent` | Lists newest talk across repo rooms/threads (from Snowflake IDs) + recent room open/archive/unarchive events |
| `/ids [find:<query>]` | Searches `STATE_DIR/ids.json` mapping of categories, rooms, threads, people, and bots |
| `/help` | Displays ephemeral cheat sheet of all repo-room commands |
