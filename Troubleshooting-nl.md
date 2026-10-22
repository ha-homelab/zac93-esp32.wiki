# Probleemoplossing en herstel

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

[Documentatie voor ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-nl) · [Verbinding en eerste opname in het netwerk](https://github.com/ha-homelab/zac93-esp32/wiki/Connection-nl)

Gebruik de [leidende handleiding voor probleemoplossing](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/troubleshooting.md). Begin bij de eerste falende laag en verander steeds één factor:

1. **Voeding en bedrading:** stabiele voeding, gemeenschappelijke massa, connectorrichting en signaallabels. Schakel de voeding uit voordat u bedrading verandert.
2. **Netwerk:** de Z-Wave-JS-host moet de ESP32 kunnen bereiken; multicastdetectie en een pingantwoord controleren de API niet.
3. **Versleutelde API:** juiste sleutel, native transport en URL-codering. Plaats geen verbindings-URL’s in openbare issues.
4. **UART en radio:** de controller moet door zijn enige driver worden herkend. Gebruik de gedocumenteerde printplaatconfiguratie, geen pinindeling afgeleid van een niet-gerelateerde foto.
5. **Sensor en HA:** onderscheid opname, interview en rapportage van problemen met WS Server en HA-entiteiten.

![Diagnoselagen](https://raw.githubusercontent.com/ha-homelab/zac93-esp32/5995904772bc8b420571393327e4bec0c073a971/assets/diagrams/diagnostic-ladder.svg)

Volg vóór updates de [back-up- en onderhoudsprocedures](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md). Een fabrieksreset wist de netwerkstatus en is geen normale oplossing voor wifi-, sleutel- of UART-fouten. Controllerherstel en radio-updates via deze proxy behoren nog steeds tot de [niet-geverifieerde hardwarepunten](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md).

Vermeld bij een probleemmelding de identiteit van de printplaat, versies, de eerste falende laag en waarnemingen waaruit gevoelige gegevens zijn verwijderd. Volg de [beveiligingsrichtlijnen](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/SECURITY.md): geen wifi-/API-/OTA-/Z-Wave-sleutels, DSK’s, privéadressen, onbewerkte back-ups of gecompileerde persoonlijke firmware.
