# عیب‌یابی و بازیابی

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

[مستندات ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-fa) · [اتصال و نخستین افزودن به شبکه](https://github.com/ha-homelab/zac93-esp32/wiki/Connection-fa)

<div dir="rtl" lang="fa">

از [راهنمای مرجع عیب‌یابی](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/troubleshooting.md) استفاده کنید. از نخستین لایهٔ ناموفق شروع کنید و هر بار فقط یک عامل را تغییر دهید:

1. **برق و سیم‌کشی:** پایداری تغذیه، زمین مشترک، جهت اتصال‌دهنده و برچسب سیگنال‌ها. پیش از تغییر سیم‌کشی برق را قطع کنید.
2. **شبکه:** میزبان Z-Wave JS باید به ESP32 دسترسی داشته باشد؛ کشف چندپخشی و پاسخ ping تأیید API نیستند.
3. **API رمزگذاری‌شده:** کلید درست، انتقال بومی و کدگذاری URL. نشانی‌های اتصال را در گزارش‌های عمومی مسئله درج نکنید.
4. **UART و رادیو:** کنترل‌کننده باید به‌وسیلهٔ تنها درایور مسئول آن شناسایی شود. از پیکربندی مستند برد استفاده کنید، نه نقشهٔ پایه‌ای که از عکسی نامرتبط استنباط شده است.
5. **حسگر و HA:** افزودن به شبکه، مصاحبهٔ شناسایی و گزارش‌دهی را از مشکلات WS Server و موجودیت‌های HA تفکیک کنید.

![لایه‌های تشخیص](https://raw.githubusercontent.com/ha-homelab/zac93-esp32/5995904772bc8b420571393327e4bec0c073a971/assets/diagrams/diagnostic-ladder.svg)

پیش از به‌روزرسانی، [روش‌های پشتیبان‌گیری و نگهداری](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md) را دنبال کنید. بازنشانی کارخانه وضعیت شبکه را پاک می‌کند و درمان معمول خطاهای Wi-Fi، کلید یا UART نیست. بازیابی کنترل‌کننده و به‌روزرسانی رادیو از طریق این پراکسی همچنان جزو [موارد سخت‌افزاری تأییدنشده](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md) هستند.

هنگام گزارش مشکل، هویت برد، نسخه‌ها، نخستین لایهٔ ناموفق و مشاهدات پاک‌سازی‌شده از داده‌های حساس را ذکر کنید. از [راهنمای امنیت](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/SECURITY.md) پیروی کنید: کلیدهای Wi-Fi/API/OTA/Z-Wave،‏ DSK، نشانی‌های خصوصی، پشتیبان خام یا میان‌افزار شخصی کامپایل‌شده را منتشر نکنید.

</div>
