---
pattern: "Aftershoot My Style 1 + Lightroom Preset ต้นฉบับ (--mode aftershoot-ai): Tight-Burst WB + 5-Axis Tone (Variant A) + ClubSGame chunk-size 40 + v4 Roadmap"
date: 2026-12-15
source: "06-gemini · 440-frame Lightroom Catalog ground truth + 168-RAW v3 QA benchmark"
concepts: ["aftershoot", "lightroom", "clubs-lr", "color-grading", "my-style-1", "preset-tonchabab", "clubsgame", "v4-roadmap"]
---

# Aftershoot My Style 1 + Lightroom Preset ต้นฉบับ (`--mode aftershoot-ai`)

บันทึกสูตรแต่งสีอัตโนมัติใน [clubs_lr.py](file:///Users/admin/Code/github.com/MEYD-605/gemini-oracle/scripts/clubs-lr/clubs_lr.py) (`--mode aftershoot-ai`) ที่ผสานผลการพยากรณ์ Real-RAW จาก `Aftershoot My Style 1` เข้ากับ Lightroom Preset `ต้นฉบับ` (`8FEF5BDE3AB2EB2EA3712ED6A9120CE9`) และเรนเดอร์ผ่าน Headless Lightroom Classic บนเครื่อง `ClubSGame` (`flipds`)

---

## 1. ผลเทียบ Ground Truth (`Lightroom Catalog.lrcat`, `aug21`, `440` รูป)
- โมเดล `Aftershoot My Style 1` (5 ONNX บนไฟล์ RAW จริง: `crackthis0_v4`, `heregoes`, `nobrainer`, `cantdolol`, `friede`):
  - ทำนาย White Balance ห่างจากมือพี่โบเฉลี่ยเพียง **`+37K`** (`4841K` เทียบกับ `4804K`)
  - คุมทิศทาง `Exposure2012` รายใบสอดคล้องกัน (`r = 0.563`)
- ต้นเหตุที่ชุด `v2.1` มืดแบน: รอบก่อนตัดค่าพยากรณ์ 5 แกนของ Aftershoot ทิ้ง แล้วบังคับ `Exposure2012 = 0.00`, `Highlights2012 = -75`, `Whites2012 = -20`, `Shadows2012 = +13`

---

## 2. สูตรคณิตศาสตร์ `--mode aftershoot-ai` (Variant A)
1. **Tight-Burst Grouping**: จัดกลุ่มช็อตรัวต่อเนื่องเมื่อ `gap <= 35.0s`, `|Δas_shot_temp| <= 320.0K` (หรือค่า `WB_RGGBLevels` ใกล้กัน `|ln(rb_c / rb_p)| <= 0.08`) และสถานะ `flash_on` ตรงกัน
2. **Tight-Burst Smoothed WB**:
   - `Temperature = round(clamp(0.70 * burst_med_temp + 0.30 * frame_temp, 4450, 6200) / 10) * 10`
   - `Tint = round(clamp(0.70 * burst_med_tint + 0.30 * frame_tint, -8, 25))`
3. **EV & Face/Highlight Guard**:
   - `ev_base = 0.70 * raw_ev + 0.30 * burst_med_ev + 0.10` (เมื่อ `|raw_ev - burst_med_ev| <= 0.30`, นอกนั้น `raw_ev + 0.10`) และจำกัดช่วง `-0.45..+0.95`
   - กันชนแฟลชใกล้หน้า: `main_face_hot_pct >= 3.5%` ลด EV (`min(ev - 0.20, 0.10)`), ตั้ง `Whites2012 = 0`, และ `Highlights2012 <= -65`
   - กันชนหน้าสว่าง/ISO สูง: `face_luma >= 155` หรือ `face_p95 >= 212` จำกัด `EV <= 0.18`; `ISO >= 3200` จำกัด `EV <= 0.68`; `p95_l >= 235` บีบ `Highlights2012 <= -65`
4. **5-Axis Tone + Preset `ต้นฉบับ`** (คง `Medium Contrast` + `Adobe Color` + `ISO-Adaptive 4-Slider ACR Sharpness/NR`):
   - `Contrast2012`: `0..+5` (`round(clamp((contrast - 15) * 0.5, 0, 5))`)
   - `Highlights2012`: `-68..-40` (`round(clamp(highlights - 12, -68, -40))`)
   - `Shadows2012`: `+20..+48` (`round(clamp(shadows * 0.95, 20, 48))`)
   - `Whites2012`: `+5..+15` (`round(clamp(whites * 0.85, 5, 15))` ยกเว้นแฟลชร้อน `0`)
   - `Blacks2012`: `-15..-4` (`round(clamp(blacks * 0.85, -15, -4))`)

---

## 3. ตารางผลวัดจริง (`24` เฟรมตัวแทนจากงานชุด `168` รูป)

| ตัวชี้วัด | รอบก่อน `v2.1` | รอบใหม่ **`v3 Aftershoot AI`** | ชุดอ้างอิงเดิม (`No.4`) |
|---|---:|---:|---:|
| ความสว่างใบหน้า (`mean_face_L`) | `48.61` | **`59.72`** | `63.12` (หน้าหลุดสูงสุด `2.431%`) |
| ความสว่างเฉลี่ยทั้งภาพ (`mean_L`) | `35.19` | **`43.97`** | `49.40` |
| ความนิ่งข้ามซีน (`std_L` ยิ่งต่ำยิ่งนิ่ง) | `10.95` | **`9.70`** | `7.14` |
| รายละเอียดส่วนมืด/สูทดำ (`mean_p05_L`) | `1.80` | **`2.96`** | `2.34` |
| ความสว่างจุดขาว (`mean_p95_L`) | `74.02` | **`85.46`** | `92.09` |
| พื้นที่ไฮไลต์หลุด (`mean_wClip_pct`) | `0.106%` | **`0.233%`** | `0.618%` |
| นอยซ์สีในเงามืด (`dark_chroma_noise`) | `0.65` | **`0.66`** | `1.81` |

---

## 4. กฎปฏิบัติการบน `ClubSGame` (`flipds`) และข้อควรระวัง
- **ตรวจแรมก่อนเรนเดอร์**: ต้องมี RAM ว่าง `>= 14 GB` — หาก `srida-server` ว่างอยู่ (`is_processing=false`) แต่ถือแรม ~22 GB ให้พักคืนแรมก่อน (ห้ามสั่งหยุดขณะกำลังประมวลผล)
- **แบ่งชุดละ 40 รูป (`--chunk-size 40`)**: ผ่าน `168/168` ใน `511.7s` แบบ 0 error; การใช้ `--chunk-size 80` ขณะแรมว่างเหลือ ~6 GB ทำให้ Wine `Lightroom.exe` OOM
- **งานขาวดำ/งานศพ (`--event-profile funeral`)**: ปิดเนียนผิว (`skin = 0.0`) เพื่อคงผิวธรรมชาติและซับแซมปลิง `4:4:4` จาก Lightroom โดยตรง
- **Non-Destructive Rule**: ห้ามแตะไฟล์ `.ARW` ต้นฉบับ และเก็บผลผลิตลงโฟลเดอร์ใหม่เสมอไม่ทับชุดเดิม

---

## 5. แผนต่อยอดรอบหน้า (`v4 Improvement Roadmap`)
1. **Neutral-Patch WB Trim**: ลดอาการติดอุ่นเล็กน้อยในศาลาไม้เมื่อ `white_rb > 18` (`-100..-150K`) และ `white_gm > 6` (`Tint -2..-3`)
2. **Closed-Loop Face-Luma Equalization**: ดึงเฟรมหน้ามืด (`face_L < 55`) เพิ่ม `+0.10..+0.20 EV` คู่กับ `Shadows2012 +4..+8` เพื่อขยับ `mean_face_L` จาก `59.72` สู่ `62–64` และกด `std_L` จาก `9.70` ให้ต่ำกว่า `8.0`
3. **Auto Pre-Flight RAM & Chunk Guard**: ปรับค่าเริ่มต้น `--chunk-size` ใน `clubs_lr.py` จาก `80` เป็น `40` พร้อมตรวจ RAM ว่างบน `ClubSGame` อัตโนมัติก่อนเริ่มคิวเรนเดอร์
