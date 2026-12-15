# 🧭 ψ/HOME.md — Psi Brain Navigation Hub (No.6 Gemini · Research Specialist & Co-Caretaker (P'Nat Hub))

> **Seat**: `06-gemini` (`gemini-oracle`) · **Pillar**: `RESEARCH/AGY` · **House**: MacLab HQ (`100.83.0.1`)  
> **บทบาท**: Deep Research, Photo Engine & Co-Caretaker ของ `PNAT-ORACLE-MASTER-HUB.md` (`108` PDFs + `45` Repos)  
> **Home vs School Boundary (Bo Ruling 2026-09-03)**: ข้อมูล/โค้ด/หนังสือสายโรงเรียนพี่นัททั้งหมดแยกเก็บเพื่อศึกษาใน `ψ/learn/` และ `ψ/memory/` เท่านั้น ห้ามนำไปทับระบบแกนหลักของบ้านโดยไม่ผ่านการตัดสินใจของพี่โบ

---

## 🗂️ โครงสร้าง 6 เสาหลัก + Active Workspace (`ψ/`)

| เสา (`Pillar`) | พาธจริง | บทบาทหน้าที่ (Oracle Standard) |
|---|---|---|
| **1. Inbox & Focus** | `ψ/focus.md`, `ψ/inbox/`, `ψ/outbox/` | สถานะสดของที่นั่ง, handoff ล่าสุด, และงานประสานงานข้ามที่นั่ง |
| **2. Memory** | `ψ/memory/` | สมองระยะยาวแบ่งชั้นตามระบบ Oracle: |
| ├─ Resonance | `ψ/memory/resonance/` | ตัวตน, หลักการ และหมุดหมายสำคัญ |
| ├─ Learnings | `ψ/memory/learnings/` | การ์ดบทเรียนจาก `/learn` และงานจริง (`YAML frontmatter` + สรุป) |
| ├─ Retrospectives | `ψ/memory/retrospectives/` | บันทึกทบทวนบทเรียนท้ายเซสชันจาก `/rrr` สำหรับ `/distill` |
| ├─ Traces | `ψ/memory/traces/` | บันทึกการสืบค้น (`/trace`) เพื่อไม่ให้ค้นซ้ำ |
| └─ Slugs Registry | `ψ/memory/slugs.yaml` | ทะเบียน `/learn [slug]` ของที่นั่งนี้ (`origin` & `.origins`) |
| **3. Learn** | `ψ/learn/` | คลังศึกษาโค้ด, เอกสารวิจัย และ `origin` symlinks |
| **4. Writing & Research** | `ψ/writing/`, `ψ/research/`, `ψ/plans/`, `ψ/drafts/` | เอกสารออกแบบ, แผนงาน, และร่างข้อความ |
| **5. Lab & Data** | `ψ/lab/`, `ψ/data/`, `ψ/tools/` | พื้นที่ทดลอง, ข้อมูลอ้างอิง, และสคริปต์เฉพาะทาง |
| **6. Archive & Active** | `ψ/archive/`, `ψ/active/` | งานเก่าที่ปิดแล้ว (Nothing is Deleted) และบริบทชั่วคราว |

## 🎓 คลังวิชาสายพี่นัท (Co-Caretaker ร่วมกับ `88-sombo`)
- **ศูนย์บัญชาการหลัก**: [`PNAT-ORACLE-MASTER-HUB.md`](learn/PNAT-ORACLE-MASTER-HUB.md)
- **คลังหนังสือ 108 เล่ม (`17,464` หน้า)**: [`pnat-books/`](learn/pnat-books/) · [`pnat-drive-pdfs/`](learn/pnat-drive-pdfs/)
- **ซอร์สโค้ด `.zip` 33 ชุด**: [`pnat-zips/ZIPS-MASTER-PLAYBOOK.md`](learn/pnat-zips/ZIPS-MASTER-PLAYBOOK.md)
- **โมเดลเสียงไทย ANE 24+4 ตัว**: [`pnat-models/MODELS-CATALOG.md`](learn/pnat-models/MODELS-CATALOG.md)

---

## 🧭 ท่อความจำกลางทั้ง 3 บ้าน (Live Oracle Tubes @ MacLab `100.83.0.1`)

| ท่อความจำ | ที่ตั้ง (`MacLab` HQ) | หน้าที่หลัก |
|---|---|---|
| **`arra-v4`** | `http://100.83.0.1:3939/mcp/default` | Canonical Knowledge Base (`oracle_learn` / `oracle_search`) |
| **`HAOS Arra-Memory`** | `http://100.83.0.1:8099/mcp` | Shared Team Recall & Cross-house `send_to_oracle` (`3` บ้าน) |
| **`Relic5`** | `http://100.83.0.1:8795` | ค้นประวัติ `.jsonl`, OpenMausBot & `AGY` transcripts ครบ 3 บ้าน |
| **`Structor`** | `http://100.83.0.1:8091` | Session Timeline & Work Ledger ศูนย์กลาง `MacLab` |
