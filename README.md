<p align="center"><img src="assets/logo.svg" width="140" alt="1GoodVinz"></p>

<h1 align="center">1GoodVinz Launcher</h1>
<p align="center">ลันเชอร์ FiveM ฟรี — เข้าเซิร์ฟตรงในคลิกเดียว พร้อมบูสต์เครื่องก่อนเข้าเกม</p>

<p align="center">
  <a href="https://github.com/1GoodVinzOVERDRIVE/1GoodVinz-Launcher/releases/latest"><b>⬇ ดาวน์โหลดเวอร์ชันล่าสุด</b></a>
</p>

## ความสามารถ

- **เข้าเซิร์ฟตรง** — ไม่ต้องผ่านหน้ารายการเซิร์ฟของ FiveM กดปุ่มเดียวเข้าเลย
- **ใส่ที่อยู่เซิร์ฟแบบไหนก็ได้** — `connect play.xxx.com`, `IP:พอร์ต`, `cfx.re/join/xxxxxx` หรือลิงก์หน้าเซิร์ฟ แล้วขึ้นชื่อ แบนเนอร์ ปิง และจำนวนผู้เล่นให้อัตโนมัติ
- **ไม่ต้องรีเกมเพราะ Pure Mode** — เปิด FiveM ด้วย Pure Mode / Game Build ที่ตรงกับเซิร์ฟตั้งแต่แรก
- **บูสต์ก่อนเข้าเกม** — โหมดพลังงานสูงสุด, Priority สูงให้เกม, ล้าง DNS, ปิดแอปเบื้องหลัง และคืนค่าเดิมให้เองเมื่อปิดเกม
- **ติดดาวเซิร์ฟโปรด** — เซิร์ฟที่ใช้บ่อยขึ้นก่อนเสมอ
- **ปลอดภัยกับระบบกันโกง** — ไม่แตะไฟล์เกมหรือหน่วยความจำของเกม ทำแค่ตั้งค่า Windows และสั่งเปิด FiveM ตามปกติ

## วิธีติดตั้ง

1. ไปที่ [Releases](https://github.com/1GoodVinzOVERDRIVE/1GoodVinz-Launcher/releases/latest) แล้วโหลดไฟล์ `1GoodVinz-Launcher-Setup-v….exe`
2. เปิดไฟล์เพื่อติดตั้ง (ไม่ต้องใช้สิทธิ์ admin)
3. ถ้า Windows ขึ้นเตือน SmartScreen ให้กด **More info → Run anyway** — เป็นเพราะโปรแกรมฟรีไม่ได้ซื้อใบรับรองการเซ็นไฟล์

ต้องการ Windows 10/11 และติดตั้ง FiveM ไว้แล้ว

## เช็กไฟล์

ทุกเวอร์ชันมีค่า `sha256` เขียนไว้ในหน้า Release เช็กได้ด้วย PowerShell:

```powershell
Get-FileHash .\1GoodVinz-Launcher-Setup-v1.0.5.exe -Algorithm SHA256
```

---
© 2026 1GoodVinz · แจกฟรี
