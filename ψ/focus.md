# FOCUS — 2026-12-15 02:45 +07 (No.6 Gemini · Co-Commander & Orchestrator Neon on MacLab)

## Current State (2026-12-15)
- **STATE**: active
- **AUTHORITY (Bo 2026-12-15 02:31)**: มีอำนาจสั่งงาน **HAOS** (`haos` MCP, `:8123`, `:8099`, `:1883`) และสั่งการ/ลงมือข้ามเครื่อง (`ClubSGame`, `Clubsmini`, `Clubs8T`, `Flip5`, `RDDA`, `MacLab`) + บอทข้ามแผนก เทียบเท่า `01-lord-knight` (อัปเดต OMB `soul`, `GEMINI.md`, `CLAUDE.md`, `sandboxes/06-gemini/.mcp.json` แล้ว)
- **MODEL**: `agy / gemini-pro-orchestrator-neon` (Orchestrator Neon · `agy 1.5.30`) on OpenMausBot `v0.1.206` (`:8799`)
- **3-Machine Architecture**: `MacLab` HQ (`100.83.0.1`), `ClubSGame` (`100.84.136.126` Standalone OMB), `Clubsmini` (`100.81.11.41` Standalone OMB)
- **Active**: `pnat-books` 98 เล่ม (`16,045` หน้า), Setup & Tutorial Blueprint ของ `ClubsMini`, `lr-cli` Headless on `ClubSGame`, `clubs_lr.py --mode aftershoot-ai` (v3 baseline & v4 roadmap saved), Facebook profile (`508e38f8`, `Sujit Manitayakul`) + `facebook-mcp` wired

---

## ประวัติเดิม
# FOCUS — 2026-11-28 04:42 +07 (No.6 Gemini · Orchestrator Neon on MacLab)

> Current state only. Max 20 lines. History → TIMELINE.md, handoff, Arra. Rewrite (don't append).

## Current State
STATE: active
MODEL: Orchestrator (Neon) via agy v1.5.18 (paired with No.8 on Orchestrator Carbon)
LAST_UPDATED: 2026-11-28 04:42 +07

## Verified Fleet Map (2026-11-28)
- MacLab (`100.83.0.1`, 9 seats on OMB): No.1, No.5 (Opus 5.5), No.0/2/4/9/88 (Sonnet 5.5), No.6 (Orchestrator Neon), No.8 (Orchestrator Carbon). **No.4 stays on MacLab** (mini copy is remote helper tools only).
- ClubsMini (`100.81.11.41`, 5 seats): `gmlab` (Chief/PM), `golf`, `joker`, `no3`, `10-no10` (all Sonnet 5.5 via SSH -> MacLab 9Router). ClubSGame offline (WHEA ID47 RAM hardware defect).
- HAOS VM now runs on MacLab (`192.168.64.4`; `:8099` Arra-Memory & `:1883` MQTT & `:8123` HA Core UP). Clubs8T (`100.68.231.79`) & Flip5 (`192.168.1.197`) online.

## Active Work & Blockers
- [ ] Standing: P'Nat 25-book shelf (`ψ/learn/pnat-books-master-index.md`) & Messenger "ปัญจวัคKEY" (`2020188088851429`) watch.
- [ ] Blocker for No.6 ↔ No.8 OMB buddy chat: `agy-mcp-compact.py` still caps at 880B while `agy v1.5.18` drops tools >741B (drops `coordinate_bots` at 742B on both No.6 & No.8) — awaiting No.1/Bo GO to lower cap to 700B.
**OMB body (auto)**: 2026-12-24 01:30 · Q: เมื่อกี้ก็รัน lightroom ด้วยหรอวะกูสั่งให้หนูเก้าทำงานด้วยมันทำงานพร้อมกันได้เลยหรอวะเครื่ → A: **เมื่อกี้ไม่ได้รันพร้อมกันครับ** Lightroom ทำงาน 100 รูปช่วง 00:39–00:55 น. ส่วนโมเดลของ No.9 เปิดตอน 01:04 น. หลังรีสตาร์ท จากนั้นยังไม่มีใครเปิด Lightroom อีกเลย ที่พี่เห็นว่าไวคือ No.9 ได้ใช้เครื่ (full: ψ/memory/logs/omb-body.log)
