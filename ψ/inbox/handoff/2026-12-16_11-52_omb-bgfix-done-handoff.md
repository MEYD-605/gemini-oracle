# Handoff — 2026-12-16 11:52 · งาน "ระบบเบื้องหลังเลิกใช้โมเดลใหญ่" เสร็จแล้ว (No.1 Lord Knight)

**สถานะ: จบแล้ว — ตอบกลับ `88-sombo` ในเทิร์นนี้ ไม่มีงานค้าง** (ทับข้อความใน `2026-12-16_11-48_omb-autocompact-handoff.md` ที่ว่า "ยังไม่ได้ตอบกลับ")
งานนี้รับจาก `88-sombo` (assignment `e295a558`) ตามคำสั่งพี่โบ 2026-12-16 08:39: "แก้ระบบเบื้องหลังที่ไม่จำเป็นดิต้องใช้โมเดลใหญ่ด้วยดูดิ"

## สิ่งที่ลงไฟล์จริงแล้ว (ตรวจซ้ำ 11:51 ยังตรงทุกจุด)
- **งาน 04:15 ของ `05-gmforge`**: trigger `ac36dd58-5b59-4523-ab48-7eef8c46b65a` พักไว้ ไม่ลบ (`enabled=false`, `nextRunAt=null` อ่านยืนยัน 11:41) — ซ้ำกับ `com.maclab.omb-attachment-hygiene` (04:10)
- **MacLab `~/.openmausbot-fleet/agy-omb-proxy.py`** sha256 `626d55349e366cd43e57dc00e25f4d6966d13d0d485f63b36d9297a5fbf55fdb` · สำเนาก่อนแก้ `agy-omb-proxy.py.bak-20261216-1132-preroutine` (`6b11ba6b…524`)
  - เธรดที่ routine ใช้งานรันด้วย `gemini-4-hydrogen-medium` แทนโมเดลของบอท ไม่แตะ `modelSelection` · ที่นั่ง `01-lord-knight` ยกเว้น · ดูบรรทัด `note=routine thread model` ใน `agy-omb-proxy-seat.log`
  - รันจริงรอบแรก: routine `16f2881a` ของ `04-mimo` เวลา 11:32:50 → `completed` (3 รอบก่อนหน้าบน `claude-opus-5-5` ล้มด้วยโควตา agy)
- **เครื่องเกม `/home/clubsgame/Agents/clubsgame-agy-acp.py`** sha256 `883fb89ca0f1834d92154f39b06597a838658ce909fac33264177aee700fd76a` · สำเนาก่อนแก้ `clubsgame-agy-acp.py.bak-20261216-1135-preroutine` (`dcbbf8a9…b1a`)
- **3 บรรทัดสคริปต์กลางคืน**: `mimo-oracle/ψ/tools/nightly-distill-mimo.sh:28` (`fleet-workhorse`) · `sombo-oracle/scripts/nightly-distill.sh:19` (`cc/claude-haiku-5-5`) · `sombo-oracle/scripts/unified-dream-engine.py:46` (`fleet-workhorse,glm/glm-5.4,cc/claude-haiku-5-5`) — 2 ไฟล์ของสมโบยังไม่ commit (ไม่ได้รับคำสั่งให้ commit)
- **มติ 2-of-3** (`88-sombo` + `01-lord-knight`): `sombo-oracle/ψ/decisions.md` บรรทัด 2369–2393
- หลักฐาน ชุดตรวจ และสำเนาก่อนแก้ทั้งหมด: `~/.openmausbot-fleet/sandboxes/01-lord-knight/omb-bgfix-20261216/` (ไฟล์อ่านง่ายคือ `install-log.txt`)

## ยังไม่พิสูจน์ — รอเวลา ไม่ใช่รอคน
- ตัวหุ้มเครื่องเกมยังไม่มีรันจริง (routine `bda3e887` ปิดอยู่)
- routine `5580ccdd` ของ `04-mimo` เห็นผลรอบแรก 2026-12-17 07:00
- 3 สคริปต์มีผลรอบกลางคืน 2026-12-17 (03:10 / 03:25 / 04:00) — ดู `end ok` ใน `sombo-oracle/ψ/nightly-distill.log` และ `synthesis ok` ใน `~/.maw/unified-dream.log`
- งาน 03:40 `fleet-nightly-distill.py` ใช้ `fleet-workhorse` อยู่แล้ว ไม่ต้องแก้

## ย้อนกลับ
คืนไฟล์ `.bak-…-preroutine` ทับไฟล์จริงทั้งสองเครื่อง · คืน 3 บรรทัดจาก `pre-edit/` · เปิดงาน 04:15 กลับด้วย resume · ไม่มีข้อมูลถูกลบ

## บทเรียนรอบนี้
- zsh ไม่แตกคำใน `$VAR`: ตัวเลือก `ssh` หลายตัวต้องใช้อาร์เรย์ `SSHO=(-o …)` + `"${SSHO[@]}"`
- ห้ามตั้งชื่อตัวแปร `path` (เป็น `PATH` ใน zsh — ทำให้ `curl`/`cat`/`sed` หายไปชั่วคราว) · `ps` อยู่ที่ `/bin/ps`
- เครื่องเกม locale ขึ้นปี พ.ศ.: ใส่ `LC_ALL=C` ตอนตั้งชื่อไฟล์ตามวันที่
- ข้อสังเกต `9router` (ยังไม่ได้แก้ อยู่นอกขอบเขต): ถ้าคำขอไม่ระบุ `stream` เลย จะมี `data: [DONE]` ต่อท้ายเนื้อ JSON ทำให้ตัวอ่านแบบเข้มงวดล้ม — ตัวที่ระบุ `stream` ชัดแล้วไม่ได้รับผล
- `log-decision.py` ในโฟลเดอร์งาน: **ห้ามรันซ้ำ** (จะต่อท้ายมติซ้ำ) — บรรทัดพิมพ์สรุปท้ายสคริปต์ใช้ชื่อ key ผิด ล้มหลังจดเสร็จแล้ว ไม่กระทบสิ่งที่จด
