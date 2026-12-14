---
pattern: "Learned OpenMausBot Multi-Server & Remote Teammates: Independent OMB servers link bots across Tailscale via bak_ Bot API keys and environment tabs (+)"
date: 2026-12-14
source: learn: milind-soni/OpenMausBot
concepts: ["learn", "codebase", "openmausbot", "remote-teammates", "bot-api", "multi-server", "clubsgame"]
---

# Learned OpenMausBot Multi-Server & Remote Teammates (`0.1.206`)

1. **แยกเซิร์ฟเวอร์อิสระแล้วผูกผ่าน `เพื่อนร่วมทีมบนเซิร์ฟเวอร์อื่น` (`Teammates on other servers`)**: แต่ละเครื่องรัน OpenMausBot Server ของตัวเอง (บอทอยู่กับเอนจิน `pi` / `agy` / เบราว์เซอร์บนเครื่องนั้นตรงๆ ไม่ต้องเขียน SSH wrapper หลอก) แล้วเปิด **Bot API** (`bak_...`) เพื่อแอดเข้า `remote-teammates.json` ของอีกเครื่อง ทำให้สั่งงานข้ามเครื่องได้ปกติและเครื่องไม่ล่มตามกัน
2. **Tailscale HTTP ใช้ได้ทันที + รวมหน้าจอเดียวด้วยแท็บด้านบน (`＋`)**: ระบบอนุญาต `http://100.x.y.z:8799` บน Tailscale/LAN โดยตรง และในแอป OpenMausBot กดปุ่ม `＋` ด้านบน (`Connect to a server`) เพื่อเปิดแท็บดูทั้ง `MacLab`, `ClubsGame`, `Clubsmini` ในหน้าต่างเดียวได้
3. **ขอบเขตที่ต้องรู้ของ Remote Teammates**: ส่งงานและถามคำปรึกษาแบบ 1:1 ข้ามเซิร์ฟเวอร์ได้ (รอคำตอบสดได้สูงสุด 300 วินาที ต่อเธรดเดิมได้) แต่บอทต่างเซิร์ฟเวอร์จะเข้าห้องแชตรวม (`Rooms`) ข้ามเครื่องไม่ได้ และไม่แชร์โฟลเดอร์ไฟล์อัตโนมัติ (ในบ้านเรามีท่อความจำกลางและ MQTT เชื่อมเสริมอยู่แล้ว)
