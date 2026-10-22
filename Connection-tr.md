# Bağlantı ve ilk ağa dahil etme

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

[ZAC93 + ESP32 belgeleri](https://github.com/ha-homelab/zac93-esp32/wiki/Home-tr) · [Sorun giderme ve kurtarma](https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-tr)

Etiketli referans fotoğrafları da içeren ayrıntılı [donanım kılavuzunu](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/hardware.md) izleyin. WROOM veya S3 seçimini açıkça yapın. Kabloları bağlamadan önce gücü kesin, sinyal adlarını ve 3,3 V besleme/mantık seviyelerini doğrulayın ve o kartın mevcut YAML dosyasını kullanın. Bu sayfa başka bir pin düzeni tanımlamaz.

1. [ESP32 üzerine ESPHome kurun](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/firmware.md). ZAC93 ürün yazılımını değiştirmeyin ve yerel gizli bilgileri özel tutun.
2. [Z-Wave JS UI'ı yerel ESPHome proxy'sine, ardından HA'yı onun WS Server'ına bağlayın](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/home-assistant.md). Bunlar iki ayrı bağlantıdır; ESP32'nin API portu, HA'nın Z-Wave sunucu portu değildir. Denetleyiciden tam olarak bir Z-Wave sürücüsü sorumlu olsun.
3. [Gerçek sensörü ağa dahil edin ve gözlemleyin](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md). Sensörün kendi dahil etme prosedürünü izleyin ve görüşmesini (interview) tamamlayın. Yalnızca API bağlantısı bu adımı doğrulamaz.
4. Yazılım sürümlerini, gerçek raporları ve kalan eksikleri özel bir devreye alma kaydına yazın. Geçiş veya güncellemelerden önce NVM'yi ve ağ anahtarlarını koruyun.

HA kılavuzunda kaynakları belirtilmiş harici referans ekran görüntüleri bulunur; bunlar burada fiziksel olarak devreye alınmış bir yapının ekran görüntüsü kaydı değildir. Aradaki fark için [doğrulama durumunu](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md) okuyun.
