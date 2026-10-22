# Диагностика и восстановление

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

[Документация ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-ru) · [Подключение и первое включение в сеть](https://github.com/ha-homelab/zac93-esp32/wiki/Connection-ru)

Основные документы: [русская инструкция](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/guide-ru.md) и [подробная диагностика](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/troubleshooting.md). Идите от первого неработающего слоя и меняйте по одному фактору:

1. **Питание и проводка:** стабильность, общая земля, ориентация разъёма, маркировка сигналов. Переподключайте провода только без питания.
2. **Сеть:** доступ к ESP32 должен быть именно с хоста Z-Wave JS. Обнаружение mDNS и ответ ping не доказывают работу API.
3. **Зашифрованный API:** верный ключ, штатный транспорт и URL-кодирование. URL с ключом нельзя публиковать в issue.
4. **UART и радио:** единственный драйвер должен определить контроллер. Используйте конфигурацию конкретной платы, не переносите распиновку с посторонней фотографии.
5. **Датчик и HA:** отдельно проверяйте inclusion/interview/отчёты и отдельно WS Server с сущностями HA.

![Слои диагностики](https://raw.githubusercontent.com/ha-homelab/zac93-esp32/5995904772bc8b420571393327e4bec0c073a971/assets/diagrams/diagnostic-ladder.svg)

До обновления следуйте [плану резервирования](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md). Factory reset стирает состояние сети; это не обычный способ исправить Wi-Fi, ошибку API-ключа или UART. Восстановление контроллера и обновление радиопрошивки через этот proxy ещё входят в [непроверенные аппаратные пункты](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md).

В issue указывайте модель платы, версии, первый неработающий слой и обезличенные наблюдения. По [правилам безопасности](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/SECURITY.md) нельзя публиковать Wi-Fi/API/OTA/Z-Wave ключи, DSK, приватные адреса, сырые резервные копии и личные собранные прошивки.
