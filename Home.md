## 1.📦 Контейнер [mihomo](https://github.com/vanes32/mihomo/pkgs/container/mihomo%2Fmihomo). Настраивается через [конфиг-файл](https://wiki.metacubex.one/en/config/)
- ### [ :beginner: Пример использования контейнера](https://github.com/vanes32/mihomo/wiki/mihomo)
#

## 2.📦 Контейнер [mihomo_env](https://github.com/users/vanes32/packages/container/package/mihomo%2Fmihomo_env). Настраивается переменными env

<details>
<summary>Особенности</summary>

- Контейнер создаёт tun-интерфейс в который можно направлять трафик средствами RouterOS. 
- Контейнер создаёт socks/http прокси на порту 1080.
- Поддерживает добавление ссылок на прокси и прокси-подписки через переменные.
- Может прочитать конфиг AmneziaWG из файла и добавить в список прокси.
- Можно добавлять несколько прокси/подписок и переключаться между ними в панельке (http://container_ip:9090/ui)
- Умеет блокировать QUIC
- Является FAKE-DNS сервером
- Умеет создавать прокси-группы фильтровать состав и менять порядок в них, что даёт возможность отправлять разные ресурсы в разные прокси 
- Умеет добавлять контейнер с byedpi как исходящий socks5 прокси
</details>
<details>

<summary>Доступные переменные</summary>

- `LOG_LEVEL` Доступные значения: silent, error, warning, info, debug (по умолчанию warning)
- `LINK№` LINK1 LINK2 итд_
- `SUB_LINK№` SUB_LINK1 SUB_LINK2 итд_
- `INTERVAL` Интервал проверки работоспособности прокси. (По умолчанию 120сек). Значение 0 отключает проверку.
- `EXTERNAL_UI_URL` по умолчанию https://github.com/MetaCubeX/metacubexd/archive/refs/heads/gh-pages.zip
  - Альтернатива: https://github.com/Zephyruso/zashboard/releases/latest/download/dist-cdn-fonts.zip
- `GROUP` Переменная создаёт отдельную прокси-группу и правило роутинга этой группы. 
  - Пример `GROUP=YOUTUBE,TELEGRAM` создаст одноименные прокси-группы куда включит все добавленные прокси и добавит правила роутинга внутри mihomo (GEOSITE,YOUTUBE,YOUTUBE и GEOSITE,TELEGRAM,telegram) что позволит выбирать в какой прокси отправлять эти групппы. Название групп должно совпадать с [рулсэтами доменов от MetaCubeX](https://github.com/MetaCubeX/meta-rules-dat/tree/meta/geo/geosite)
- `_TYPE` Меняет тип группы, по умолчанию select. Доступные варианты: [select](https://wiki.metacubex.one/ru/config/proxy-groups/select/) [url-test](https://wiki.metacubex.one/ru/config/proxy-groups/url-test/) [fallback](https://wiki.metacubex.one/ru/config/proxy-groups/fallback/).
  - Пример: `GLOBAL_TYPE=url-test` поменяет тип у группы GLOBAL на url-test.
  - Пример: `YOUTUBE_TYPE=fallback` поменяет тип группы YOUTUBE (добавлена через переменную GROUP) на fallback.
- `_FILTER` Добавляет опцию [filter](https://wiki.metacubex.one/ru/config/proxy-providers/#filter) на нужную группу.
  - Пример: Переменная `YOUTUBE_FILTER=🇷🇺` добавит в группу все прокси у которых в названии есть эмоджи с флагом РФ.
- `_EXCLUDE` Добавляет опцию [exclude-filter](https://wiki.metacubex.one/ru/config/proxy-providers/#exclude-filter) на нужную группу.
  - Пример: Переменная `GLOBAL_EXCLUDE=🇷🇺` исключит из группы GLOBAL все прокси у которых в названии есть эмоджи с флагом РФ.
- `_USE` Переменная указывает какие прокси-провайдеры будут использоваться группой и менять их порядок. У контейнера четыре вида прокси-провайдеров links,sub_link№,awg,proxies.
  - Пример: GLOBAL_USE=links,sub_link1 означает что первыми в группу GLOBAL будут добавлены прокси из ссылок (провайдер links), затем прокси из подписки (провайдер sub_link1), awg и proxies добавлены не будут.
- `_OUT` Переменная добавляет нового прокси-провайдера "proxies" и исходящий socks5 прокси.
  - Пример: BYEDPI_OUT=10.10.10.3,1080 добавит айпи и порт соседнего контейнера с byedpi как исходящий прокси.
- `_GEOIP` Переменная позволяет добавить к группе маршрутизацию по айпи адресам. Создаёт правило маршрутизации.
  - Пример: TELEGRAM_GEOIP=telegram создаст правило роутинга для группы: GEOIP,telegram,telegram. Название групп должно совпадать с [рулсэтами IP от MetaCubeX](https://github.com/MetaCubeX/meta-rules-dat/tree/meta/geo/geoip)
>:bulb: Эмоджи без проблем добавляются через новый winbox
</details>

- ### :beginner: [Пример использования контейнера](https://github.com/vanes32/mihomo/wiki/mihomo_env)
#
## 4. :scroll: [Скрипты-для-конвертации-списков-MetaCubeX](https://github.com/vanes32/mihomo/wiki/%D0%A1%D0%BA%D1%80%D0%B8%D0%BF%D1%82%D1%8B-%D0%B4%D0%BB%D1%8F-%D0%BA%D0%BE%D0%BD%D0%B2%D0%B5%D1%80%D1%82%D0%B0%D1%86%D0%B8%D0%B8-%D1%81%D0%BF%D0%B8%D1%81%D0%BA%D0%BE%D0%B2-MetaCubeX)