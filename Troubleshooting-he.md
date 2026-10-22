# פתרון בעיות ושחזור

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

[תיעוד ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-he) · [חיבור וצירוף ראשון לרשת](https://github.com/ha-homelab/zac93-esp32/wiki/Connection-he)

<div dir="rtl" lang="he">

השתמשו ב[מדריך הקובע לפתרון בעיות](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/troubleshooting.md). התחילו בשכבה הראשונה שנכשלת ושנו גורם אחד בכל פעם:

1. **חשמל וחיווט:** יציבות האספקה, הארקה משותפת, כיוון המחבר ותוויות האותות. נתקו את החשמל לפני שינוי החיווט.
2. **רשת:** מארח Z-Wave JS חייב להגיע ל־ESP32; גילוי multicast ותשובת ping אינם אימות של ה־API.
3. **API מוצפן:** מפתח נכון, תעבורה מקורית וקידוד URL. אל תדביקו כתובות חיבור בדיווחי תקלה פומביים.
4. **UART ורדיו:** הבקר חייב להיות מזוהה על ידי מנהל ההתקן היחיד שלו. השתמשו בתצורת הלוחית המתועדת, ולא במפת פינים שהוסקה מתמונה לא קשורה.
5. **חיישן ו־HA:** הבדילו בין צירוף, תשאול ודיווח לבין בעיות של WS Server וישויות HA.

![שכבות אבחון](https://raw.githubusercontent.com/ha-homelab/zac93-esp32/5995904772bc8b420571393327e4bec0c073a971/assets/diagrams/diagnostic-ladder.svg)

פעלו לפי [נוהלי הגיבוי והתחזוקה](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md) לפני עדכונים. איפוס להגדרות יצרן מוחק את מצב הרשת ואינו פתרון רגיל לשגיאות Wi-Fi, מפתחות או UART. שחזור הבקר ועדכוני הרדיו דרך פרוקסי זה עדיין נכללים ב[פריטי החומרה שלא אומתו](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md).

בדיווח תקלה כללו את זיהוי הלוחית, הגרסאות, השכבה הראשונה שנכשלת ותצפיות שמהן הוסרו נתונים רגישים. פעלו לפי [הנחיות האבטחה](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/SECURITY.md): אין לפרסם מפתחות Wi-Fi/API/OTA/Z-Wave,‏ DSK, כתובות פרטיות, גיבויים גולמיים או קושחה אישית מהודרת.

</div>
