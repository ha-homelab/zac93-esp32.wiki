# Verbindung und erste Einbindung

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

[Dokumentation für ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-de) · [Fehlerbehebung und Wiederherstellung](https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-de)

Folgen Sie der ausführlichen [Hardwareanleitung](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/hardware.md), einschließlich der beschrifteten Referenzfotos. Wählen Sie ausdrücklich WROOM oder S3. Trennen Sie vor dem Verdrahten die Stromversorgung, prüfen Sie die Signalnamen sowie Versorgung und Logikpegel von 3,3 V, und verwenden Sie die vorhandene YAML-Datei dieser Platine. Diese Seite führt keine weitere Pinbelegung ein.

1. [Installieren Sie ESPHome auf dem ESP32](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/firmware.md). Lassen Sie die ZAC93-Firmware unverändert und bewahren Sie lokale Geheimnisse privat auf.
2. [Verbinden Sie Z-Wave JS UI mit dem nativen ESPHome-Proxy und anschließend HA mit dessen WS Server](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/home-assistant.md). Das sind zwei getrennte Verbindungen; der API-Port des ESP32 ist nicht der Port des Z-Wave-Servers für HA. Genau ein Z-Wave-Treiber darf für den Controller zuständig sein.
3. [Binden Sie den tatsächlichen Sensor ein und beobachten Sie ihn](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md). Befolgen Sie dessen eigene Einbindungsprozedur und schließen Sie sein Interview ab. Eine API-Verbindung allein bestätigt diesen Schritt nicht.
4. Halten Sie Softwareversionen, echte Meldungen und verbleibende Lücken in einem privaten Inbetriebnahmeprotokoll fest. Sichern Sie NVM und Netzwerkschlüssel vor Migrationen oder Aktualisierungen.

Die HA-Anleitung enthält externe Referenz-Screenshots mit Quellenangaben; sie dokumentieren keine hier physisch in Betrieb genommene Installation. Den Unterschied erläutert der [Validierungsstatus](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md).
