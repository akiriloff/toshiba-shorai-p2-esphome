# Публикуване в GitHub

1. Разархивирай ZIP файла.
2. Отвори https://github.com/new и създай `toshiba-shorai-p2-esphome`. Избери Public, без автоматично добавяне на README, лиценз или gitignore (вече са включени).
3. Избери Add file → Upload files и качи съдържанието на папката, включително скрития `.gitignore` и подпапките. Провери дали структурата е запазена.
4. Провери лиценза GPL-3.0 и THIRD_PARTY_NOTICES.md. Потвърди, че имаш право да публикуваш собствените снимки и конфигурация. Провери допълнителните авторски бележки на точните upstream ревизии, ако ги установиш.
5. Не качвай реалния secrets.yaml, firmware, логове или оригинални диагностични снимки. Смени вече споделените ключове и пароли.
6. Commit message: `Initial release - Toshiba Shorai P2 ESPHome configuration`. Натисни Commit changes.
7. Провери визуализацията на README и четирите снимки. Topics: esphome, home-assistant, toshiba, esp32, bluetooth-proxy, hvac, local-control.
8. По желание създай Release с tag `v1.0.0`, без бинарни файлове.

Точният upstream commit не е известен. Не представяй компилацията като възпроизводима, преди да го установиш и тестваш.
