# รายงานผลการทดสอบ Act 3: Authentication & Authorization

**ชื่อเล่น:** ทอส  
**เลขที่:** 10

---

## 1. ภาพรวมผลการทดสอบทั้งหมด

| เคสที่ทดสอบ | สิ่งที่คาดว่าจะได้ | ผลลัพธ์จริงที่พบ | ผลการตรวจ |
| :--- | :--- | :--- | :---: |
| เรียก `/resources` แบบไม่ส่ง Cookie | สถานะ `401` (`UNAUTHENTICATED`) | `HTTP/1.1 401 Unauthorized` — `{"error":{"code":"UNAUTHENTICATED"}}` | ผ่าน |
| เรียก `/resources` ด้วย Session ที่ไม่มีอยู่จริง | สถานะ `401` (`UNAUTHENTICATED`) | ผ่านเคส `rejects an unknown session` ใน Unit Test | ผ่าน |
| สิทธิ์ `buyer` เรียก `/resources` | สถานะ `200` พร้อมรายการสินค้า | `HTTP/1.1 200 OK` — คืนข้อมูล USB-C Adapter และ Wireless Keyboard | ผ่าน |
| สิทธิ์ `buyer` เรียก `/admin/audit` | สถานะ `403` (`FORBIDDEN`) และไม่คืนข้อมูล Audit | `HTTP/1.1 403 Forbidden` — `{"error":{"code":"FORBIDDEN"}}` | ผ่าน |
| สิทธิ์ `admin` เรียก `/admin/audit` | สถานะ `200` และ `data.allowed` เป็น `true` | `HTTP/1.1 200 OK` — `{"data":{"allowed":true}}` | ผ่าน |
| ทดสอบไฟล์ `test/auth.test.ts` | ผ่านครบทุกเคส | `4 pass, 0 fail, 10 expect() calls` | ผ่าน |
| ตรวจโปรเจกต์ด้วย `bun run check` | รันผ่านทั้งหมดโดยไม่มี Error | `22 pass, 0 fail, 35 expect() calls` | ผ่าน |

---

## 2. หลักฐานการรัน Unit Test และ Check

### การรันเฉพาะไฟล์ Auth Test
```bash
bun test test/auth.test.ts

bun test v1.4.5 (a7733435c)

test\auth.test.ts:
✓ rejects a request without a session [11.34ms]
✓ rejects an unknown session [0.48ms]
✓ allows buyer resources but denies admin audit [0.94ms]
✓ allows the seeded admin session to access admin audit [0.16ms]

 4 pass
 0 fail
 10 expect() calls
Ran 4 tests across 1 file. [189.00