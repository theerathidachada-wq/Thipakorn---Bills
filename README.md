[README.md](https://github.com/user-attachments/files/36447003/README.md)
# THIPAKORN BILL (TPK THIPAKORN) - คู่มือติดตั้งและอัปเดต

## ไฟล์ภายในแพ็กเกจ
- `index.html` : หน้าเว็บแอปหลัก (อัปโหลดขึ้น GitHub Pages)
- `Code.gs` : สคริปต์หลังบ้านสำหรับ Google Apps Script (เชื่อมต่อ Google Sheet ID: 1EunA8jay6edZwvElmXafIqlPkHCCo8f_NzpgllRWQq4)

## ขั้นตอนติดตั้งแบบย่อ
1. **Google Apps Script (`Code.gs`)**
   - เปิด Google Sheet `✅ TPK-BILL` > `Extensions` > `Apps Script`
   - วางโค้ดจาก `Code.gs` แล้วกด **Deploy > New deployment** (หรือ **Manage deployments > Edit > New version** เมื่ออัปเดต)
   - ตั้งค่า Execute as: `Me`, Who has access: `Anyone` แล้วคัดลอก Web App URL (`/exec`)
2. **อัปเดต `index.html` และขึ้น GitHub Pages**
   - นำ Web App URL (`/exec`) ไปใส่ในตัวแปร `DEFAULT_SCRIPT_URL` ใน `index.html`
   - อัปโหลด `index.html` ขึ้น GitHub Repository (Branch `main`, Root `/`) และเปิดใช้งาน `Settings > Pages`
3. **เข้าใช้งานครั้งแรก**
   - เข้าสู่ระบบ **ผู้สร้างระบบ (หลังบ้าน)** เพื่อเปลี่ยนรหัส PIN ส่วนตัวใหม่ (ห้ามใช้ 1234)
   - ให้พนักงานหน้าบ้านกด **แอดมินหน้าบ้าน (เข้าสู่ระบบ/ลงทะเบียน)** เพื่อสร้างบัญชีใช้งานเฉพาะงานหน้าบ้าน
