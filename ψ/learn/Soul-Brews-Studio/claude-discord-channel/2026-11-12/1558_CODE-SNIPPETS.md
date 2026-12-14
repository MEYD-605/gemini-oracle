# Code Snippets: `Soul-Brews-Studio/claude-discord-channel`

## 1. Zero-API Snowflake Timestamp Extraction for `📋・board` & `/recent`
Located in `plugins/discord/laris/rooms.ts:53-68`. Instead of making expensive REST calls to fetch message timestamps across dozens of repo rooms and threads, the plugin extracts millisecond timestamps directly from Discord's 64-bit Snowflake IDs (`(BigInt(id) >> 22n) + 1420070400000n`) using `discord.js`'s in-memory gateway cache:

```typescript
export async function recentLines(access: Access, guild: any, n: number): Promise<string[]> {
  const act: any = await guild.channels.fetchActiveThreads().catch(() => null)
  const threads: any[] = act ? [...act.threads.values()] : []
  const rooms = Object.entries(access.groups ?? {}).filter(([, g]: any) => g?.repo && !g.deny && !g.archived).map(([id]) => id)
  const at = (mid?: string | null) => mid ? Number((BigInt(mid) >> 22n) + 1420070400000n) : 0
  const items: { t: number; line: string }[] = []
  for (const id of rooms) {
    const room: any = guild.channels.cache.get(id)
    if (!room) continue
    const icon = String(room.name).split('・')[0]
    if (at(room.lastMessageId)) items.push({ t: at(room.lastMessageId), line: `${icon} <#${id}>` })
    for (const t of threads.filter(t => t.parentId === id)) if (at(t.lastMessageId)) items.push({ t: at(t.lastMessageId), line: `${icon} <#${t.id}>` })
  }
  const ago = (t: number) => { const m = Math.round((Date.now() - t) / 60000); return m < 1 ? 'now' : m < 60 ? `${m}m` : m < 2880 ? `${Math.round(m / 60)}h` : `${Math.round(m / 1440)}d` }
  return items.sort((a, b) => b.t - a.t).slice(0, n).map(x => `\`${ago(x.t).padStart(4)}\` ${x.line}`)
}
```

## 2. Detecting Sleeping Soul Worktrees (`/work` ☀️ Wake Souls)
Located in `plugins/discord/laris/work.ts:34-41`. Compares soul worktrees on disk (`wt/*-oracle-soul/.discord/launch.sh`) against active `herdr` agent working directories:

```typescript
export function sleepingSouls(repo: string): string[] {
  const wt = join(process.env.GHQ_ROOT || '/opt/Code', 'github.com', repo, 'wt')
  let dirs: string[] = []
  try { dirs = readdirSync(wt).filter(d => d.endsWith('-oracle-soul') && existsSync(join(wt, d, '.discord', 'launch.sh'))) } catch { return [] }
  let cwds = new Set<string>()
  try { cwds = new Set(JSON.parse(spawnSync('herdr', ['--session', 'laris-co', 'agent', 'list'], { encoding: 'utf8', timeout: 8000 }).stdout).result.agents.map((a: any) => a.cwd)) } catch {}
  return dirs.filter(d => !cwds.has(join(wt, d))).map(d => d.replace(/-soul$/, '')).slice(0, 10)
}
```

## 3. Smart `/done` Worktree Inspection (Dirty/Unpushed vs Clean Teardown)
Located in `plugins/discord/server.ts:2340-2348`. Checks `git status --porcelain` and `git rev-list --count origin/HEAD..HEAD` before deciding whether to ask the agent to open a PR or immediately unlink and remove the worktree:

```typescript
if (kind === 'wt') {
  const W = join(process.env.GHQ_ROOT || '/opt/Code', 'github.com', repo, 'wt', name)
  const d = spawnSync('git', ['-C', W, 'status', '--porcelain'], { encoding: 'utf8' }).stdout.split('\n').filter(Boolean).length
  const a = Number(spawnSync('git', ['-C', W, 'rev-list', '--count', 'origin/HEAD..HEAD'], { encoding: 'utf8' }).stdout.trim() || 0)
  state = d || a ? `has work: ${d} uncommitted, ${a} not on main → its agent commits, pushes, opens a PR; the thread stays until merged`
    : 'nothing left → unlink, archive this thread, remove the worktree (branch kept)'
}
```

## 4. Discord Components v2 Section List for `/close` in a Room
Located in `plugins/discord/laris/rooms.ts:157-166`. Uses Discord Components v2 (`flags: 64 | 32768`, Section `type: 9` with button accessory, Text Display `type: 10`) posted directly via REST to render a compact per-thread `Close` table:

```typescript
export async function closeRoomList(access: Access, room: any, note = ''): Promise<any> {
  const list = (await roomThreads(room)).map(t => ({ t, l: threadLine(access, t) })).filter(x => x.l.closable).slice(0, 10)
  const head = { type: 10, content: `**Threads in <#${room.id}>**${list.length ? '' : '\nnothing left to close (office never closes)'}${note ? '\n' + note : ''}` }
  const rows = list.map(x => ({ type: 9, components: [{ type: 10, content: `**${x.t.name}**\n-# ${x.l.label.split(' · ').slice(1).join(' · ')}` }],
    accessory: { type: 2, style: 4, label: 'Close', custom_id: `close:one:${x.t.id}` } }))
  const all = list.length > 1 ? [{ type: 2, style: 4, custom_id: 'close:all', label: `Close all (${list.length})` }] : []
  return { flags: 64 | 32768, components: [head, ...rows, { type: 1, components: [...all,
    { type: 2, style: 2, custom_id: 'close:refresh', label: 'Refresh' }, { type: 2, style: 2, custom_id: 'close:done', label: 'Done' }] }] }
}
```
