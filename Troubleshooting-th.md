# การแก้ปัญหาและการกู้คืน

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting" lang="en" dir="ltr">English</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-ar" lang="ar" dir="rtl">العربية</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-bn" lang="bn" dir="ltr">বাংলা</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-cs" lang="cs" dir="ltr">Čeština</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-de" lang="de" dir="ltr">Deutsch</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-es" lang="es" dir="ltr">Español</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-fa" lang="fa" dir="rtl">فارسی</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-fr" lang="fr" dir="ltr">Français</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-he" lang="he" dir="rtl">עברית</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-hi" lang="hi" dir="ltr">हिन्दी</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-id" lang="id" dir="ltr">Bahasa Indonesia</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-it" lang="it" dir="ltr">Italiano</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-ja" lang="ja" dir="ltr">日本語</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-ko" lang="ko" dir="ltr">한국어</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-nl" lang="nl" dir="ltr">Nederlands</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-pl" lang="pl" dir="ltr">Polski</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-pt" lang="pt" dir="ltr">Português</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-ru" lang="ru" dir="ltr">Русский</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-th" lang="th" dir="ltr">ไทย</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-tr" lang="tr" dir="ltr">Türkçe</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-uk" lang="uk" dir="ltr">Українська</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-vi" lang="vi" dir="ltr">Tiếng Việt</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[เอกสาร ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-th) · [การเชื่อมต่อและการเพิ่มเข้าร่วมเครือข่ายครั้งแรก](https://github.com/ha-homelab/zac93-esp32/wiki/Connection-th)

ใช้[คู่มือการแก้ปัญหาหลัก](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/troubleshooting.md) เริ่มจากชั้นแรกที่ทำงานผิดพลาดและเปลี่ยนทีละปัจจัย:

1. **ไฟเลี้ยงและสายไฟ:** ความเสถียรของไฟเลี้ยง กราวด์ร่วม ทิศทางขั้วต่อ และป้ายสัญญาณ ตัดไฟก่อนเปลี่ยนการเดินสาย
2. **เครือข่าย:** โฮสต์ Z-Wave JS ต้องเข้าถึง ESP32 ได้ การค้นหาแบบมัลติคาสต์และการตอบ ping ไม่ใช่การตรวจสอบ API
3. **API ที่เข้ารหัส:** คีย์ที่ถูกต้อง การส่งข้อมูลแบบเนทีฟ และการเข้ารหัส URL อย่าวาง URL การเชื่อมต่อใน issue สาธารณะ
4. **UART และวิทยุ:** ไดรเวอร์ที่รับผิดชอบเพียงตัวเดียวต้องระบุคอนโทรลเลอร์ได้ ใช้การกำหนดค่าบอร์ดตามเอกสาร ไม่ใช่ผังขาที่คาดเดาจากภาพอื่นที่ไม่เกี่ยวข้อง
5. **เซ็นเซอร์และ HA:** แยกปัญหาการเพิ่มเข้าร่วมเครือข่าย การ interview และการรายงาน ออกจากปัญหา WS Server และเอนทิตีของ HA

![ชั้นการวินิจฉัย](https://raw.githubusercontent.com/ha-homelab/zac93-esp32/5995904772bc8b420571393327e4bec0c073a971/assets/diagrams/diagnostic-ladder.svg)

ทำตาม[ขั้นตอนสำรองข้อมูลและบำรุงรักษา](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md) ก่อนอัปเดต การรีเซ็ตเป็นค่าโรงงานลบสถานะเครือข่ายและไม่ใช่วิธีแก้ปกติสำหรับข้อผิดพลาด Wi-Fi คีย์ หรือ UART การกู้คืนคอนโทรลเลอร์และอัปเดตวิทยุผ่านพร็อกซีนี้ยังอยู่ใน[รายการฮาร์ดแวร์ที่ยังไม่ได้ตรวจสอบ](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md)

เมื่อรายงานปัญหา ให้ระบุข้อมูลระบุตัวบอร์ด เวอร์ชัน ชั้นแรกที่ผิดพลาด และข้อสังเกตที่ลบข้อมูลอ่อนไหวแล้ว ทำตาม[คำแนะนำด้านความปลอดภัย](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/SECURITY.md): ห้ามเผยแพร่คีย์ Wi-Fi/API/OTA/Z-Wave, DSK, ที่อยู่ส่วนตัว, ข้อมูลสำรองดิบ หรือเฟิร์มแวร์ส่วนตัวที่คอมไพล์แล้ว
