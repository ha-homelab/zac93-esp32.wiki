# اتصال و نخستین افزودن به شبکه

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

[مستندات ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-fa) · [عیب‌یابی و بازیابی](https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-fa)

<div dir="rtl" lang="fa">

از [راهنمای تفصیلی سخت‌افزار](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/hardware.md)، شامل عکس‌های مرجع برچسب‌دار، پیروی کنید. WROOM یا S3 را صریحاً انتخاب کنید. پیش از اتصال سیم‌ها برق را قطع کنید، نام سیگنال‌ها و تغذیه و سطح منطقی ۳٫۳ ولت را بررسی کنید و از YAML موجود همان برد استفاده کنید. این صفحه نقشهٔ پایهٔ دیگری معرفی نمی‌کند.

1. [ESPHome را روی ESP32 نصب کنید](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/firmware.md). میان‌افزار ZAC93 را دست‌نخورده نگه دارید و اسرار محلی را خصوصی حفظ کنید.
2. [Z-Wave JS UI را به پراکسی بومی ESPHome و سپس HA را به WS Server آن متصل کنید](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/home-assistant.md). این‌ها دو اتصال جداگانه‌اند؛ درگاه API در ESP32 درگاه سرور Z-Wave برای HA نیست. دقیقاً یک درایور Z-Wave باید مسئول کنترل‌کننده باشد.
3. [حسگر واقعی را به شبکه اضافه و مشاهده کنید](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md). روش افزودن مخصوص همان حسگر را دنبال و فرایند مصاحبهٔ شناسایی آن را کامل کنید. صرف اتصال به API این مرحله را تأیید نمی‌کند.
4. نسخه‌های نرم‌افزار، گزارش‌های واقعی و کاستی‌های باقی‌مانده را در پروندهٔ خصوصی راه‌اندازی ثبت کنید. پیش از مهاجرت یا به‌روزرسانی، NVM و کلیدهای شبکه را حفظ کنید.

راهنمای HA شامل تصاویر مرجع خارجی با ذکر منبع است؛ این تصاویر سند تصویری ساختی نیستند که در اینجا واقعاً راه‌اندازی فیزیکی شده باشد. برای درک تفاوت، [وضعیت اعتبارسنجی](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md) را بخوانید.

</div>
