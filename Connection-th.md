# การเชื่อมต่อและการเพิ่มเข้าร่วมเครือข่ายครั้งแรก

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection" lang="en" dir="ltr">English</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-ar" lang="ar" dir="rtl">العربية</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-bn" lang="bn" dir="ltr">বাংলা</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-cs" lang="cs" dir="ltr">Čeština</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-de" lang="de" dir="ltr">Deutsch</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-es" lang="es" dir="ltr">Español</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-fa" lang="fa" dir="rtl">فارسی</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-fr" lang="fr" dir="ltr">Français</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-he" lang="he" dir="rtl">עברית</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-hi" lang="hi" dir="ltr">हिन्दी</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-id" lang="id" dir="ltr">Bahasa Indonesia</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-it" lang="it" dir="ltr">Italiano</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-ja" lang="ja" dir="ltr">日本語</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-ko" lang="ko" dir="ltr">한국어</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-nl" lang="nl" dir="ltr">Nederlands</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-pl" lang="pl" dir="ltr">Polski</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-pt" lang="pt" dir="ltr">Português</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-ru" lang="ru" dir="ltr">Русский</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-th" lang="th" dir="ltr">ไทย</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-tr" lang="tr" dir="ltr">Türkçe</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-uk" lang="uk" dir="ltr">Українська</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-vi" lang="vi" dir="ltr">Tiếng Việt</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> ·
<a href="https://github.com/ha-homelab/zac93-esp32/wiki/Connection-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[เอกสาร ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-th) · [การแก้ปัญหาและการกู้คืน](https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-th)

ทำตาม[คู่มือฮาร์ดแวร์โดยละเอียด](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/hardware.md) รวมถึงภาพอ้างอิงที่มีป้ายกำกับ เลือก WROOM หรือ S3 อย่างชัดเจน ตัดไฟก่อนต่อสาย ตรวจสอบชื่อสัญญาณ รวมถึงไฟเลี้ยงและระดับลอจิก 3.3 V แล้วใช้ YAML ที่มีอยู่ของบอร์ดนั้น หน้านี้ไม่ได้กำหนดผังขาอีกชุดหนึ่ง

1. [ติดตั้ง ESPHome บน ESP32](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/firmware.md) คงเฟิร์มแวร์ของ ZAC93 ไว้ตามเดิม และเก็บข้อมูลลับในเครื่องไว้เป็นส่วนตัว
2. [เชื่อมต่อ Z-Wave JS UI กับพร็อกซี ESPHome แบบเนทีฟ แล้วเชื่อมต่อ HA กับ WS Server ของมัน](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/home-assistant.md) นี่คือการเชื่อมต่อแยกกันสองส่วน พอร์ต API ของ ESP32 ไม่ใช่พอร์ตเซิร์ฟเวอร์ Z-Wave ของ HA ให้มีไดรเวอร์ Z-Wave เพียงตัวเดียวรับผิดชอบคอนโทรลเลอร์
3. [เพิ่มเซ็นเซอร์จริงเข้าร่วมเครือข่ายและสังเกตการทำงาน](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md) ทำตามขั้นตอนเพิ่มอุปกรณ์ของเซ็นเซอร์นั้นและดำเนินการ interview ให้เสร็จ การเชื่อมต่อ API ได้เพียงอย่างเดียวไม่ยืนยันขั้นตอนนี้
4. บันทึกเวอร์ชันซอฟต์แวร์ รายงานจริง และสิ่งที่ยังขาดไว้ในบันทึกการทดสอบเริ่มใช้งานแบบส่วนตัว เก็บรักษา NVM และคีย์เครือข่ายก่อนย้ายระบบหรืออัปเดต

คู่มือ HA มีภาพหน้าจออ้างอิงจากภายนอกพร้อมระบุแหล่งที่มา ไม่ใช่บันทึกภาพหน้าจอของชุดฮาร์ดแวร์ที่ผ่านการทดสอบเริ่มใช้งานจริงที่นี่ อ่าน[สถานะการตรวจสอบ](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md) เพื่อทำความเข้าใจความแตกต่าง
