#
- Контейнер создаёт tun-интерфейс в который можно направлять трафик средствами RouterOS. 
- Контейнер создаёт socks/http прокси на порту 1080.
- Поддерживает добавление ссылок на прокси и прокси-подписки через переменные.
- Может прочитать конфиг AmneziaWG из файла и добавить в список прокси.
- Можно добавлять несколько прокси/подписок и переключаться между ними в панельке (http://container_ip:9090/ui)
- Можно с помошью переменной менять тип прокси-группы чтобы автоматизировать выбор прокси.
- Можно с помошью переменной менять порядок прокси в прокси-группе.
- Умеет блокировать QUIC
- Умеет быть FAKE-DNS сервером
#
# Доступные переменные:
- LOG_LEVEL Доступные значения: silent, error, warning, info, debug (по умолчанию warning)
- LINK№ (LINK1 LINK2 итд)
- SUB_LINK№ (SUB_LINK1 SUB_LINK2 итд)
- GROUP_TYPE Доступные значения: select, url-test, fallback (по умолчанию select)
- GROUP_ORDER Меняет порядок прокси в группе, полезно при использовании GROUP_TYPE=fallback. Доступные значения: links,sub_link№,awg. Например при указании значения links,awg первыми в группе будут прокси добавленные ссылками в порядке добавления, затем AWG. Можно не указывать.
- INTERVAL Интервал проверки работоспособности прокси. (По умолчанию 120сек). Значение 0 отключает проверку.
- EXTERNAL_UI_URL (по умолчанию https://github.com/MetaCubeX/metacubexd/archive/refs/heads/gh-pages.zip)
- FAKEIP (С переменной FAKEIP=1 контейнер может выполнять роль dns-сервере на 53 порту, который на все запросы отдаёт фейковые адреса из подсети 198.18.0.0/15, так называемые FAKEIP.)
Использавание контейнера с переменной FAKEIP как dns-forwarder`а даёт преимущества: 
  - Не нужно использовать mangle, экономит ресурсы.
  - Можно использовать fasttrack, экономит ресурсы.
  - Решается "проблема CDN" когда на одном ip адресе очень много доменов.
#
# Пример конфигурации роутера c переменной FAKEIP=1:

- Пакет containers должен быть установлен и активирован в /system/device-mode. В примере использовался hap ax lite. Версия RouterOS 7.19.4 Mihomo 1.19.12
- RouterOS сброшена до дефолтной конфигурации (не пустой конфиг).
#
Записи в DNS-static будут создавать динамический address-list с ip адресами, которые будут перенаправляться в контейнер с mihomo.

1: Создадим tmpfs для временных файлов:
```
/disk add type=tmpfs tmpfs-max-size=50M
```
2: Задаём директорию для временных файлов:
```
/container config set tmpdir=/tmp1
```
3: Создаём виртуальный интерфейс для контейнера mihomo, назначаем адрес и шлюз:
```
/interface veth add address=10.10.10.2/24 gateway=10.10.10.1
```
4: Создаём бридж для контейнеров и добавляем в него виртуальные интерфейсы контейнеров:
```
/interface bridge add name=dockers
/interface bridge port add bridge=dockers interface=veth1
```
5: Назначаем адрес бридж интерфейсу:
```
/ip address add address=10.10.10.1/24 interface=dockers network=10.10.10.0
```
6: Создаём переменные с ссылками на прокси/подписки:
```
/container envs
add key=LINK1 name=mihomo value="vless://xxx"
add key=SUB_LINK1 name=mihomo value=https://xxxx
add key=FAKEIP name=mihomo value=1
```
7: создаём маунт для конфига AWG: (если требуется добавить AWG в список прокси, то следует поместить конфиг AWG в директорию /awg самого роутера и контейнер сам добавит AWG в список прокси.)
```
/container mounts
add dst=/root/.config/mihomo/awg name=awg src=/awg
```
8: Создаём контейнер:
```
/container
add envlist=mihomo interface=veth1 logging=yes mounts=awg start-on-boot=yes remote-image=ghcr.io/vanes32/mihomo/stupid_tun:latest
```
9: Создадим маршрут перенаправляющий адреса из подсети FAKEIP в контейнер:
```
/ip route
add disabled=no distance=1 dst-address=198.18.0.0/15 gateway=10.10.10.2
```
10: Создадим DNS-forwarder:
```
/ip dns forwarders
add dns-servers=10.10.10.2 name=fakeip verify-doh-cert=no
```
11: Увеличим размер DNS кэша чтобы влезало много DNS static записей:
```
/ip/dns/set cache-size=4096
```
12: Выключим ipv6
```
/ipv6/settings/set disable-ipv6=yes
```
13: Добавим нужные домены в DNS-static нужными доменами:
```
/ip dns static
add forward-to=fakeip match-subdomain=yes name=showip.net type=FWD
```

# Скрипт-генератор списков в DNS-static:
- Скрипт скачивает с гитхаба нужный рулсэт и конвертирует его в записи DNS-static. Название нужного рулсэт выбираем по ссылке https://github.com/MetaCubeX/meta-rules-dat/tree/meta/geo/geosite и вставляем в переменную "ruleset" скрипта.
```
:local ruleset "youtube"
:local addressList ""
:local forwardTo "fakeip"

:local url ("https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/refs/heads/meta/geo/geosite/" . $ruleset . ".list")
:local fileName ("ruleset-" . $ruleset . ".txt")

/tool fetch url=$url dst-path=$fileName mode=https keep-result=yes

:local content [/file get $fileName contents]
:local line ""
:local char ""
:local length [:len $content]
:local i 0


:while ($i < $length) do={
    :set char [:pick $content $i ($i + 1)]

    :if ($char = "\r") do={} else={
        :if ($char = "\n") do={

            :if (([:len $line] > 0) && ([:pick $line 0 1] != "#")) do={

                :local matchSubdomain "no"
                :local domainName $line

                :if ([:pick $line 0 1] = "+") do={
                    :set matchSubdomain "yes"
                    :set domainName [:pick $line 1 [:len $line]]


                    :while ([:len $domainName] > 0 && [:pick $domainName 0 1] = ".") do={
                        :set domainName [:pick $domainName 1 [:len $domainName]]
                    }
                }

                :if ([:len $domainName] > 0) do={
                    /ip dns static add address-list=$addressList forward-to=$forwardTo match-subdomain=$matchSubdomain name=$domainName type=FWD comment=$ruleset
                }
            }

            :set line ""
        } else={
            :set line ($line . $char)
        }
    }

    :set i ($i + 1)
}

:if ([:len $line] > 0 && [:pick $line 0 1] != "#") do={

    :local matchSubdomain "no"
    :local domainName $line

    :if ([:pick $line 0 1] = "+") do={
        :set matchSubdomain "yes"
        :set domainName [:pick $line 1 [:len $line]]

        :while ([:len $domainName] > 0 && [:pick $domainName 0 1] = ".") do={
            :set domainName [:pick $domainName 1 [:len $domainName]]
        }
    }

    :if ([:len $domainName] > 0) do={
        /ip dns static add address-list=$addressList forward-to=$forwardTo match-subdomain=$matchSubdomain name=$domainName type=FWD comment=$ruleset
    }
}

/file remove $fileName
```