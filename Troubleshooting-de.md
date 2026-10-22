# Fehlerbehebung und Wiederherstellung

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

[Dokumentation für ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-de) · [Verbindung und erste Einbindung](https://github.com/ha-homelab/zac93-esp32/wiki/Connection-de)

Verwenden Sie die [maßgebliche Anleitung zur Fehlerbehebung](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/troubleshooting.md). Beginnen Sie bei der ersten fehlerhaften Schicht und ändern Sie jeweils nur einen Faktor:

1. **Stromversorgung und Verdrahtung:** stabile Versorgung, gemeinsame Masse, Steckerausrichtung und Signalbeschriftungen. Trennen Sie die Stromversorgung vor Änderungen an der Verdrahtung.
2. **Netzwerk:** Der Z-Wave-JS-Host muss den ESP32 erreichen; Multicast-Erkennung und eine Ping-Antwort prüfen nicht die API.
3. **Verschlüsselte API:** korrekter Schlüssel, nativer Transport und URL-Kodierung. Veröffentlichen Sie keine Verbindungs-URLs in öffentlichen Issues.
4. **UART und Funk:** Der einzige zuständige Treiber muss den Controller erkennen. Verwenden Sie die dokumentierte Platinenkonfiguration, keine aus einem fremden Foto abgeleitete Pinbelegung.
5. **Sensor und HA:** Unterscheiden Sie Einbindung, Interview und Meldungen von Problemen mit WS Server und HA-Entitäten.

![Diagnoseschichten](https://raw.githubusercontent.com/ha-homelab/zac93-esp32/5995904772bc8b420571393327e4bec0c073a971/assets/diagrams/diagnostic-ladder.svg)

Befolgen Sie vor Aktualisierungen die [Sicherungs- und Wartungsverfahren](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md). Ein Werksreset löscht den Netzwerkzustand und ist keine übliche Lösung für WLAN-, Schlüssel- oder UART-Fehler. Die Wiederherstellung des Controllers und Funkaktualisierungen über diesen Proxy gehören weiterhin zu den [ungeprüften Hardwarepunkten](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md).

Geben Sie bei einer Fehlermeldung die Platinenidentität, Versionen, die erste fehlerhafte Schicht und bereinigte Beobachtungen an. Beachten Sie die [Sicherheitsrichtlinien](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/SECURITY.md): keine WLAN-/API-/OTA-/Z-Wave-Schlüssel, DSKs, privaten Adressen, rohen Sicherungen oder kompilierten persönlichen Firmwaredateien.
