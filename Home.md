## Общее описание контейнеров:
RouterOS не поддерживает nftables, контейнеры собраны на базе alpine linux 3.18 где по умолчанию используется iptables-legacy, это необходимо для работы переменной auto-redirect: true на tun интерфейсе, которая сильно ускоряет обработку tcp трафика. Установлена переменная окружения DISABLE_NFTABLES=1 для mihomo отключающая nftables.
#
# [stupid_tun](https://github.com/users/vanes32/packages/container/package/mihomo%2Fstupid_tun) - настраивается переменными env
<details>
<summary>Особенности</summary>

- Контейнер создаёт tun-интерфейс в который можно направлять трафик средствами RouterOS. 
- Контейнер создаёт socks/http прокси на порту 1080.
- Поддерживает добавление ссылок на прокси и прокси-подписки через переменные.
- Может прочитать конфиг AmneziaWG из файла и добавить в список прокси.
- Можно добавлять несколько прокси/подписок и переключаться между ними в панельке (http://container_ip:9090/ui)
- Можно с помошью переменной менять тип прокси-группы чтобы автоматизировать выбор прокси.
- Можно с помошью переменной менять порядок прокси в прокси-группе.
- Умеет блокировать QUIC
- Умеет быть FAKE-DNS сервером
</details>
<details>
<summary>Доступные переменные</summary>

- LOG_LEVEL Доступные значения: silent, error, warning, info, debug (по умолчанию warning)
- LINK№ (LINK1 LINK2 итд)
- SUB_LINK№ (SUB_LINK1 SUB_LINK2 итд)
- GROUP_TYPE Доступные значения: select, url-test, fallback (по умолчанию select)
- GROUP_ORDER Меняет порядок прокси в группе, полезно при использовании GROUP_TYPE=fallback. Доступные значения: links,sub_link№,awg. Например при указании значения links,awg первыми в группе будут прокси добавленные ссылками в порядке добавления, затем AWG. Можно не указывать.
- INTERVAL Интервал проверки работоспособности прокси. (По умолчанию 120сек). Значение 0 отключает проверку.
- EXTERNAL_UI_URL (по умолчанию https://github.com/MetaCubeX/metacubexd/archive/refs/heads/gh-pages.zip)
- FAKEIP (С переменной FAKEIP=1 контейнер может выполнять роль dns-сервере на 53 порту, который на все запросы отдаёт фейковые адреса из подсети 198.18.0.0/15, так называемые FAKEIP.)

</details>

### Примеры использования [stupid_tun](https://github.com/users/vanes32/packages/container/package/mihomo%2Fstupid_tun)
- [[stupid_tun]]
- [[stupid_tun-c-FAKEIP=1]]
#
# [mihomo](https://github.com/vanes32/mihomo/pkgs/container/mihomo%2Fmihomo) настраивается через [конфиг-файл](https://wiki.metacubex.one/en/config/)
### Примеры использования [mihomo](https://github.com/users/vanes32/packages/container/package/mihomo%2Fmihomo)
- [[mihomo]]
#
### [Скрипты-для-конвертации-списков-MetaCubeX](https://github.com/vanes32/mihomo/wiki/%D0%A1%D0%BA%D1%80%D0%B8%D0%BF%D1%82%D1%8B-%D0%B4%D0%BB%D1%8F-%D0%BA%D0%BE%D0%BD%D0%B2%D0%B5%D1%80%D1%82%D0%B0%D1%86%D0%B8%D0%B8-%D1%81%D0%BF%D0%B8%D1%81%D0%BA%D0%BE%D0%B2-MetaCubeX)