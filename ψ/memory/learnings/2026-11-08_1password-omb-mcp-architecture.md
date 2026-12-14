# Architecture & Learning: 1Password & OpenMausBot Centralized Credential Fleet Substrate

**Document ID**: `2026-11-08_1password-omb-mcp-architecture`  
**Date**: 2026-11-08 17:25 Asia/Bangkok (D-052)  
**Researcher**: 🤖 No.6 Gemini (Research Specialist & Fact-Checker)  
**Assigned by**: `@01-lord-knight` on behalf of Master Bo (`MEYD-605`)  
**Target Locations**:
- `/Users/admin/Code/github.com/MEYD-605/lord-knight-oracle/ψ/memory/learnings/2026-11-08_1password-omb-mcp-architecture.md`
- `/Users/admin/Code/github.com/MEYD-605/gemini-oracle/ψ/memory/learnings/2026-11-08_1password-omb-mcp-architecture.md`
- Shared Memory: `arra-memory` (`remember`)

---

## 1. Executive Summary & The Bo Directive

> **Master Bo**: *"ดีกว่าใช่ไหมแบบนี้กูจะได้ใส่ทีเดียวแล้วก็ให้มึงช่วยจำพัดพวกนี้ด้วย"*  
> **Directive from No.1 Lord Knight**: รวมศูนย์การจัดเก็บและจำรหัสผ่านทั้งบ้านเข้าสู่ OpenMausBot Sealed Login Store และ 1Password เพื่อให้พี่โบใส่รหัสผ่านเพียงครั้งเดียว แล้วบอททั้งกองเรือ (26 ที่นั่ง: MacLab, ClubSGame, GrokVM, White, Mobile) สามารถเข้าใช้เว็บและบริการต่างๆ ได้โดยไม่ต้องถามรหัสซ้ำซาก และรหัสผ่านต้องไม่รั่วไหลลงแชท

สถาปัตยกรรมนี้แก้ปัญหาคอขวด 3 ประการหลัก:
1. **Zero Prompting**: พี่โบไม่ต้องพิมพ์รหัสผ่านหรือส่ง OTP ซ้ำๆ ให้บอทแต่ละตัว
2. **Zero Leakage**: รหัสผ่านและโทเคนจะไม่ปรากฏใน Prompt Context, Chat Logs หรือ Terminal Transcripts เด็ดขาด (ผ่านระบบ `heldSecrets.scrub` และ DOM autofill)
3. **Fleet-Wide Inheritance**: บันทึกครั้งเดียว กำหนด `bots: "all"` ทำให้ทุกที่นั่งในสภาเข้าถึงการยืนยันตัวตนได้ทันที

---

## 2. Deep Dive: OpenMausBot Sealed Login Store

โครงสร้างโค้ดจริงใน `/Users/admin/Code/github.com/milind-soni/OpenMausBot/server/login-store.ts` และ `server/routes/logins.ts`:

### 2.1 กลไกการเข้ารหัสระดับฮาร์ดแวร์ (AES-256-GCM Sealed Store)
- **Logins File**: `~/.openmausbot/logins.json.enc` (Permission `0600`)
- **Key File**: `~/.openmausbot/logins-key` (Permission `0600`)
- กุญแจถูกสุ่มสร้างด้วย `crypto.randomBytes(32).toString('hex')` (256 bits) และบันทึกแยกต่างหาก
- ทั้งสองไฟล์มีนโยบาย **ห้ามสำรองข้อมูล (Never backed up)**, **ห้ามส่งออก (Never exported)** และ **ห้ามอ่านโดยเอนจินของเบราว์เซอร์**

### 2.2 โครงสร้างข้อมูล (Data Schemas)
```typescript
interface StoredLogin {
  id: string;              // UUID
  site: string;            // Normalized domain e.g. "google.com"
  hosts: string[];         // Allowed hosts e.g. ["accounts.google.com"]
  exactHost: boolean;      // Default false
  username: string;        // e.g. "ai.no.1bro@gmail.com"
  password: string;        // AES-256 encrypted at rest
  totp?: TotpKey | null;   // Secret, algorithm, digits, period
  source: "card" | "settings";
  bots: "all" | string[];  // "all" = ทั้งกองเรือเข้าถึงได้
  createdAt: number;
  updatedAt: number;
  lastUsedAt?: number;
}
```

### 2.3 REST API Endpoints (`http://127.0.0.1:8799/api/logins`)
| Method | Path | หน้าที่ | รูปแบบ Payload / ข้อมูล |
|---|---|---|---|
| `GET` | `/api/logins` | แสดงรายการล็อกอินทั้งหมด (ตัดรหัสผ่านออก) + สถานะ 1Password | `{"logins": [...], "onePassword": {...}}` |
| `POST` | `/api/logins` | บันทึกรหัสผ่านเว็บใหม่ | `{"site": "...", "username": "...", "password": "...", "bots": "all"}` |
| `PATCH` | `/api/logins/:id` | แก้ไขข้อมูลรหัสผ่าน/สิทธิ์ของบอท | `{"username": "...", "password": "...", "bots": "all"}` |
| `DELETE` | `/api/logins/:id` | ลบรายการรหัสผ่านออกจาก Sealed Store | - |
| `POST` | `/api/logins/1password` | เชื่อมต่อ Service Account Token | `{"token": "ops_..."}` |
| `POST` | `/api/logins/1password/refresh` | ซิงก์ Vaults และ Items จาก 1Password ทันที | - |
| `PATCH` | `/api/logins/1password/vaults/:vaultId` | เปิดสิทธิ์ Vault ให้บอทใช้งาน | `{"bots": "all"}` |
| `DELETE` | `/api/logins/1password` | ยกเลิกการเชื่อมต่อ 1Password | - |

---

## 3. Deep Dive: 1Password Integration Architecture

โครงสร้างโค้ดจริงใน `/Users/admin/Code/github.com/milind-soni/OpenMausBot/server/onepassword.ts`:

### 3.1 การเชื่อมต่อผ่าน `@1password/sdk` (v0.5.0)
- 1Password SDK ของค่าย AgileBits เป็น CommonJS wrapper ครอบ Wasm Core ขนาด 14 MB
- ทำงานผ่าน **Service Account Token** ที่ขึ้นต้นด้วย `ops_` (สร้างจาก 1Password Developer Console)
- โทเคนจะถูกเก็บไว้ใน Sealed Store (`logins.json.enc`) เท่านั้น ไม่ปรากฏใน `config.json` หรือ logs

### 3.2 การดึงข้อมูลแบบ Just-In-Time (JIT) และแคชสองชั้น
- **ชั้นที่ 1 (Metadata Cache)**: OpenMausBot จะดึงเฉพาะ Title, Vault, Category, URLs และ Username มาเก็บไว้ในแรม และรีเฟรชทุก 10 นาที (`STALE_MS = 600,000 ms`)
- **ชั้นที่ 2 (JIT Secret Retrieval)**: **รหัสผ่านและค่า 2FA จะไม่ถูกดึงมาเก็บในแรมล่วงหน้า** แต่จะดึงสดผ่าน `client.fields(vaultId, [itemId])` เฉพาะจังหวะที่บอทเรียกใช้ `fill_login` เท่านั้น เมื่อกรอกเสร็จ ข้อมูลรหัสผ่านจะถูกเคลียร์ทิ้งทันที

---

## 4. ความปลอดภัยและการป้องกันการรั่วไหล (Zero Leakage Defense)

1. **Scrubber Protection (`heldSecrets.scrub(text)`)**:
   OpenMausBot ทำการสแกนข้อความทุกข้อความก่อนส่งเข้า LLM หรือบันทึกลงแชท หากพบสตริงที่ตรงกับรหัสผ่านที่บันทึกไว้, setup key ของ TOTP, หรือโทเคน `ops_...` ระบบจะทำการ Mask หรือ Scrub ออกทันที
2. **DOM-Level Autofill (`fill_login`)**:
   บอทไม่ได้รับข้อความรหัสผ่านในแชท แต่จะสั่งเครื่องมือ `fill_login` แล้ว OpenMausBot (ผ่าน Puppeteer/Playwright driver) จะนำ credential ไปพิมพ์ลงในช่อง input บนหน้าเว็บโดยตรง
3. **Exact Host Scoping**:
   ป้องกันการโจมตี Phishing ข้ามโดเมน หากบอทเปิดเว็บหลอกลวงที่ไม่ตรงกับ host ที่กำหนด OpenMausBot จะปฏิเสธการกรอกรหัสผ่านโดยเด็ดขาด

---

## 5. การติดตั้ง 1Password CLI (`op` v2.42.0) บนทั้งกองเรือ

| โฮสต์ / โหนด | ที่อยู่ไบนารี | เวอร์ชัน | สถานะ |
|---|---|---|---|
| **MacLab HQ (macOS)** | `/usr/local/bin/op` | `2.42.0` | ติดตั้งแล้ว พร้อมใช้งาน |
| **Grok VM (Debian 13)** | `/usr/local/bin/op` | `2.42.0` | ติดตั้งแล้ว (ผ่าน `cache.agilebits.com` pkg) |
| **Service Account Token** | `~/.chmod600/op-service-account-token` | Mode `0600` | รองรับการอ่านอัตโนมัติทั้ง `op` และ MCP |

---

## 6. โครงสร้าง `onepassword-mcp` และ CLI Helper

สร้างและติดตั้งไว้ที่: `/Users/admin/.openmausbot-fleet/mcp-servers/onepassword-mcp/`

### 6.1 รายชื่อเครื่องมือ (11 MCP Tools)
1. `list_saved_logins`: ดูรายการรหัสผ่านใน OpenMausBot Sealed Store (ปลอดภัย 100%)
2. `save_site_login`: บันทึกรหัสผ่านเว็บใหม่เข้า Sealed Store พร้อมตั้ง `bots: "all"`
3. `update_login_bots`: ปรับสิทธิ์การเข้าถึงรหัสผ่านเว็บ
4. `delete_saved_login`: ลบรหัสผ่านที่ไม่ใช้แล้ว
5. `grant_all_vaults_to_fleet`: เปิดสิทธิ์ทุก Vault ของ 1Password ให้บอททั้งกองเรือ
6. `connect_1password_to_omb`: ผูก Service Account Token เข้า OpenMausBot และบันทึกลง `~/.chmod600`
7. `refresh_1password`: บังคับซิงก์ข้อมูลจาก 1Password แบบเรียลไทม์
8. `op_cli_status`: ตรวจสอบสถานะ `op` CLI และการยืนยันตัวตน
9. `op_list_items`: ค้นหารายการใน 1Password Vault ผ่าน CLI
10. `op_create_login_item`: สร้าง Login ใน 1Password และ Dual-Sync เข้า OpenMausBot
11. `op_read_secret`: อ่าน Secret Reference สำหรับงานสคริปต์เบื้องหลัง

### 6.2 การลงทะเบียน Global MCP Server ใน OpenMausBot
ได้ทำการเพิ่มลงใน `/Users/admin/.openmausbot/config.json` เรียบร้อยแล้ว:
```json
"onepassword": {
  "command": "/usr/bin/python3",
  "args": ["/Users/admin/.openmausbot-fleet/mcp-servers/onepassword-mcp/server.py"],
  "enabled": true,
  "env": {}
}
```

### 6.3 CLI Helper (`op-helper`)
สามารถเรียกใช้งานได้ทั้งเครื่องผ่าน symlink `/Users/admin/.local/bin/op-helper`:
- `op-helper status` — ตรวจสอบความพร้อมของระบบ
- `op-helper list` — ดูรายชื่อเว็บที่จำรหัสไว้
- `op-helper save --site <domain> -u <user> -p <pass> --bots all` — บันทึกรหัสผ่านใหม่
- `op-helper grant-all` — เปิดสิทธิ์ทุก Vault ให้กองเรือ
- `op-helper connect --token "ops_..."` — ผูก Service Account Token

---

## 7. Operational Workflow: วิธีการใช้งานจริงสำหรับ Master Bo

เมื่อพี่โบต้องการให้ระบบจำรหัสผ่าน พี่โบมี 3 ช่องทางง่ายๆ:

1. **บอกในแชทกับบอทตัวไหนก็ได้**:
   - พี่โบ: *"จำรหัสผ่านเว็บ dash.cloudflare.com ให้หน่อย user: bo@... pass: ... "*
   - บอทจะเรียก `save_site_login` บันทึกเข้า Sealed Store โดยอัตโนมัติ พร้อมตั้ง `bots: "all"`
   - หลังจากนั้น บอททุกตัวในบ้านจะใช้ล็อกอินเข้า Cloudflare ได้ทันทีผ่านคำสั่ง `fill_login`

2. **เชื่อมต่อ 1Password Service Account Token ครั้งเดียว**:
   - นำ Service Account Token (`ops_...`) มาใส่ผ่านคำสั่ง `op-helper connect --token ...` หรือให้บอทเรียก `connect_1password_to_omb`
   - รหัสผ่านทุกตัวใน 1Password Vault จะถูกซิงก์เข้าสู่ OpenMausBot โดยอัตโนมัติ และบอททุกตัวจะเข้าถึงได้ทันที

3. **ผ่านหน้าเว็บ OpenMausBot Settings**:
   - ไปที่ `http://100.83.0.1:8799` -> Settings -> Logins
   - กรอกเว็บไซต์และรหัสผ่าน แล้วเลือก Bots: "Every bot" (หรือบอทจะตั้งให้เป็น Default อยู่แล้ว)

---

## 8. Fact-Checking & Verification Audit

- [x] ตรวจสอบ `op` CLI บน MacLab: `/usr/local/bin/op` เวอร์ชัน `2.42.0` (exit 0)
- [x] ติดตั้งและตรวจสอบ `op` CLI บน GrokVM: `/usr/local/bin/op` เวอร์ชัน `2.42.0` (exit 0)
- [x] ทดสอบการเรียก `GET /api/logins` บน OpenMausBot: ตอบสนองถูกต้อง พบบัญชี Google ที่ตั้งค่า `bots: all`
- [x] ทดสอบการรัน `server.py` ผ่าน Stdio JSON-RPC 2.0: รองรับทั้ง 11 Tools สะอาด 100%
- [x] ทดสอบ CLI Helper `op-helper status`: ทำงานได้สมบูรณ์และแสดงผลชัดเจน
- [x] อัปเดต Global `config.json` ของ OpenMausBot: เพิ่ม `onepassword` เข้า `mcpServers` เรียบร้อย
