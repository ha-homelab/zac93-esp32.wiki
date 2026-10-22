# استكشاف الأخطاء والاستعادة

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

[وثائق ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-ar) · [التوصيل والإضافة الأولى إلى الشبكة](https://github.com/ha-homelab/zac93-esp32/wiki/Connection-ar)

<div dir="rtl" lang="ar">

استخدم [دليل استكشاف الأخطاء المعتمد](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/troubleshooting.md). ابدأ بأول طبقة تفشل، وغيّر عاملًا واحدًا في كل مرة:

1. **الطاقة والأسلاك:** استقرار التغذية والأرضي المشترك واتجاه الموصل وتسميات الإشارات. افصل الطاقة قبل تعديل الأسلاك.
2. **الشبكة:** يجب أن يتمكن مضيف Z-Wave JS من الوصول إلى ESP32؛ الاكتشاف متعدد البث والرد على ping ليسا تحققًا من API.
3. **API المشفر:** المفتاح الصحيح والنقل الأصلي وترميز URL. لا تلصق عناوين URL للاتصال في البلاغات العامة.
4. **UART والراديو:** يجب أن يتعرف برنامج التشغيل الوحيد المسؤول على وحدة التحكم. استخدم إعداد اللوحة الموثق، لا مخطط أطراف مستنتجًا من صورة غير مرتبطة.
5. **المستشعر وHA:** ميّز الإضافة واستجواب المعلومات والتقارير عن مشكلات WS Server وكيانات HA.

![طبقات التشخيص](https://raw.githubusercontent.com/ha-homelab/zac93-esp32/5995904772bc8b420571393327e4bec0c073a971/assets/diagrams/diagnostic-ladder.svg)

اتبع [إجراءات النسخ الاحتياطي والصيانة](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md) قبل التحديثات. إعادة ضبط المصنع تمحو حالة الشبكة وليست علاجًا اعتياديًا لأخطاء Wi-Fi أو المفاتيح أو UART. لا تزال استعادة وحدة التحكم وتحديثات الراديو عبر هذا الوكيل ضمن [بنود العتاد غير المتحقق منها](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md).

عند الإبلاغ عن مشكلة، أدرج هوية اللوحة والإصدارات وأول طبقة تفشل وملاحظات أزيلت منها البيانات الحساسة. اتبع [إرشادات الأمان](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/SECURITY.md): لا تنشر مفاتيح Wi-Fi/API/OTA/Z-Wave أو DSK أو العناوين الخاصة أو النسخ الاحتياطية الخام أو البرامج الثابتة الشخصية المترجمة.

</div>
