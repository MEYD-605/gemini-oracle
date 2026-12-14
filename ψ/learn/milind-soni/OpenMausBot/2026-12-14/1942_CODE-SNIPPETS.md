# OpenMausBot Bot API & Remote Teammates Architecture Study

> **Date**: 2026-12-14  
> **Source**: `/Applications/OpenMausBot.app/Contents/Resources/server/index.js`, `docs/bot-api.md`, `docs/headless-cli.md`

---

## 1. Bot API Key Minting (`bak_...`)

### Overview & Mechanics
- **Key Prefix**: `bak_` followed by 32 random bytes converted to hex (or base/alphanumeric per regex `bak_[\w-]{16,200}$`).
- **Storage**: Keys are stored **hashed** (`sha256`, 64-hex string `keyHash`) in bot configuration / records. The raw key is shown only once when minted via the UI.
- **Enabling via UI**: Bot settings → Advanced: Access → **Bot API** ("Let apps talk to this bot").
- **API Endpoint for Acts-as-Owner (Admin)**: 
  - `POST /api/bots/<botId>/bot-api/acts-as-owner` with JSON `{"enabled": true}`.

---

## 2. Remote Teammates Registration & Storage

### Storage File
- Stored locally in `remote-teammates.json` (managed by `RemoteTeammateStore`).
- Schema version: `1`, containing an array of teammate records up to `MAX_REMOTE_TEAMMATES = 50`.

### HTTP API Endpoints (`/api/remote-teammates`)
- **List Teammates**: `GET /api/remote-teammates`
- **Add Teammate**: `POST /api/remote-teammates`
  - JSON Schema input (`remoteTeammateInputSchema`):
    ```json
    {
      "name": "string",
      "address": "string (URL, e.g. http://100.83.0.1:8799 or https://...)",
      "botId": "string (1-128 chars, alphanumeric & hyphens/underscores)",
      "key": "string (bak_...)"
    }
    ```
- **Remove Teammate**: `DELETE /api/remote-teammates/<id>`
- **Check Teammate Connectivity**: `GET /api/remote-teammates/<id>/check`

---

## 3. Remote Dispatch via `/hooks/api/bots/<botId>/messages`

### Endpoint & Authentication
- **URL Pattern**: `${base}/hooks/api/bots/${encodeURIComponent(botId)}/messages`
- **Authentication**: `Authorization: Bearer bak_...` (where the bearer token is the raw bot API key).
- **Request Body JSON**:
  ```json
  {
    "message": "string (up to 20,000 characters)",
    "thread": "string (optional, to continue existing thread)",
    "wait": 50 // number, max 300 seconds
  }
  ```

### Network & Security Rules (CRITICAL)
1. **Address Validation (`notAServerAddress`)**:
   - The hostname is extracted from `teammate.base`.
   - IP addresses belonging to link-local, metadata, or reserved ranges (`NOT_A_SERVER = new Set(["link-local","metadata","reserved"])`) are rejected.
2. **Tailscale & HTTP vs HTTPS**:
   - `http://` is fully permitted on local network, LAN, Tailscale IPs (`100.x.y.z`, `*.ts.net`), or `*.local`.
   - `https://` is required for public cloud domains.
3. **Responses**:
   - `200 OK`: `{"reply": "...", "thread": "<id>"}`
   - `202 Accepted`: `{"thread": "<id>", "status": "working"}` or `{"thread": "<id>", "status": "needs_approval"}`
   - Error Statuses: `400` (bad body), `401` (wrong key), `403` (refused / API disabled), `404` (no such thread/bot), `409` (busy / limit reached), `429` (rate limited >10 calls/min), `502` (failed).

---

## Summary of Exact Endpoints & Rules

| Component | Path / File | Key Details |
|---|---|---|
| **Bot API Endpoint** | `/hooks/api/bots/<botId>/messages` | POST, Bearer `bak_...`, JSON body with `message`, optional `thread` and `wait`. |
| **Remote Teammates API** | `/api/remote-teammates` | GET (list), POST (add), DELETE & CHECK by UUID. |
| **Storage** | `remote-teammates.json` | Max 50 teammates (`MAX_REMOTE_TEAMMATES = 50`). |
| **Tailscale / HTTP Rule** | `http://100.x.y.z` | Plain `http://` works for Tailscale (`100.x.y.z`), LAN, and `.local`. Blocked only for link-local/metadata/reserved IPs. |
