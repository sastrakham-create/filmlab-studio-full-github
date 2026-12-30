# FilmLab Studio — Full Edition

เว็บแอปแต่งภาพสไตล์ **One-Tap Film Simulator** พร้อมระบบจำลองสีกล้องดิจิทัล ฟิล์มคลาสสิก และเอกลักษณ์ชิ้นเลนส์วินเทจ รองรับการทำงานแบบออฟไลน์ (PWA) และส่งออกไฟล์ความละเอียดเต็ม 100% บนเครื่องผู้ใช้

## ฟีเจอร์หลัก
- **คลังโทนสีครบ 3 กลุ่มใหญ่:**
  - **สีกล้อง (Camera Color):** Canon (ขับผิวนวล), Nikon (วิวคม), Nikon | RED (10 สูตรหนังโรง CineBias), Sony (S-Cinetone & Creative Look), Fujifilm (ครบทุก Film Simulation + ฟิลเตอร์ Ye/R/G), Pentax, Olympus, Panasonic (Japan Tone), Hasselblad, Ricoh, Leica, Sigma
  - **ฟิล์มคลาสสิก (Classic Film):** Fujifilm Analog, Kodak (ครบทุกสูตรรวมถึงตาราง HSL และข้อมูล XTOL), Agfa, B&W
  - **เลนส์วินเทจ (Vintage & Lens Optics):** Carl Zeiss Planar / Tessar / 50mm f/0.7, Fujinon 50mm f/1.4, Leica Summilux 50mm f/1.4, Nikkor 6mm f/2.8 Fisheye (พร้อมสไลเดอร์ปรับความโค้งตาปลา), Tamron, Minolta, Yashica
- **Batch Mode:** แต่งภาพทีเดียวหลายรูปพร้อมกันและส่งออกเป็นไฟล์ ZIP
- **Save My Recipe & Favorites:** บันทึกสูตรส่วนตัว ปักดาวโทนโปรด และจำโทนล่าสุดอัตโนมัติ
- **Bilingual UI:** รองรับภาษาไทยและอังกฤษ (`TH | EN`)
- **Privacy First:** ประมวลผลภาพบนเครื่องผู้ใช้ 100% ไม่มีการอัปโหลดภาพขึ้นเซิร์ฟเวอร์

## วิธีอัปโหลดขึ้น GitHub Pages (3 ขั้นตอน)
1. สร้าง Repository ใหม่บน GitHub (เช่น `filmlab-studio`) แบบ Public
2. แตกไฟล์ ZIP นี้ แล้วอัปโหลดไฟล์ทั้งหมด (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `.nojekyll`, `README.md`) เข้าไปใน Repository
3. ไปที่ **Settings → Pages → Branch** เลือก `main` และโฟลเดอร์ `/ (root)` แล้วกด **Save** รอประมาณ 1–2 นาที ก็สามารถเปิดลิงก์ใช้งานและกดติดตั้งลงหน้าจอมือถือ (Add to Home Screen) ได้ทันที
