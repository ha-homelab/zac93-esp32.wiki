# समस्या निवारण और पुनर्प्राप्ति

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

[ZAC93 + ESP32 दस्तावेज़](https://github.com/ha-homelab/zac93-esp32/wiki/Home-hi) · [कनेक्शन और पहली बार नेटवर्क में शामिल करना](https://github.com/ha-homelab/zac93-esp32/wiki/Connection-hi)

[प्रामाणिक समस्या निवारण गाइड](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/troubleshooting.md) इस्तेमाल करें। पहली विफल परत से शुरू करें और एक समय में केवल एक कारक बदलें:

1. **बिजली और वायरिंग:** सप्लाई की स्थिरता, साझा ग्राउंड, कनेक्टर की दिशा और सिग्नल लेबल। वायरिंग बदलने से पहले बिजली बंद करें।
2. **नेटवर्क:** Z-Wave JS होस्ट की पहुँच ESP32 तक होनी चाहिए; मल्टीकास्ट खोज और ping का उत्तर API का सत्यापन नहीं हैं।
3. **एन्क्रिप्टेड API:** सही कुंजी, नेटिव ट्रांसपोर्ट और URL एन्कोडिंग। कनेक्शन URL सार्वजनिक इश्यू में पेस्ट न करें।
4. **UART और रेडियो:** कंट्रोलर की पहचान उसके एकमात्र ड्राइवर द्वारा होनी चाहिए। असंबंधित तस्वीर से अनुमानित पिन मैप के बजाय दस्तावेज़ में दिया गया बोर्ड कॉन्फ़िगरेशन इस्तेमाल करें।
5. **सेंसर और HA:** नेटवर्क में शामिल करने, इंटरव्यू और रिपोर्टिंग की समस्याओं को WS Server और HA एंटिटी की समस्याओं से अलग समझें।

![निदान की परतें](https://raw.githubusercontent.com/ha-homelab/zac93-esp32/5995904772bc8b420571393327e4bec0c073a971/assets/diagrams/diagnostic-ladder.svg)

अपडेट से पहले [बैकअप और रखरखाव प्रक्रियाओं](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md) का पालन करें। फ़ैक्टरी रीसेट नेटवर्क की स्थिति मिटा देता है और Wi-Fi, कुंजी या UART त्रुटियों का सामान्य उपाय नहीं है। इस प्रॉक्सी के जरिए कंट्रोलर बहाल करना और रेडियो अपडेट करना अभी भी [असत्यापित हार्डवेयर मदों](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md) में शामिल हैं।

समस्या की रिपोर्ट करते समय बोर्ड की पहचान, संस्करण, पहली विफल परत और संवेदनशील जानकारी हटाकर तैयार किए गए अवलोकन शामिल करें। [सुरक्षा मार्गदर्शन](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/SECURITY.md) का पालन करें: Wi-Fi/API/OTA/Z-Wave कुंजियाँ, DSK, निजी पते, कच्चे बैकअप या कम्पाइल किया हुआ निजी फ़र्मवेयर साझा न करें।
