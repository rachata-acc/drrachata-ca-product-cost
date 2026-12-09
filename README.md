# DrRachata: คิดทุนครบ ตั้งราคาเป็น (DrRachata: Full Cost & Smart Pricing for SMEs)

เว็บแอปคำนวณต้นทุนสินค้า/บริการตามหลักการบัญชีต้นทุน และตั้งราคาขาย สำหรับ SMEs มือใหม่และนักศึกษาบัญชี
ทั้งแอปอยู่ในไฟล์ `index.html` ไฟล์เดียว ไม่ต้องติดตั้งอะไรเพิ่ม

**เปิดใช้งานแอป:** https://rachata-acc.github.io/drrachata-ca-product-cost/

## วิธีเผยแพร่บน GitHub Pages (ผ่านหน้าเว็บ GitHub)

1. เข้า https://github.com/new สร้าง repository ใหม่ เช่น `drrachata-ca-product-cost` และเลือก **Public**
2. ในหน้า repository กด **Add file → Upload files** แล้วลากไฟล์ `index.html` (และ `README.md`) จากโฟลเดอร์นี้ไปวาง จากนั้นกด **Commit changes**
3. ไปที่ **Settings → Pages** ในหัวข้อ *Build and deployment* เลือก Source = **Deploy from a branch**, Branch = **main** / **(root)** แล้วกด **Save**
4. รอประมาณ 1–2 นาที แอปจะเปิดได้ที่ `https://rachata-acc.github.io/drrachata-ca-product-cost/`

เมื่อแก้ไฟล์ `index.html` ในภายหลัง ให้อัปโหลดไฟล์ใหม่ทับไฟล์เดิมใน repository เดิม หน้าเว็บจะอัปเดตเองภายในไม่กี่นาที

## หมายเหตุ
- ข้อมูลของผู้ใช้บันทึกในเบราว์เซอร์ของผู้ใช้เอง (localStorage) ไม่ถูกส่งไปที่ใด ผู้ใช้ควรกด "ส่งออกไฟล์" เพื่อสำรองข้อมูล
- ปุ่มพิมพ์/บันทึก PDF และดาวน์โหลดไฟล์ใช้ได้เต็มที่บน GitHub Pages (บนลิงก์ claude.ai ให้ใช้ปุ่ม "คัดลอกข้อมูล" แทน)
- อัตราภาษี ค่าแรงขั้นต่ำ และเพดานประกันสังคมในแอปเป็นค่าอ้างอิง ควรตรวจสอบประกาศล่าสุดก่อนใช้งานจริง
