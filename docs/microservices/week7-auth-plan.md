# แผนทดสอบการยืนยันตัวตน (Week 7 Authentication Plan)

> **สถานะ:** PROPOSED — ใช้สำหรับ local teaching fixture เท่านั้น

## ภาพรวมผลลัพธ์ที่คาดหวังจากการเรียกใช้งาน

ตารางด้านล่างสรุปพฤติกรรมที่คาดไว้ของแต่ละ endpoint เมื่อส่งคำขอด้วยสถานะ session และบทบาท (role) ที่แตกต่างกัน:

| เส้นทาง (Endpoint) | Session / Cookie | บทบาทผู้ใช้ | HTTP Status | โครงสร้าง Response ที่คาดหวัง | สิ่งที่ไม่ควรส่งกลับ | คำอธิบายเพิ่มเติม |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| `GET /api/v1/week7/demo/resources` | ไม่มี cookie | - | `401` | `{"error":{"code":"UNAUTHENTICATED"}}` | รายการสินค้า | ยังไม่ได้ยืนยันตัวตน |
| `GET /api/v1/week7/demo/resources` | `unknown` | - | `401` | `{"error":{"code":"UNAUTHENTICATED"}}` | รายการสินค้า | ไม่มี session นี้ในระบบ |
| `GET /api/v1/week7/demo/resources` | `week7-test-buyer` | `buyer-01` (`buyer`) | `200` | `{"data":[{"id":"res-201","code":"ADP-USB-C-01","name":"USB-C Adapter"},{"id":"res-202","code":"KBD-WL-02","name":"Wireless Keyboard"}]}` | ข้อมูล admin audit | ยืนยันตัวตนสำเร็จ และ `buyer` มีสิทธิ์เข้าถึงรายการสินค้า |
| `GET /api/v1/week7/demo/resources` | `week7-test-admin` | `admin-01` (`admin`) | `200` | `{"data":[{"id":"res-201","code":"ADP-USB-C-01","name":"USB-C Adapter"},{"id":"res-202","code":"KBD-WL-02","name":"Wireless Keyboard"}]}` | ข้อมูล admin audit จาก endpoint นี้ | ยืนยันตัวตนสำเร็จ และมีสิทธิ์อ่านรายการสินค้า |
| `GET /api/v1/week7/demo/admin/audit` | ไม่มี cookie | - | `401` | `{"error":{"code":"UNAUTHENTICATED"}}` | ข้อมูล admin audit | ยังไม่ได้ยืนยันตัวตน |
| `GET /api/v1/week7/demo/admin/audit` | `unknown` | - | `401` | `{"error":{"code":"UNAUTHENTICATED"}}` | ข้อมูล admin audit | ไม่พบ session ที่ระบุ |
| `GET /api/v1/week7/demo/admin/audit` | `week7-test-buyer` | `buyer-01` (`buyer`) | `403` | `{"error":{"code":"FORBIDDEN"}}` | ข้อมูล admin audit | ผ่านการยืนยันตัวตนแล้ว แต่ `buyer` ไม่มีสิทธิ์ใช้งานส่วนนี้ |
| `GET /api/v1/week7/demo/admin/audit` | `week7-test-admin` | `admin-01` (`admin`) | `200` | `{"data":{"allowed":true}}` | ข้อมูลอื่นนอกขอบเขต | ระบุตัวตนถูกต้องและมีสิทธิ์ระดับ `admin` |
```[cite: 2]