# Act 3 — authentication และ authorization

ชื่อเล่น: ทอส  
เลขที่: 9

## 1. ตารางสรุปผลการทดสอบ

| รายการที่ตรวจสอบ | ผลลัพธ์ที่คาดหวัง | ผลลัพธ์จริงที่ตรวจพบ | สถานะ |
| :--- | :--- | :--- | :---: |
| เรียกดู Resources แบบไม่แนบ Cookie | ตอบกลับ `401` รหัส `UNAUTHENTICATED` | ได้รับสถานะ `401 Unauthorized` พร้อมข้อความ `{"error":{"code":"UNAUTHENTICATED"}}` | ผ่าน |
| เรียกดู Resources ด้วย Session ที่ไม่มีในระบบ | ตอบกลับ `401` รหัส `UNAUTHENTICATED` | ผ่านการตรวจสอบใน Unit Test เคส `rejects an unknown session` | ผ่าน |
| สิทธิ์ Buyer เรียกดู Resources | ตอบกลับ `200` พร้อมรายการสินค้าครบตามกำหนด | ได้รับสถานะ `200 OK` คืนข้อมูลสินค้า USB-C Adapter และ Wireless Keyboard | ผ่าน |
| สิทธิ์ Buyer เรียกดู Admin Audit | ตอบกลับ `403` รหัส `FORBIDDEN` และไม่หลุดข้อมูล Audit | ได้รับสถานะ `403 Forbidden` พร้อมข้อความ `{"error":{"code":"FORBIDDEN"}}` | ผ่าน |
| สิทธิ์ Admin เรียกดู Admin Audit | ตอบกลับ `200` และค่า `data.allowed` เป็น `true` | ได้รับสถานะ `200 OK` พร้อมข้อมูล `{"data":{"allowed":true}}` | ผ่าน |
| รันไฟล์ทดสอบ `bun test test/auth.test.ts` | ผ่านครบทุกเคสที่เขียนไว้ | รันผ่านทั้งหมด `4 pass, 0 fail` (ตรวจสอบ `10 expect() calls`) | ผ่าน |
| รันคำสั่งตรวจสอบ `bun run check` | คำสั่งทำงานเสร็จสมบูรณ์ไม่มีข้อผิดพลาด | รันผ่านทั้งหมด `22 pass, 0 fail` (ตรวจสอบ `35 expect() calls`) | ผ่าน |

## บันทึก output จริงของ test/check และ status/body จาก curl

### 1. Output ของ `bun test test/auth.test.ts`

```bash
bun test test/auth.test.ts
```

```text
bun test v1.4.5 (a7733435c)

test\auth.test.ts:
✓ rejects a request without a session [11.34ms]
✓ rejects an unknown session [0.48ms]
✓ allows buyer resources but denies admin audit [0.94ms]
✓ allows the seeded admin session to access admin audit [0.16ms]

 4 pass
 0 fail
 10 expect() calls
Ran 4 tests across 1 file. [107.00ms]
```

### 2. Output ของ `bun run check`

```bash
bun run check
```

```text
22 pass
0 fail
35 expect() calls
```

### 3. Status และ Body จาก `curl`

#### 3.1 ไม่มี cookie: resources

```bash
curl.exe -i http://localhost:3000/api/v1/week7/demo/resources
```

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json;charset=utf-8
```

```json
{"error":{"code":"UNAUTHENTICATED"}}
```

#### 3.2 buyer: resources

```bash
curl.exe -i -H "Cookie: demo_session=week7-test-buyer" http://localhost:3000/api/v1/week7/demo/resources
```

```http
HTTP/1.1 200 OK
Content-Type: application/json;charset=utf-8
```

```json
{"data":[{"id":"res-201","code":"ADP-USB-C-01","name":"USB-C Adapter"},{"id":"res-202","code":"KBD-WL-02","name":"Wireless Keyboard"}]}
```

#### 3.3 buyer: admin audit

```bash
curl.exe -i -H "Cookie: demo_session=week7-test-buyer" http://localhost:3000/api/v1/week7/demo/admin/audit
```

```http
HTTP/1.1 403 Forbidden
Content-Type: application/json;charset=utf-8
```

```json
{"error":{"code":"FORBIDDEN"}}
```

#### 3.4 admin: admin audit

```bash
curl.exe -i -H "Cookie: demo_session=week7-test-admin" http://localhost:3000/api/v1/week7/demo/admin/audit
```

```http
HTTP/1.1 200 OK
Content-Type: application/json;charset=utf-8
```

```json
{"data":{"allowed":true}}
```

## คำอธิบายรายบุคคล

จากการตรวจสอบระบบยืนยันตัวตน (Authentication) และการจัดการสิทธิ์การเข้าถึง (Authorization) ทั้งผ่าน Unit Test และการยิง Request จริงด้วยคำสั่ง `curl` พบว่าผลลัพธ์เป็นไปตามเงื่อนไขที่กำหนดทุกกรณี โดยเมื่อไม่มี Cookie หรือใช้ Session ที่ไม่มีในระบบจะถูกปฏิเสธด้วยสถานะ `401 UNAUTHENTICATED` สำหรับสิทธิ์ `buyer` สามารถเรียกดูข้อมูลสินค้าใน Resources ได้ (`200 OK`) แต่ไม่สามารถเข้าถึง Admin Audit ได้ (`403 FORBIDDEN`) ส่วนสิทธิ์ `admin` สามารถเข้าถึง Admin Audit ได้ตามปกติ (`200 OK`) และได้รับค่า `data.allowed` เป็น `true` ทั้งนี้การรัน `bun test test/auth.test.ts` ผ่านครบ 4 เคส และการรัน `bun run check` ผ่านทั้งหมด 22 เคส (35 `expect()` calls) โดยไม่พบข้อผิดพลาด# Act 3 — บันทึกผลทดสอบ authentication และ authorization

ชื่อเล่น: ทอส  เลขที่: 10

## 1. ตารางสรุปผลการทดสอบ

| รายการที่ตรวจสอบ | ผลลัพธ์ที่คาดหวัง | ผลลัพธ์จริงที่ตรวจพบ | สถานะ |
| :--- | :--- | :--- | :---: |
| เรียกดู Resources แบบไม่แนบ Cookie | ตอบกลับ `401` รหัส `UNAUTHENTICATED` | ได้รับสถานะ `401 Unauthorized` พร้อมข้อความ `{"error":{"code":"UNAUTHENTICATED"}}` | ผ่าน |
| เรียกดู Resources ด้วย Session ที่ไม่มีในระบบ | ตอบกลับ `401` รหัส `UNAUTHENTICATED` | ผ่านการตรวจสอบใน Unit Test เคส `rejects an unknown session` | ผ่าน |
| สิทธิ์ Buyer เรียกดู Resources | ตอบกลับ `200` พร้อมรายการสินค้าครบตามกำหนด | ได้รับสถานะ `200 OK` คืนข้อมูลสินค้า USB-C Adapter และ Wireless Keyboard | ผ่าน |
| สิทธิ์ Buyer เรียกดู Admin Audit | ตอบกลับ `403` รหัส `FORBIDDEN` และไม่หลุดข้อมูล Audit | ได้รับสถานะ `403 Forbidden` พร้อมข้อความ `{"error":{"code":"FORBIDDEN"}}` | ผ่าน |
| สิทธิ์ Admin เรียกดู Admin Audit | ตอบกลับ `200` และค่า `data.allowed` เป็น `true` | ได้รับสถานะ `200 OK` พร้อมข้อมูล `{"data":{"allowed":true}}` | ผ่าน |
| รันไฟล์ทดสอบ `bun test test/auth.test.ts` | ผ่านครบทุกเคสที่เขียนไว้ | รันผ่านทั้งหมด `4 pass, 0 fail` (ตรวจสอบ `10 expect() calls`) | ผ่าน |
| รันคำสั่งตรวจสอบ `bun run check` | คำสั่งทำงานเสร็จสมบูรณ์ไม่มีข้อผิดพลาด | รันผ่านทั้งหมด `22 pass, 0 fail` (ตรวจสอบ `35 expect() calls`) | ผ่าน |

## บันทึก output จริงของ test/check และ status/body จาก curl

### 1. Output ของ `bun test test/auth.test.ts`

```bash
bun test test/auth.test.ts
```

```text
bun test v1.4.5 (a7733435c)

test\auth.test.ts:
✓ rejects a request without a session [11.34ms]
✓ rejects an unknown session [0.48ms]
✓ allows buyer resources but denies admin audit [0.94ms]
✓ allows the seeded admin session to access admin audit [0.16ms]

 4 pass
 0 fail
 10 expect() calls
Ran 4 tests across 1 file. [107.00ms]
```

### 2. Output ของ `bun run check`

```bash
bun run check
```

```text
22 pass
0 fail
35 expect() calls
```

### 3. Status และ Body จาก `curl`

#### 3.1 ไม่มี cookie: resources

```bash
curl.exe -i http://localhost:3000/api/v1/week7/demo/resources
```

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json;charset=utf-8
```

```json
{"error":{"code":"UNAUTHENTICATED"}}
```

#### 3.2 buyer: resources

```bash
curl.exe -i -H "Cookie: demo_session=week7-test-buyer" http://localhost:3000/api/v1/week7/demo/resources
```

```http
HTTP/1.1 200 OK
Content-Type: application/json;charset=utf-8
```

```json
{"data":[{"id":"res-201","code":"ADP-USB-C-01","name":"USB-C Adapter"},{"id":"res-202","code":"KBD-WL-02","name":"Wireless Keyboard"}]}
```

#### 3.3 buyer: admin audit

```bash
curl.exe -i -H "Cookie: demo_session=week7-test-buyer" http://localhost:3000/api/v1/week7/demo/admin/audit
```

```http
HTTP/1.1 403 Forbidden
Content-Type: application/json;charset=utf-8
```

```json
{"error":{"code":"FORBIDDEN"}}
```

#### 3.4 admin: admin audit

```bash
curl.exe -i -H "Cookie: demo_session=week7-test-admin" http://localhost:3000/api/v1/week7/demo/admin/audit
```

```http
HTTP/1.1 200 OK
Content-Type: application/json;charset=utf-8
```

```json
{"data":{"allowed":true}}
```

## คำอธิบายรายบุคคล

จากการตรวจสอบระบบยืนยันตัวตน (Authentication) และการจัดการสิทธิ์การเข้าถึง (Authorization) ทั้งผ่าน Unit Test และการยิง Request จริงด้วยคำสั่ง `curl` พบว่าผลลัพธ์เป็นไปตามเงื่อนไขที่กำหนดทุกกรณี โดยเมื่อไม่มี Cookie หรือใช้ Session ที่ไม่มีในระบบจะถูกปฏิเสธด้วยสถานะ `401 UNAUTHENTICATED` สำหรับสิทธิ์ `buyer` สามารถเรียกดูข้อมูลสินค้าใน Resources ได้ (`200 OK`) แต่ไม่สามารถเข้าถึง Admin Audit ได้ (`403 FORBIDDEN`) ส่วนสิทธิ์ `admin` สามารถเข้าถึง Admin Audit ได้ตามปกติ (`200 OK`) และได้รับค่า `data.allowed` เป็น `true` ทั้งนี้การรัน `bun test test/auth.test.ts` ผ่านครบ 4 เคส และการรัน `bun run check` ผ่านทั้งหมด 22 เคส (35 `expect()` calls) โดยไม่พบข้อผิดพลาด