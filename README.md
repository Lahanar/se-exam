# ระบบค้นหาข้อสอบ — Software Engineering

หน้าเว็บสำหรับให้นักศึกษาค้นหาข้อมูลโจทย์ข้อสอบโดยใช้รหัสนักศึกษา

## วิธีใช้งาน (สำหรับนักศึกษา)

1. เปิดหน้าเว็บ
2. กรอกรหัสนักศึกษา เช่น `660610739`
3. กด **ค้นหา** หรือ Enter
4. ระบบจะแสดง รหัสข้อสอบ, ชื่อระบบที่ได้รับมอบหมาย, ข้อจำกัด และลิงก์ไฟล์ข้อสอบ

## วิธี deploy บน GitHub Pages

1. สร้าง repository ใหม่บน GitHub
2. อัปโหลดไฟล์ทั้งสองนี้เข้า repo:
   - `index.html`
   - `dimension-a-b.csv`
3. ไปที่ **Settings → Pages**
4. ตั้ง Source เป็น **main branch / root**
5. กด Save — ได้ URL สาธารณะทันที เช่น `https://username.github.io/repo-name/`

## ไฟล์ในโปรเจค

| ไฟล์ | คำอธิบาย |
|------|----------|
| `index.html` | หน้าเว็บหลัก (ไม่ต้องพึ่ง server หรือ framework ใดๆ) |
| `dimension-a-b.csv` | ข้อมูลนักศึกษา (คอลัมน์: no, sec, studentcode, name, A, B) |

## การแก้ไขข้อมูล

- **เพิ่ม/แก้นักศึกษา**: แก้ไขที่ไฟล์ `dimension-a-b.csv`
- **เพิ่มระบบใหม่**: แก้ `SYSTEM_MAP` ใน `index.html`
- **เปลี่ยนข้อจำกัด**: แก้ `CONSTRAINT_MAP` ใน `index.html`
