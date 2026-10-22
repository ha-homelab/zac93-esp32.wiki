# Connexion et première inclusion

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

[Documentation ZAC93 + ESP32](https://github.com/ha-homelab/zac93-esp32/wiki/Home-fr) · [Dépannage et récupération](https://github.com/ha-homelab/zac93-esp32/wiki/Troubleshooting-fr)

Suivez le [guide matériel détaillé](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/hardware.md), notamment les photographies de référence légendées. Choisissez explicitement WROOM ou S3. Coupez l’alimentation avant de connecter les fils, vérifiez les noms des signaux ainsi que l’alimentation et les niveaux logiques de 3,3 V, puis utilisez le YAML existant de cette carte. Cette page n’introduit pas un nouveau brochage.

1. [Installez ESPHome sur l’ESP32](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/firmware.md). Conservez le firmware du ZAC93 intact et gardez les secrets locaux privés.
2. [Connectez Z-Wave JS UI au proxy natif ESPHome, puis HA à son WS Server](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/home-assistant.md). Il s’agit de deux connexions distinctes ; le port API de l’ESP32 n’est pas le port du serveur Z-Wave de HA. Un seul pilote Z-Wave doit être responsable du contrôleur.
3. [Incluez le capteur réel et observez-le](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/commissioning.md). Suivez sa propre procédure d’inclusion et terminez son entretien d’identification. La seule connectivité API ne confirme pas cette étape.
4. Consignez les versions logicielles, les rapports réels et les lacunes restantes dans un dossier privé de mise en service. Sauvegardez la NVM et les clés réseau avant toute migration ou mise à jour.

Le guide HA contient des captures de référence externes avec attribution ; elles ne constituent pas la trace d’une installation physiquement mise en service ici. Consultez l’[état de validation](https://github.com/ha-homelab/zac93-esp32/blob/5995904772bc8b420571393327e4bec0c073a971/docs/validation.md) pour comprendre cette distinction.
