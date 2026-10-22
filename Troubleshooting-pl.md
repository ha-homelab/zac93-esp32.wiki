# Rozwiązywanie problemów i przywracanie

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

[Dokumentacja ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-pl) · [Połączenie i pierwsze dołączenie do sieci](https://github.com/ha-homelab/zac93-esp32/wiki/Connection-pl)

Korzystaj z [głównego przewodnika rozwiązywania problemów](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/troubleshooting.md). Zacznij od pierwszej zawodzącej warstwy i zmieniaj jeden czynnik naraz:

1. **Zasilanie i okablowanie:** stabilność zasilania, wspólna masa, orientacja złącza i oznaczenia sygnałów. Odłącz zasilanie przed zmianą okablowania.
2. **Sieć:** host Z-Wave JS musi mieć dostęp do ESP32; wykrywanie multicast i odpowiedź ping nie weryfikują API.
3. **Szyfrowane API:** poprawny klucz, natywny transport i kodowanie URL. Nie wklejaj adresów połączenia do publicznych zgłoszeń.
4. **UART i radio:** kontroler musi zostać rozpoznany przez swój jedyny sterownik. Używaj udokumentowanej konfiguracji płytki, a nie układu pinów wywnioskowanego z niepowiązanego zdjęcia.
5. **Czujnik i HA:** odróżniaj dołączenie, interview i raportowanie od problemów WS Server i encji HA.

![Warstwy diagnostyczne](https://raw.githubusercontent.com/ha-homelab/zac93-esp32/5995904772bc8b420571393327e4bec0c073a971/assets/diagrams/diagnostic-ladder.svg)

Przed aktualizacją wykonaj [procedury kopii zapasowej i konserwacji](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md). Reset fabryczny usuwa stan sieci i nie jest zwykłym sposobem naprawy błędów Wi-Fi, kluczy lub UART. Przywracanie kontrolera i aktualizacje radia przez to proxy nadal należą do [niezweryfikowanych elementów sprzętowych](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md).

Zgłaszając problem, podaj identyfikację płytki, wersje, pierwszą zawodzącą warstwę i obserwacje po usunięciu danych wrażliwych. Przestrzegaj [zasad bezpieczeństwa](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/SECURITY.md): bez kluczy Wi-Fi/API/OTA/Z-Wave, DSK, prywatnych adresów, surowych kopii zapasowych ani skompilowanego osobistego firmware.
