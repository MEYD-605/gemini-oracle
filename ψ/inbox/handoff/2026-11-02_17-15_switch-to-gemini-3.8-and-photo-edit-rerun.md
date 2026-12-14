# Handoff: Switch to `ag/gemini-3.8-flash-high[1m]` & Photo Edit Rerun (`2026-11-02 17:15`)

**Date**: 2026-11-02 17:15 +07 · **Why restart**: Master Bo ordered in Mattermost DM (`c4jthja65pyf3q5jifboyhyjzo`): *"เดี๋ยวมึง/forward แล้วเปลี่ยนโมเดลเป็น Gemini 3.8 แล้วมึงมาทำใหม่ดิ"*.
**Model**: `ag/gemini-3.8-flash-high[1m]` (via 9router).

## FIRST THING ON RETURN (SOMBO RETURN PROTOCOL)
1. Read this handoff and `~/.claude/channels/discord-sombo/progress/statusline.json` (confirm `model.id` is `ag/gemini-3.8-flash-high[1m]`).
2. Send Bo ONE complete return report in Mattermost DM (`chat_id=mm-zxbf5ks4gbrf7jz4zzaqk97pfy`):
   - First line: `✅ พร้อมทำงาน · รับ handoff 2026-11-02_17-15_switch-to-gemini-3.8-and-photo-edit-rerun.md แล้ว`
   - SELF-CHECK line (`progress/mm_<ts>.json` non-null `msg` + `scripts/fleet-drift-check.py` summary)
   - DEV STATUS block (`model` = `ag/gemini-3.8-flash-high[1m]`, `effort`, `fallback`, `context %`, `cost`, `CLI version`, `MCP servers`, `9router`, `git status`)
   - (1) กลับมาแล้วหลังสลับโมเดลเป็น `ag/gemini-3.8-flash-high[1m]` ตามคำสั่งพี่โบ
   - (2) งานที่ทำไว้ล่าสุด:
     * ล็อคพรีเซ็ตหลักเป็น **`Bo 02 Original Base (Tonchabab)`** จาก `~/Pictures/LightCraft Library/presets.json` (บันทึกสำเนาไว้ที่ `/Volumes/Club S/bo_02_tonchabab.json`)
     * Re-cull งานรับปริญญา 10 ช็อตพระเอกตามลำดับเรื่องราว (Storytelling) ปราศจากสิ่งกีดขวาง/รั้ว/คนเดินตัดหน้า
     * เกลี่ยแสงและ White Balance รายใบ: ยกหน้ามืดในร่มไม้ (+0.2..+0.5 EV จน `face_L: 65..70`), ล็อค Highlights -60, สกินโทนละมุนผ่านเกณฑ์ Gemini ทุกใบ
     * เรนเดอร์ตัวอย่างและส่งให้พี่โบตรวจแล้ว
   - (3) งานที่เริ่มทำทันที:
     * รันงานรับปริญญา (343 รูป, ใช้ 233 รูป) และงานถ่ายแบบน้องผู้หญิง (358 รูป, ใช้ 268 รูป) ต่อเนื่องด้วยสูตร `Tonchabab` + ปรับ Exposure/WB รายใบ
   - (4) ยืนยัน No.1 ผ่าน MQTT: `send_to_oracle(name="01-lord-knight", room="main", text="[maclab:88-sombo] sombo respawned on ag/gemini-3.8-flash-high[1m]")`.

## CRITICAL PHOTO RULES LEARNED & LOCKED
1. **Base Preset**: ใช้ **`Bo 02 Original Base (Tonchabab)`** เท่านั้น (ห้ามเรนเดอร์ raw ดิบๆ ที่ไม่มี curve และ color mixer)
2. **Bo's Rule**: ปรับเฉพาะ **Exposure** (เกลี่ยหน้ามืด/สว่าง) และ **Temp/WB** รายใบ. ล็อค Highlights -60 ห้ามแตะ HSL/Curves อื่น
3. **Cull Selection**: เลือกภาพที่เล่าเรื่องตามลำดับจริง ห้ามมีสิ่งกีดขวาง (รั้ว/กรวย/คนบัง) และตาต้องเปิดยิ้มสดใส
4. **Storage**: ทำงานและบันทึกไฟล์ทั้งหมดบน `/Volumes/Club S/` เท่านั้น
