# Diagnostica e ripristino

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

[Documentazione ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-it) · [Collegamento e prima inclusione](https://github.com/ha-homelab/zac93-esp32/wiki/Connection-it)

Utilizza la [guida di riferimento alla diagnostica](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/troubleshooting.md). Parti dal primo livello che presenta un errore, modificando un solo fattore alla volta:

1. **Alimentazione e cablaggio:** stabilità dell’alimentazione, massa comune, orientamento dei connettori ed etichette dei segnali. Scollega l’alimentazione prima di modificare il cablaggio.
2. **Rete:** l’host Z-Wave JS deve raggiungere l’ESP32; il rilevamento multicast e una risposta al ping non verificano l’API.
3. **API cifrata:** chiave corretta, trasporto nativo e codifica URL. Non incollare URL di connessione nelle issue pubbliche.
4. **UART e radio:** il controller deve essere identificato dal suo unico driver. Usa la configurazione documentata della scheda, non una piedinatura dedotta da una foto non pertinente.
5. **Sensore e HA:** distingui inclusione, intervista e rapporti dai problemi del WS Server e delle entità HA.

![Livelli diagnostici](https://raw.githubusercontent.com/ha-homelab/zac93-esp32/5995904772bc8b420571393327e4bec0c073a971/assets/diagrams/diagnostic-ladder.svg)

Segui le [procedure di backup e manutenzione](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md) prima degli aggiornamenti. Il ripristino di fabbrica cancella lo stato della rete e non è un rimedio normale agli errori Wi-Fi, di chiave o UART. Il ripristino del controller e gli aggiornamenti radio tramite questo proxy restano tra gli [aspetti hardware non verificati](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md).

Quando segnali un problema, indica l’identità della scheda, le versioni, il primo livello in errore e osservazioni prive di dati riservati. Segui le [indicazioni di sicurezza](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/SECURITY.md): niente chiavi Wi-Fi/API/OTA/Z-Wave, DSK, indirizzi privati, backup grezzi o firmware personale compilato.
