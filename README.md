# Webhook + WebSocket (Node.js)

โปรเจกต์ฝึกหัดจากเดือนสิงหาคม 2024: รับ webhook ทาง POST แล้วส่งต่อให้หน้าเว็บเห็นทันทีผ่าน WebSocket
**ไม่ได้ดูแลต่อแล้ว** ไม่มีการตรวจลายเซ็นหรือรหัสของผู้ส่ง ใครเรียกได้ก็ส่งข้อความได้ จึงใช้ในเครื่องตัวเองเท่านั้น

| ไฟล์ | หน้าที่ |
|---|---|
| `server.js` | รับ `POST /webhook` (พอร์ต 3000) และส่งต่อผ่าน WebSocket (พอร์ต 8081) |
| `index.html` | หน้าเว็บที่แสดงข้อความที่เข้ามา |

## วิธีรัน

ต้องมี Node.js 22

```bash
npm install
npm start        # หรือ npm run dev ให้เริ่มใหม่เองเมื่อแก้ไฟล์
```

1. เปิดไฟล์ `index.html` ในเบราว์เซอร์
2. ส่งข้อมูลทดสอบ

macOS / Linux / Git Bash:

```bash
curl -X POST -H "Content-Type: application/json" -d '{"event": "New Order", "message": "Order #12345"}' http://localhost:3000/webhook
```

Windows (PowerShell):

```powershell
Invoke-WebRequest -Uri "http://localhost:3000/webhook" -Method POST -ContentType "application/json" -Body '{"event": "New Order", "message": "Order #12345"}'
```

ข้อความจะขึ้นบนหน้าเว็บทันที เปลี่ยนพอร์ตได้ด้วย `PORT` และ `WS_PORT` (แล้วเปิดหน้าเว็บด้วย `index.html?port=<WS_PORT>`)
