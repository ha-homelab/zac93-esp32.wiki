# חיבור וצירוף ראשון לרשת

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

[תיעוד ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-he) · [פתרון בעיות ושחזור](https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-he)

<div dir="rtl" lang="he">

פעלו לפי [מדריך החומרה המפורט](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/hardware.md), כולל תצלומי הייחוס המסומנים. בחרו במפורש WROOM או S3. נתקו את החשמל לפני חיבור חוטים, בדקו את שמות האותות ואת מתח האספקה והרמות הלוגיות של 3.3 V, והשתמשו ב־YAML הקיים של אותה לוחית. עמוד זה אינו מציג מפת פינים נוספת.

1. [התקינו ESPHome על ה־ESP32](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/firmware.md). השאירו את קושחת ZAC93 ללא שינוי ושמרו סודות מקומיים באופן פרטי.
2. [חברו Z-Wave JS UI לפרוקסי המקורי של ESPHome, ולאחר מכן חברו את HA ל־WS Server שלו](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/home-assistant.md). אלו שני חיבורים נפרדים; פורט ה־API של ESP32 אינו פורט שרת ה־Z-Wave של HA. ודאו שבדיוק מנהל התקן אחד של Z-Wave אחראי לבקר.
3. [צרפו את החיישן האמיתי לרשת וצפו בפעולתו](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md). פעלו לפי נוהל הצירוף של החיישן עצמו והשלימו את תהליך התשאול שלו. חיבור API לבדו אינו מאשר שלב זה.
4. תעדו גרסאות תוכנה, דיווחים אמיתיים ופערים שנותרו ברישום הפעלה ראשונית פרטי. שמרו את ה־NVM ואת מפתחות הרשת לפני מעבר או עדכון.

מדריך HA כולל צילומי מסך חיצוניים לעיון עם ייחוס למקור; הם אינם תיעוד בצילומי מסך של מערכת שהופעלה ונבדקה פיזית כאן. קראו את [מצב האימות](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md) כדי להבין את ההבחנה.

</div>
