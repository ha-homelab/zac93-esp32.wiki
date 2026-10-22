# التوصيل والإضافة الأولى إلى الشبكة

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

[وثائق ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-ar) · [استكشاف الأخطاء والاستعادة](https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-ar)

<div dir="rtl" lang="ar">

اتبع [دليل العتاد المفصل](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/hardware.md)، بما فيه الصور المرجعية ذات التسميات. اختر WROOM أو S3 صراحة. افصل الطاقة قبل توصيل الأسلاك، وتحقق من أسماء الإشارات ومن تغذية ومستويات منطق 3.3 فولت، واستخدم ملف YAML الموجود لتلك اللوحة. لا تقدم هذه الصفحة مخطط أطراف آخر.

1. [ثبّت ESPHome على ESP32](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/firmware.md). أبقِ البرنامج الثابت لـZAC93 دون تغيير واحتفظ بالأسرار المحلية بشكل خاص.
2. [وصّل Z-Wave JS UI بوكيل ESPHome الأصلي، ثم وصّل HA بخادم WS Server الخاص به](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/home-assistant.md). هذان اتصالان منفصلان؛ منفذ API في ESP32 ليس منفذ خادم Z-Wave الخاص بـHA. اجعل برنامج تشغيل Z-Wave واحدًا فقط مسؤولًا عن وحدة التحكم.
3. [أضف المستشعر الفعلي وراقبه](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md). اتبع إجراء الإضافة الخاص بالمستشعر وأكمل استجواب معلوماته (interview). الاتصال بـAPI وحده لا يؤكد إنجاز هذه الخطوة.
4. سجّل إصدارات البرامج والتقارير الفعلية والنواقص المتبقية في سجل تشغيل تجريبي خاص. احفظ NVM ومفاتيح الشبكة قبل الترحيل أو التحديثات.

يحتوي دليل HA على لقطات شاشة مرجعية خارجية مع ذكر مصادرها؛ وهي ليست سجل لقطات لبناء خضع هنا لتشغيل تجريبي فعلي. اقرأ [حالة التحقق](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md) لفهم الفرق.

</div>
