# कनेक्शन और पहली बार नेटवर्क में शामिल करना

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

[ZAC93 + ESP32 दस्तावेज़](https://github.com/ha-homelab/zac93-esp32/wiki/Home-hi) · [समस्या निवारण और पुनर्प्राप्ति](https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-hi)

लेबल वाली संदर्भ तस्वीरों सहित विस्तृत [हार्डवेयर गाइड](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/hardware.md) का पालन करें। WROOM या S3 स्पष्ट रूप से चुनें। तार जोड़ने से पहले बिजली बंद करें, सिग्नल के नाम तथा 3.3 V सप्लाई और लॉजिक स्तर जाँचें, और उसी बोर्ड का मौजूदा YAML इस्तेमाल करें। यह पृष्ठ कोई दूसरा पिन मैप प्रस्तुत नहीं करता।

1. [ESP32 पर ESPHome इंस्टॉल करें](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/firmware.md)। ZAC93 का फ़र्मवेयर अपरिवर्तित रखें और स्थानीय गोपनीय जानकारी निजी रखें।
2. [Z-Wave JS UI को नेटिव ESPHome प्रॉक्सी से, फिर HA को उसके WS Server से जोड़ें](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/home-assistant.md)। ये दो अलग कनेक्शन हैं; ESP32 का API पोर्ट HA के Z-Wave सर्वर का पोर्ट नहीं है। कंट्रोलर की जिम्मेदारी ठीक एक Z-Wave ड्राइवर के पास होनी चाहिए।
3. [वास्तविक सेंसर को शामिल करें और उसका व्यवहार देखें](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md)। सेंसर की अपनी नेटवर्क में शामिल करने की प्रक्रिया का पालन करें और उसका इंटरव्यू पूरा करें। केवल API कनेक्टिविटी इस चरण की पुष्टि नहीं करती।
4. निजी कमीशनिंग रिकॉर्ड में सॉफ़्टवेयर संस्करण, वास्तविक रिपोर्ट और बाकी कमियाँ दर्ज करें। माइग्रेशन या अपडेट से पहले NVM और नेटवर्क कुंजियाँ सुरक्षित रखें।

HA गाइड में स्रोत का उल्लेख करते हुए बाहरी संदर्भ स्क्रीनशॉट दिए गए हैं; ये यहाँ भौतिक रूप से चालू और परीक्षित किसी निर्माण के स्क्रीनशॉट का रिकॉर्ड नहीं हैं। अंतर समझने के लिए [सत्यापन स्थिति](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md) पढ़ें।
