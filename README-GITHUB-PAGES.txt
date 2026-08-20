วิธีติดตั้งบน GitHub Pages
=====================

⚠️ สาเหตุที่เจอ 404 ตอนแรก
-----------------------------
GitHub Pages รองรับเฉพาะไฟล์ static (HTML/CSS/JS/รูปภาพ) เท่านั้น
มันไม่รัน PHP และไม่มีฐานข้อมูล MySQL ให้เชื่อมต่อ

เว็บเวอร์ชันเดิมใช้ไฟล์ "index.php" เป็นหน้าแรก แต่ GitHub Pages จะมองหา
ไฟล์ "index.html" ที่ root ของ repo เท่านั้น พอไม่เจอ index.html
มันเลยขึ้น 404 "File not found"

สิ่งที่ทำในเวอร์ชันนี้
-----------------------------
- แปลง index.php -> index.html (ตัดโค้ด PHP ที่เชื่อมฐานข้อมูล/เช็คล็อกอินออก)
- แปลง clanguage.php -> clanguage.html (ตัด requireLogin() ออก เพราะ static
  hosting ไม่มีระบบสมาชิกให้เช็ค เลยเปิดดูได้เลยทุกคน)
- เอาปุ่ม "เข้าสู่ระบบ" / "สมัครสมาชิก" ออกจากเมนู เพราะ login.php,
  register.php, logout.php, config.php และ database.sql ใช้งานบน
  GitHub Pages ไม่ได้ (ต้องมี PHP + MySQL รันอยู่จริง)
- ฟีเจอร์อื่นทั้งหมด (โชว์ตัวละคร/เนื้อเรื่อง/อาวุธ/แผนที่ + หน้ารายละเอียด)
  ทำงานเหมือนเดิมทุกอย่าง เพราะเป็น JavaScript ล้วนอยู่แล้ว ไม่ได้พึ่ง PHP

ขั้นตอนติดตั้ง
=====================
1. สร้าง repository ใหม่บน GitHub (หรือใช้ของเดิม)

2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ไปไว้ที่ "root" ของ repo
   (index.html ต้องอยู่ตำแหน่งบนสุด ไม่ใช่ในโฟลเดอร์ย่อย เว้นแต่จะตั้งค่า
   Pages ให้ชี้ไปโฟลเดอร์นั้น)

3. เข้า Settings -> Pages
   - Source: เลือก "Deploy from a branch"
   - Branch: เลือก branch ที่อัปโหลดไฟล์ไว้ (เช่น main) และเลือกโฟลเดอร์ "/ (root)"
   - กด Save

4. รอสัก 1-2 นาที แล้วเข้าลิงก์ที่ GitHub Pages ให้มา เช่น
   https://username.github.io/repo-name/

หมายเหตุ
=====================
- ถ้าต้องการฟีเจอร์ล็อกอิน/สมัครสมาชิก/ฐานข้อมูลแบบเดิมจริงๆ ต้องใช้โฮสต์ที่รัน
  PHP + MySQL ได้ (เช่น InfinityFree, 000webhost, Hostinger หรือ VPS) —
  GitHub Pages ทำไม่ได้ไม่ว่ากรณีใดก็ตาม
- ไฟล์ config.php, database.sql, login.php, register.php, logout.php ถูก
  ตัดออกจากเวอร์ชันนี้เพราะใช้งานบน GitHub Pages ไม่ได้
