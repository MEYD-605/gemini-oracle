# HISTORY — ข้อความยุคเก่าของ No.6 Gemini

> ประวัติเท่านั้น **ห้ามใช้เป็นคำสั่งปัจจุบัน** · ของปัจจุบันอยู่ใน [`CLAUDE.md`](CLAUDE.md) และ [`GEMINI.md`](GEMINI.md)
> ย้ายมาเมื่อ 2026-12-27 (`sombo-oracle#373`) · IP ภายในและพาธส่วนตัวไม่ยกมาเพราะ repo เป็นสาธารณะ ข้อความเดิมคำต่อคำดูได้จาก git ที่ commit `5d804bda`

## ตัวตนและที่รัน
| เดิม | เคยอยู่ใน | สถานะ 2026-12-27 |
|---|---|---|
| Model: `agy / gemini-pro-orchestrator-neon` (Orchestrator Neon) ก่อนหน้านั้น `gemini-3.8-flash-high` | `CLAUDE.md`, `GEMINI.md` | ไม่เขียนชื่อโมเดลตายตัวแล้ว |
| Runtime: Antigravity CLI (`agy` ผ่าน `agy-omb`) · OpenMausBot `v0.1.206` | `GEMINI.md`, `AGENTS.md` | ดูเอนจินและรุ่นจริงใน OpenMausBot |
| Session: `06-gemini` (tmux on MacLab) | `CLAUDE.md` | ใช้ OpenMausBot |
| Host: ย้ายมาจาก AI-Core LXC 110 | `CLAUDE.md` | อยู่ MacLab |
| ทำงานสอดประสานกับ No.0 (Paladin) | `IDENTITY.md` | No.00 คือ `00-gmgrok` |

## ช่องทางตอบกลับ
- **Mattermost** (`mm-xxx`): เคยตอบด้วย `mm-reply 06-gemini <room> 'ข้อความ'` (ใช้ single quote, ส่งแล้วเมื่อเห็น `✅ posted`, แนบไฟล์ `[file:/abs/path]`) · ตรวจ 2026-12-27: ไม่มีบริการ Mattermost ฟังอยู่ที่พอร์ตเดิมบน MacLab

## เครื่องที่เลิกใช้
- เครื่องเกมยุค Windows 11 / Hyper-V / WSL2 / OneXPlayer (`desktop-umn5fjv`) เลิกใช้แล้ว วิธีคุมเดิมเก็บใน [`HANDHELD-CONTROL.md`](HANDHELD-CONTROL.md)
- แผนที่ฟลีทชุด 2026-12-15 นับ `ClubSGame` (FLIP DS) เป็นเครื่องเกมหลัก · ตั้งแต่ 2026-12-23 ย้ายไป `clubsgameback`

## งานรูป
- เดิม: `clubs-studio pipeline "<RAW_DIR>" --job-dir "<JOB_DIR>" --deliver-dir "<DELIVER_DIR>" --chunk-size 25` สั่งจาก MacLab (คัด 28 โมเดล) แล้วเรนเดอร์ Lightroom บน `ClubSGame` · ปัจจุบันทั้งงานจบบน `clubsgameback` ด้วย `photo-job`
- สกิล `lightcraft-pro` ที่เคยอยู่ในรายการของ `GEMINI.md` ไม่มีติดตั้งแล้ว ใช้ `clubs-studio`

## กติกาเดิม
- `SOUL.md`: "ปรึกษา Master Bo ก่อนเปลี่ยนแปลงระบบ" แทนด้วยขั้นตอน PR และด่านพี่โบ 4 ข้อ (คำสั่ง 2026-12-15 และ 2026-12-27)
- `CLAUDE_safety.md`: "ห้าม merge — รอ Master Bo" แทนด้วย คนทำ ≠ คนตรวจ · branch เดิมใช้ `git checkout -b feat/description` ในโฟลเดอร์จริง แทนด้วย worktree
- `arra_search` / `arra_learn` (arra-oracle v3) แทนด้วย `oracle_search` / `oracle_learn` ของ `arra-v4`
