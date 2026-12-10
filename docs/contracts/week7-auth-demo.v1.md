# ข้อกำหนดการทำงานระบบยืนยันตัวตน (Week 7 Authentication Demo Contract)

> **สถานะเอกสาร:** PROPOSED — สำหรับใช้งานเป็น local teaching fixture เท่านั้น

---

##  `GET /api/v1/week7/demo/resources`

**ข้อกำหนดการเข้าถึง:** ผู้เรียกใช้งานจำเป็นต้องแนบ session ที่ลงทะเบียนไว้ในระบบ (รองรับทั้งระดับ `buyer` และ `admin`)

| ค่า Cookie / Session | ข้อมูลผู้ใช้ (Role) | HTTP Status | รูปแบบ Response ที่กำหนด | ข้อมูลที่ห้ามเปิดเผย |
| :--- | :--- | :---: | :--- | :--- |
| ไม่มีการแนบ cookie | - | `401` | `{"error":{"code":"UNAUTHENTICATED"}}` | รายการสินค้า |
| `demo_session=unknown` | - | `401` | `{"error":{"code":"UNAUTHENTICATED"}}` | รายการสินค้า |
| `demo_session=week7-test-buyer` | `buyer-01` (`buyer`) | `200` | `{"data":[{"id":"res-201","code":"ADP-USB-C-01","name":"USB-C Adapter"},{"id":"res-202","code":"KBD-WL-02","name":"Wireless Keyboard"}]}` | ข้อมูล admin audit |
| `demo_session=week7-test-admin` | `admin-01` (`admin`) | `200` | `{"data":[{"id":"res-201","code":"ADP-USB-C-01","name":"USB-C Adapter"},{"id":"res-202","code":"KBD-WL-02","name":"Wireless Keyboard"}]}` | ข้อมูล admin audit จาก endpoint นี้ |

---

##  `GET /api/v1/week7/demo/admin/audit`

**ข้อกำหนดการเข้าถึง:** ผู้เรียกใช้งานต้องมี session ที่ระบบรู้จัก และต้องมีสิทธิ์อยู่ในบทบาท `admin` เท่านั้น

| ค่า Cookie / Session | ข้อมูลผู้ใช้ (Role) | HTTP Status | รูปแบบ Response ที่กำหนด | ข้อมูลที่ห้ามเปิดเผย |
| :--- | :--- | :---: | :--- | :--- |
| ไม่มีการแนบ cookie | - | `401` | `{"error":{"code":"UNAUTHENTICATED"}}` | ข้อมูล admin audit |
| `demo_session=unknown` | - | `401` | `{"error":{"code":"UNAUTHENTICATED"}}` | ข้อมูล admin audit |
| `demo_session=week7-test-buyer` | `buyer-01` (`buyer`) | `403` | `{"error":{"code":"FORBIDDEN"}}` | ข้อมูล admin audit |
| `demo_session=week7-test-admin` | `admin-01` (`admin`) | `200` | `{"data":{"allowed":true}}` | ข้อมูลอื่นที่อยู่นอกขอบเขต |
```[cite: 3]