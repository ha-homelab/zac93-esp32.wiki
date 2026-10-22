# Verbinding en eerste opname in het netwerk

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

[Documentatie voor ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-nl) · [Probleemoplossing en herstel](https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-nl)

Volg de uitgebreide [hardwarehandleiding](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/hardware.md), inclusief de gelabelde referentiefoto’s. Kies expliciet WROOM of S3. Schakel de voeding uit voordat u draden aansluit, controleer de signaalnamen en de voeding en logische niveaus van 3,3 V, en gebruik de bestaande YAML voor die printplaat. Deze pagina introduceert geen andere pinindeling.

1. [Installeer ESPHome op de ESP32](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/firmware.md). Laat de ZAC93-firmware intact en houd lokale geheimen privé.
2. [Verbind Z-Wave JS UI met de native ESPHome-proxy en daarna HA met de bijbehorende WS Server](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/home-assistant.md). Dit zijn twee afzonderlijke verbindingen; de API-poort van de ESP32 is niet de poort van de Z-Wave-server voor HA. Laat precies één Z-Wave-driver verantwoordelijk zijn voor de controller.
3. [Neem de echte sensor op in het netwerk en observeer hem](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md). Volg de eigen opnameprocedure van de sensor en voltooi het interview. Alleen een werkende API-verbinding bevestigt deze stap niet.
4. Noteer softwareversies, echte meldingen en resterende hiaten in een privéverslag van de ingebruikname. Bewaar NVM en netwerksleutels vóór migraties of updates.

De HA-handleiding bevat externe referentieschermafbeeldingen met bronvermelding; ze vormen geen verslag van een hier fysiek in gebruik genomen installatie. Lees de [validatiestatus](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md) voor dit onderscheid.
