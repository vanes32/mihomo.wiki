# Пример конфигурации роутера:

Контейнер используется как dns-forwarder, отдаёт фейковые адреса из подсети 198.18.0.0/15, так называемые FAKEIP, которые будут перенаправляться на tun-интерфейс контейнера средствами RouterOS.
#
> :bulb: Использавание FAKEIP даёт следующие преимущества:
>   - Не нужно использовать mangle, экономит ресурсы.
>   - Можно использовать fasttrack, экономит ресурсы.
>   - Решается "проблема CDN" когда на одном ip адресе очень много доменов.

Отдельный контейнер с Byedpi используется как исходящий прокси.

#

> - :bulb: Пакет containers должен быть установлен и активирован в /system/device-mode. В примере использовался hap ax lite. Версия RouterOS 7.19.4 Mihomo 1.19.12
> - :bulb: RouterOS сброшена до дефолтной конфигурации (не пустой конфиг).


1: Создаём виртуальный интерфейс для контейнера mihomo и byedpi, назначаем адрес и шлюз:
```
/interface veth add address=10.10.10.2/24 gateway=10.10.10.1
/interface veth add address=10.10.10.3/24 gateway=10.10.10.1
```
2: Создаём бридж для контейнеров и добавляем в него виртуальные интерфейсы контейнеров:
```
/interface bridge add name=dockers
/interface bridge port add bridge=dockers interface=veth1
/interface bridge port add bridge=dockers interface=veth2
```
3: Назначаем адрес бридж интерфейсу:
```
/ip address add address=10.10.10.1/24 interface=dockers network=10.10.10.0
```
4: Создаём переменные с ссылками на прокси/подписки:
```
/container envs
add key=LINK1 name=mihomo value="vless://xxx"
add key=LINK2 name=mihomo value="vless://xxx"
add key=SUB_LINK1 name=mihomo value=https://xxx
add key=GROUP name=mihomo value=youtube,telegram
add key=YOUTUBE_FILTER name=mihomo value="\F0\9F\87\B7\F0\9F\87\BA|warp|BYEDPI"
add key=GLOBAL_EXCLUDE name=mihomo value="\F0\9F\87\B7\F0\9F\87\BA|warp|BYEDPI"
add key=BYEDPI_OUT name=mihomo value=10.10.10.3,1080
add key=TELEGRAM_GEOIP name=mihomo value=telegram
add key=YOUTUBE_USE name=mihomo value=sub_link1,links,awg,proxies
```
> 💡 `используется регулярное выражение c emoji флага РФ (🇷🇺|warp), новый winbox отлично понимает emoji, старый не понимает`

5: создаём маунт для конфига AWG: (если требуется добавить AWG в список прокси, то следует поместить конфиг AWG в директорию /awg самого роутера и контейнер сам добавит AWG в список прокси.)
```
/container mounts
add dst=/root/.config/mihomo/awg name=awg src=/awg
```
6: Создаём контейнеры:
```
/container
add envlist=mihomo interface=veth1 logging=yes mounts=awg start-on-boot=yes remote-image=ghcr.io/vanes32/mihomo/mihomo_env:latest
add interface=veth2 logging=no start-on-boot=yes remote-image=registry-1.docker.io/wiktorbgu/byedpi-mikrotik:latest cmd="-d1 -s3+s -a1" dns=10.10.10.1
```
7: Создадим маршрут перенаправляющий адреса из подсети FAKEIP в контейнер:
```
/ip route
add disabled=no distance=1 dst-address=198.18.0.0/15 gateway=10.10.10.2
```
8: Создадим DNS-forwarder:
```
/ip dns forwarders
add dns-servers=10.10.10.2 name=fakeip verify-doh-cert=no
```
9: Увеличим размер DNS кэша чтобы влезало много DNS static записей:
```
/ip/dns/set cache-size=4096
```
10: Выключим ipv6:
```
/ipv6/settings/set disable-ipv6=yes
```
11: Включим DOH на роутере, его будет использовать сам роутер и byedpi-контейнер.
```
/ip/dns/set use-doh-server=https://dns.google/dns-query verify-doh-cert=yes allow-remote-requests=yes
```
Разрешим использовать встроенные сертификаты
```
/certificate/settings/set builtin-trust-anchors=trusted
```
12: Разрешим контейнерам доступ к dns самого роутера
```
/ip/firewall/filter/add place-before=[find comment="defconf: drop all not coming from LAN"] chain=input in-interface=dockers protocol=udp dst-port=53 action=accept comment="dockers dns"
```
13: Выключим ipv6
```
/ipv6/settings/set disable-ipv6=yes
```
14: Добавим нужные домены в DNS-static:
```
/ip dns static
add forward-to=fakeip match-subdomain=yes name=showip.net type=FWD
```

Скрипт-генератор списков в DNS-static:
> 💡 Скрипт скачивает с гитхаба нужные рулсэты и конвертирует в записи DNS-static. Название нужных рулсэтов выбираем по ссылке https://github.com/MetaCubeX/meta-rules-dat/tree/meta/geo/geosite и вставляем в переменную "rulesetList" скрипта.

<details>
<summary> 📜 Скрипт</summary>

```
/system script
add dont-require-permissions=no name=geosite source=":local rulesetList {\"youtube\";\"google-deepmind\";\"openai\";\"netf\
    lix\";\"intel\";\"tmdb\";\"meta\";\"x\";\"telegram\";\"discord\"}\r\
    \n:local addressList \"\"\r\
    \n:global forwardTo \"fakeip\"\r\
    \n\r\
    \n:local processRuleset do={\r\
    \n    :global forwardTo\r\
    \n    :local ruleset \$1\r\
    \n\r\
    \n    :local oldEntries [/ip dns static find where comment=\$ruleset]\r\
    \n    :if ([:len \$oldEntries] > 0) do={\r\
    \n        /ip dns static remove \$oldEntries\r\
    \n    }\r\
    \n\r\
    \n    :local url (\"https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/refs/heads/meta/geo/geosite/\" . \$ruleset . \".list\")\r\
    \n    :local fileName (\"ruleset-\" . \$ruleset . \".txt\")\r\
    \n\r\
    \n    /tool fetch url=\$url dst-path=\$fileName mode=https keep-result=yes\r\
    \n\r\
    \n    :local content [/file get \$fileName contents]\r\
    \n    :local line \"\"\r\
    \n    :local char \"\"\r\
    \n    :local length [:len \$content]\r\
    \n    :local i 0\r\
    \n\r\
    \n    :while (\$i < \$length) do={\r\
    \n        :set char [:pick \$content \$i (\$i + 1)]\r\
    \n\r\
    \n        :if (\$char = \"\\r\") do={} else={\r\
    \n            :if (\$char = \"\\n\") do={\r\
    \n\r\
    \n                :if (([:len \$line] > 0) && ([:pick \$line 0 1] != \"#\")) do={\r\
    \n\r\
    \n                    :local matchSubdomain \"no\"\r\
    \n                    :local domainName \$line\r\
    \n\r\
    \n                    :if ([:pick \$line 0 1] = \"+\") do={\r\
    \n                        :set matchSubdomain \"yes\"\r\
    \n                        :set domainName [:pick \$domainName 1 [:len \$domainName]]\r\
    \n\r\
    \n                        :while ([:len \$domainName] > 0 && [:pick \$domainName 0 1] = \".\") do={\r\
    \n                            :set domainName [:pick \$domainName 1 [:len \$domainName]]\r\
    \n                        }\r\
    \n                    }\r\
    \n\r\
    \n                    :if ([:len \$domainName] > 0) do={\r\
    \n                        :if ([:len [/ip dns static find where name=\$domainName]] = 0) do={\r\
    \n                            /ip dns static add address-list=\$addressList forward-to=\$forwardTo match-subdomain=\$matchSubdomain name=\$domainName type=FWD comment=\$ruleset\r\
    \n                        } else={\r\
    \n                            :log info (\"[SKIP] \?\?\?\?\?\?\?\?: \" . \$domainName)\r\
    \n                        }\r\
    \n                    }\r\
    \n                }\r\
    \n\r\
    \n                :set line \"\"\r\
    \n            } else={\r\
    \n                :set line (\$line . \$char)\r\
    \n            }\r\
    \n        }\r\
    \n\r\
    \n        :set i (\$i + 1)\r\
    \n    }\r\
    \n\r\
    \n    :if ([:len \$line] > 0 && [:pick \$line 0 1] != \"#\") do={\r\
    \n\r\
    \n        :local matchSubdomain \"no\"\r\
    \n        :local domainName \$line\r\
    \n\r\
    \n        :if ([:pick \$line 0 1] = \"+\") do={\r\
    \n            :set matchSubdomain \"yes\"\r\
    \n            :set domainName [:pick \$domainName 1 [:len \$domainName]]\r\
    \n\r\
    \n            :while ([:len \$domainName] > 0 && [:pick \$domainName 0 1] = \".\") do={\r\
    \n                :set domainName [:pick \$domainName 1 [:len \$domainName]]\r\
    \n            }\r\
    \n        }\r\
    \n\r\
    \n        :if ([:len \$domainName] > 0) do={\r\
    \n            :if ([:len [/ip dns static find where name=\$domainName]] = 0) do={\r\
    \n                /ip dns static add address-list=\$addressList forward-to=\$forwardTo match-subdomain=\$matchSubdomain name=\$domainName type=FWD comment=\$ruleset\r\
    \n            } else={\r\
    \n                :log info (\"[SKIP] duplicate: \" . \$domainName)\r\
    \n            }\r\
    \n        }\r\
    \n    }\r\
    \n\r\
    \n    /file remove \$fileName\r\
    \n}\r\
    \n\r\
    \n:foreach r in=\$rulesetList do={\r\
    \n    \$processRuleset \$r\r\
    \n}"
```
</details>

1: Выполним скрипт, он создаст записи в dns-static:
```
/system/script/run geosite
```
2: Создадим планировщик который будет раз в день обновлять список:
```
/system scheduler
add interval=7d name=geosite on-event=geosite start-time=startup
```

# Encrypted Client Hello (ECH)
Иногда сайты с включенной технологией ECH перестают открываться, но если отключить/сломать эту технологию, то сайты начинают работать. К сожалению mihomo не умеет фильтровать dns запросы по типу записей (или я не понял как это делается). Эта технология работает через dns запросы и файрвол routeros может такие запросы ловить и дропать.
```
/ip/firewall/filter/add action=drop chain=forward comment="drop dns type65" content="\00A\00\01" disabled=no dst-address=10.10.10.2 dst-port=53 in-interface-list=LAN protocol=udp place-before=[find comment="defconf: drop all from WAN not DSTNATed"]
```
После добавления такого правила ECH перестаёт работать. Автор методики @Medium_csgo

# Сервисы которые работают по ip адресам.

Так как fakeip-роутинг работает только с доменами иногда требуется перенаправить ip адреса или целые подсети в mihomo, например для discord и telegram. Для этого:

1: Cоздадим отдельную таблицу маршрутизации:
```
/routing/table/add name=to_mihomo fib
```
2: с помошью mangle будем маркировать нужные нам соединения:
```
/ip firewall mangle
add action=mark-routing chain=prerouting connection-mark=to_mihomo in-interface-list=LAN new-routing-mark=to_mihomo
```
3: Исключим маркированные соединения из fasttrack:
```
:foreach i in=[/ip firewall filter find where (comment~"fasttrack" && !dynamic)] do={/ip firewall filter set $i connection-mark=no-mark}
```
4: Добавим маршрут для промаркированного трафика.
```
/ip/route/add dst-address=0.0.0.0/0 routing-table=to_mihomo gateway=10.10.10.2 comment="discord voice to mihomo"
```

# Голосовые вызовы Discord:

> 💡Cкрипт, будет скачивать адреслист с подсетями дискорда с сервиса https://iplist.opencck.org/:

<details>
<summary>📜 Скрипт</summary> 

```
/system script
add dont-require-permissions=no name=discord_voice source=\
    "/tool/fetch mode=https url=\"https://iplist.opencck.org/\?format=mikrotik&data=cidr4&site=discord.gg\" dst-path=/tmp1/discord_voice.rsc;\r\
    \nimport /tmp1/discord_voice.rsc"
```
</details>

1: Выполним скрипт, он создаст адрес лист discord_cidr4 с голосовыми подсетями дискорда:
```
/system/script/run discord_voice
```
2: Создадим планировщик который будет раз в день обновлять список:
```
/system scheduler
add interval=1d name=discord_voice on-event=discord_voice policy=ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon start-time=startup
```
3: Маркируем udp соединения на определённых портах к голосовым подсетям дискорда:
```
/ip firewall mangle
add action=mark-connection chain=prerouting comment="discord voice to mihomo" connection-mark=no-mark dst-address-list=discord_cidr4 dst-port=50000-50050 in-interface-list=LAN new-connection-mark=to_mihomo protocol=udp place-before=[find action=mark-routing]
```

# Telegram
> 💡Скрипт скачивает с гитхаба нужные рулсэты ip-адресов и конвертирует в адрес-листы. Название нужных рулсэтов выбираем по ссылке https://github.com/MetaCubeX/meta-rules-dat/tree/meta/geo/geoip и вставляем в переменную "rulesetList" скрипта. В примере все подсети telegram.

<details>
<summary>📜 Скрипт</summary>

```
/system script
add name=geoip source=":local rulesetList {\"telegram\"}\r\
    \n\r\
    \n:local processGeoIP do={:local ruleset \$1;\r\
    \n\r\
    \n    :local addressList \$ruleset\r\
    \n\r\
    \n    :local oldEntries [/ip firewall address-list find where list=\$addressList and comment=\$ruleset]\r\
    \n    :if ([:len \$oldEntries] > 0) do={\r\
    \n        /ip firewall address-list remove \$oldEntries\r\
    \n    }\r\
    \n\r\
    \n    :local url (\"https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/refs/heads/meta/geo/geoip/\" . \$ruleset . \".list\")\r\
    \n    :local fileName (\"geoip-\" . \$ruleset . \".txt\")\r\
    \n\r\
    \n    /tool fetch url=\$url dst-path=\$fileName mode=https keep-result=yes\r\
    \n\r\
    \n    :local content [/file get \$fileName contents]\r\
    \n    :local line \"\"\r\
    \n    :local char \"\"\r\
    \n    :local length [:len \$content]\r\
    \n    :local i 0\r\
    \n\r\
    \n    :while (\$i < \$length) do={\r\
    \n        :set char [:pick \$content \$i (\$i + 1)]\r\
    \n\r\
    \n        :if (\$char = \"\\r\") do={} else={\r\
    \n            :if (\$char = \"\\n\") do={\r\
    \n\r\
    \n                :if (([:len \$line] > 0) && ([:pick \$line 0 1] != \"#\") && ([:find \$line \":\"] = [:nothing])) do={\r\
    \n                    /ip firewall address-list add address=\$line list=\$addressList comment=\$ruleset\r\
    \n                }\r\
    \n\r\
    \n                :set line \"\"\r\
    \n            } else={\r\
    \n                :set line (\$line . \$char)\r\
    \n            }\r\
    \n        }\r\
    \n\r\
    \n        :set i (\$i + 1)\r\
    \n    }\r\
    \n\r\
    \n    :if (([:len \$line] > 0) && ([:pick \$line 0 1] != \"#\") && ([:find \$line \":\"] = [:nothing])) do={\r\
    \n        /ip firewall address-list add address=\$line list=\$addressList comment=\$ruleset\r\
    \n    }\r\
    \n\r\
    \n    /file remove \$fileName\r\
    \n}\r\
    \n\r\
    \n:foreach r in=\$rulesetList do={\r\
    \n    \$processGeoIP \$r\r\
    \n}"
```

</details>

1: Выполним скрипт
```
/system/script/run geoip
```
2: Создадим планировщик который будет раз в день обновлять список:
```
/system scheduler
add interval=1d name=geoip on-event=geoip start-time=startup
```
3: Правило маркировки соединений для telegram
```
/ip firewall mangle
add action=mark-connection chain=prerouting comment="telegram to_mihomo" connection-mark=no-mark disabled=no dst-address-list=telegram in-interface-list=LAN new-connection-mark=to_mihomo place-before=[find action=mark-routing]
```