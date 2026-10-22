# Sorun giderme ve kurtarma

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

[ZAC93 + ESP32 belgeleri](https://github.com/ha-homelab/zac93-esp32/wiki/Home-tr) · [Bağlantı ve ilk ağa dahil etme](https://github.com/ha-homelab/zac93-esp32/wiki/Connection-tr)

[Esas sorun giderme kılavuzunu](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/troubleshooting.md) kullanın. İlk başarısız katmandan başlayın ve her seferinde tek bir etkeni değiştirin:

1. **Güç ve kablolama:** besleme kararlılığı, ortak toprak, konektör yönü ve sinyal etiketleri. Kablolamayı değiştirmeden önce gücü kesin.
2. **Ağ:** Z-Wave JS ana makinesi ESP32'ye erişebilmelidir; multicast keşfi ve ping yanıtı API doğrulaması değildir.
3. **Şifreli API:** doğru anahtar, yerel aktarım ve URL kodlaması. Bağlantı URL'lerini herkese açık sorun kayıtlarına yapıştırmayın.
4. **UART ve radyo:** denetleyici, kendisinden sorumlu tek sürücü tarafından tanınmalıdır. İlgisiz bir fotoğraftan çıkarılan pin düzeni yerine belgelenmiş kart yapılandırmasını kullanın.
5. **Sensör ve HA:** ağa dahil etme, interview ve raporlamayı WS Server ve HA varlığı sorunlarından ayırın.

![Tanılama katmanları](https://raw.githubusercontent.com/ha-homelab/zac93-esp32/5995904772bc8b420571393327e4bec0c073a971/assets/diagrams/diagnostic-ladder.svg)

Güncellemelerden önce [yedekleme ve bakım prosedürlerini](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md) izleyin. Fabrika ayarlarına sıfırlama ağ durumunu siler; Wi-Fi, anahtar veya UART hatalarının olağan çözümü değildir. Bu proxy üzerinden denetleyici geri yükleme ve radyo güncellemeleri hâlâ [doğrulanmamış donanım maddeleri](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md) arasındadır.

Sorun bildirirken kart kimliğini, sürümleri, ilk başarısız katmanı ve hassas bilgilerden arındırılmış gözlemleri ekleyin. [Güvenlik yönergelerine](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/SECURITY.md) uyun: Wi-Fi/API/OTA/Z-Wave anahtarı, DSK, özel adres, ham yedek veya derlenmiş kişisel ürün yazılımı paylaşmayın.
