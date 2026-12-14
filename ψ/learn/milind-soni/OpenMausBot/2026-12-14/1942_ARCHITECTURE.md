# OpenMausBot v0.1.206 Multi-Machine Architecture Documentation

> **Document Version**: 1.0.0  
> **Target Version**: OpenMausBot `0.1.206`  
> **Source Files Verified**:
> 1. `docs/bot-api.md`
> 2. `docs/multi-device.md`
> 3. `docs/desktop-companion.md`
> 4. `/Applications/OpenMausBot.app/Contents/Resources/server/index.js` (Lines 15300–15480, implementing `remote-teammates` and `bak_` Bot API bindings)

---

## 1. Overview of Multi-Machine Patterns in OpenMausBot `0.1.206`

OpenMausBot provides three distinct architectural patterns for scaling or distributing operations across multiple machines, servers, and devices. Each pattern makes different trade-offs regarding state isolation, network topology, tool execution locality, and inter-bot coordination.

---

### Pattern A: Separate Independent OMB Servers + "Teammates on Other Servers"
(`remote-teammates` via Bot API with `bak_` credentials)

In this decentralized federation model, two or more completely independent OpenMausBot server instances run on separate machines (e.g., Server 1 on a local workstation, Server 2 on a cloud VPS or remote node). Each server maintains its own distinct database, storage, bot registry, and local environment.

#### Architecture & Data Flow
1. **Bot API Enablement**: On the target remote bot's settings card, the user enables "Let apps talk to this bot" (`Bot API`), which generates a bearer token starting with the prefix `bak_`.
2. **Teammate Registration**: On the local server, the user registers the remote bot via the Remote Teammates API (`POST /api/remote-teammates`), providing the remote server address (HTTPS or private HTTP/Tailscale), bot ID, and the `bak_` key.
3. **Delegation (`coordinate_bots`)**: When a local bot assigns work to a remote teammate, the local server sends an HTTP POST request to the remote server's Bot API endpoint:
   - **Endpoint**: `{base}/hooks/api/bots/{botId}/messages`
   - **Headers**: `Authorization: Bearer bak_...`, `Content-Type: application/json`
   - **Payload**: `{"message": "...", "thread": "<id>", "wait": <seconds>}`
4. **Execution & Waiting**:
   - The remote server spawns a confined thread running under the specified bot's instructions and memory.
   - The caller waits up to `MAX_WAIT_S` (default/max 300 seconds). If processing takes longer, the server responds with `202 {"thread": "<id>", "status": "working"}`, and the local server periodically polls the remote thread via `GET .../messages?thread=<id>`.
5. **Isolation Guarantees**:
   - **Fault Isolation**: If Server 1 crashes or loses power, Server 2 continues running unaffected.
   - **Storage Isolation**: Conversations, memory databases, and configuration files are physically separated.
   - **Access Boundaries**: Remote calls run strictly confined and in `Ask` mode unless explicitly configured otherwise by the server owner (via "Acts as me").

#### What Works vs. What Does NOT Work Across Remote Teammates
| Feature / Capability | Status | Notes |
|---|---|---|
| **Plain Text Messaging & Questions (`consult`)** | ✅ Supported | Full text exchange across servers. |
| **One-Way Notices (`notify`)** | ✅ Supported | Dispatches fire-and-forget instructions without waiting for a reply. |
| **Persistent Standing Threads** | ✅ Supported | Maintains conversation continuity across calls using cached remote thread IDs (`conversations2` mapping). |
| **Rooms / Group IDs (`groupId`)** | ❌ **Not Supported** | `unsupported()` explicitly blocks group/room routing across remote servers ("Teammates on other servers are in no room here"). |
| **File Attachments (`files`)** | ❌ **Not Supported** | Files do not cross server boundaries; instructions must embed required content directly in text payloads. |
| **Shared Team Memory / Direct DB Access** | ❌ **Not Supported** | Each instance owns its isolated storage; data sharing occurs purely through message payloads. |
| **Approvals** | ⚠️ Restricted | If a remote bot hits an approval gate, it returns `needs_approval`, which must be resolved locally by the remote server's owner. |

---

### Pattern B: Single OMB Server + Companion Desktop App ("Your Other Computers")
(`multi-device.md` / Tailscale Pairing / Multi-Client UI Routing)

In this centralized multi-device model, a single OpenMausBot desktop application instance acts as the **Host** server, while other computers or devices act as **Clients** connecting via a secure Tailscale mesh network.

#### Architecture & Data Flow
1. **Host Setup**: On the host computer, the user enables **Settings → Phone & devices → Your other computers**. Tailscale integration initializes, outputting a secure endpoint (`https://<name>.ts.net` or `http://<name>.ts.net:8799`).
2. **Client Pairing**: The user generates a one-time 12-character pairing code on the host and inputs it into the client desktop app (`＋ → Connect to a server`).
3. **Session Routing**: The client desktop app renders the host's bot rail alongside (or instead of) local instances. All user inputs, prompt submissions, and UI interactions are transmitted over encrypted Tailscale channels directly to the host server.
4. **Execution Locality**:
   - Bots, conversations, keys, routines, and memory reside exclusively on the host.
   - Routines execute entirely on the host machine.
   - Local browser automation, screen captures, and OS tool executions take place on the host (or leverage the active client's forwarded session context depending on the active lending state).
5. **Isolation & Security Guarantees**:
   - **Network Boundaries**: Traffic is restricted strictly to the Tailscale virtual private network (MagicDNS). Local Wi-Fi devices outside the tailnet cannot reach the service.
   - **Session Control**: Every client requires explicit one-time code pairing and receives an isolated session that the host can revoke at any time under **Paired** devices.

---

### Pattern C: Single OMB Server + Custom Engine / Remote CLI Wrapper (`customAcp`)
For headless or scripted environments, OpenMausBot supports custom Agent Client Protocol (ACP) wrappers and CLI integrations where external orchestration tools communicate directly with internal server APIs or agent loops. This permits programmatic agent automation while maintaining the host server's core security boundaries and permission models.

---

## 2. Summary of Verified Source Implementation (`index.js` & Docs)

From examining lines 15300–15480 of `/Applications/OpenMausBot.app/Contents/Resources/server/index.js`:
- **Constants**: `MAX_REMOTE_TEAMMATES = 50`, `MAX_WAIT_S = 300`, `CALL_MARGIN_MS = 15s`, `MAX_ANSWER_BYTES2 = 1MB`.
- **Validation**: Strict URL and origin validation (`serverOnlyLookup`) prevent server calls to link-local, metadata, or reserved loopback addresses when communicating externally, ensuring secure federation over Tailscale or authenticated TLS endpoints.
- **Error Handling**: Comprehensive mapping of HTTP status codes (`400`, `401`, `403`, `404`, `409`, `429`, `502`) into human-readable teammate failure descriptions (`wrong_key`, `refused`, `no_thread`, `rate_limited`, `unreachable`).

---

## 3. General Architectural Summary
OpenMausBot's multi-machine capabilities cleanly separate **federated autonomous agents** (Pattern A: independent servers coordinating via authenticated Bot API webhooks) from **distributed user interfaces** (Pattern B: centralized host server accessed securely across client devices via Tailscale mesh networking). This dual-paradigm approach ensures both robust fault tolerance across independent nodes and seamless multi-device accessibility for individual operators.
