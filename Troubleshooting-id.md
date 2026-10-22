# Pemecahan masalah dan pemulihan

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

[Dokumentasi ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-id) · [Koneksi dan penyertaan pertama](https://github.com/ha-homelab/zac93-esp32/wiki/Connection-id)

Gunakan [panduan pemecahan masalah utama](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/troubleshooting.md). Mulailah dari lapisan pertama yang gagal dan ubah satu faktor setiap kali:

1. **Daya dan pengkabelan:** kestabilan catu daya, ground bersama, orientasi konektor, dan label sinyal. Putuskan daya sebelum mengubah pengkabelan.
2. **Jaringan:** host Z-Wave JS harus dapat menjangkau ESP32; penemuan multicast dan balasan ping bukan verifikasi API.
3. **API terenkripsi:** kunci yang benar, transport native, dan pengodean URL. Jangan tempelkan URL koneksi ke issue publik.
4. **UART dan radio:** pengontrol harus dikenali oleh satu-satunya driver yang menanganinya. Gunakan konfigurasi papan yang didokumentasikan, bukan pemetaan pin yang disimpulkan dari foto yang tidak terkait.
5. **Sensor dan HA:** bedakan penyertaan, interview, dan pelaporan dari masalah WS Server dan entitas HA.

![Lapisan diagnostik](https://raw.githubusercontent.com/ha-homelab/zac93-esp32/5995904772bc8b420571393327e4bec0c073a971/assets/diagrams/diagnostic-ladder.svg)

Ikuti [prosedur pencadangan dan pemeliharaan](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md) sebelum pembaruan. Reset pabrik menghapus status jaringan dan bukan solusi biasa untuk kesalahan Wi-Fi, kunci, atau UART. Pemulihan pengontrol dan pembaruan radio melalui proksi ini masih termasuk [hal-hal perangkat keras yang belum diverifikasi](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md).

Saat melaporkan masalah, sertakan identitas papan, versi, lapisan pertama yang gagal, dan hasil pengamatan yang sudah disunting untuk menghapus data sensitif. Ikuti [panduan keamanan](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/SECURITY.md): jangan sertakan kunci Wi-Fi/API/OTA/Z-Wave, DSK, alamat privat, cadangan mentah, atau firmware pribadi hasil kompilasi.
