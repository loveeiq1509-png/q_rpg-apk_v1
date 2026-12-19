วิธีสร้าง APK ไม่มีลายน้ำด้วยมือถือ (ฟรี 100% ผ่าน GitHub Actions)

1. แตกไฟล์ ZIP นี้ หรืออัปโหลดไฟล์ทั้งหมดขึ้น Repository ใหม่บน GitHub (https://github.com/new)
   - ตั้งชื่อ Repo เช่น qrpg-online-apk
   - เลือกเป็น Private หรือ Public ก็ได้
   - ใช้ปุ่ม "Add file" -> "Upload files" อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (รวมโฟลเดอร์ .github)
2. กดแท็บ Actions ด้านบนของ Repo
3. เลือก "Build Q RPG APK (No Watermark)" แล้วรอประมาณ 2-3 นาทีจนขึ้นเครื่องหมายถูกสีเขียว
4. กดเข้าไปที่รอบที่สำเร็จ -> เลื่อนลงด้านล่างที่ Artifacts -> กดดาวน์โหลด "Q-RPG-NoWatermark-APK"
5. แตกไฟล์ที่โหลดมา จะได้ app-debug.apk ติดตั้งลงมือถือเล่นได้ทันที ไม่มีลายน้ำ 100%!

หมายเหตุ: ไฟล์เกมล่าสุด (Q_RPG_v2_8.html พร้อม Firebase qrpg-online, แยกโปรไฟล์/เซฟตามอีเมล, ระบบแอดมิน, แก้โมเดลยานพาหนะ, ออโต้เซฟ) ถูกวางไว้เรียบร้อยแล้วที่ app/src/main/assets/www/index.html
