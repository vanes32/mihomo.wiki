# Пример конфигурации роутера:

Контейнер используется как dns-forwarder, отдаёт фейковые адреса из подсети 198.18.0.0/15, так называемые FAKEIP, которые будут перенаправляться в контейнер средствами RouterOS.
#
> :bulb: Использавание FAKEIP даёт следующие преимущества:
>   - Не нужно использовать mangle, экономит ресурсы.
>   - Можно использовать fasttrack, экономит ресурсы.
>   - Решается "проблема CDN" когда на одном ip адресе очень много доменов.
#

> :bulb: 
> - Пакет containers должен быть установлен и активирован в /system/device-mode. В примере использовался hap ax lite. Версия RouterOS 7.19.4 Mihomo 1.19.12
> - RouterOS сброшена до дефолтной конфигурации (не пустой конфиг).


1: Создаём виртуальный интерфейс для контейнера mihomo, назначаем адрес и шлюз:
```
/interface veth add address=10.10.10.2/24 gateway=10.10.10.1
```
2: Создаём бридж для контейнеров и добавляем в него виртуальные интерфейсы контейнеров:
```
/interface bridge add name=dockers
/interface bridge port add bridge=dockers interface=veth1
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
add key=GROUP name=mihomo value=youtube
add key=youtube_FILTER name=mihomo value="\F0\9F\87\B7\F0\9F\87\BA|warp"
add key=GLOBAL_EXCLUDE name=mihomo value="\F0\9F\87\B7\F0\9F\87\BA|warp"
```
> 💡 `тут используется регулярное выражение c emoji флага РФ (🇷🇺|warp), новый winbox отлично понимает emoji, старый не понимает`

5: создаём маунт для конфига AWG: (если требуется добавить AWG в список прокси, то следует поместить конфиг AWG в директорию /awg самого роутера и контейнер сам добавит AWG в список прокси.)
```
/container mounts
add dst=/root/.config/mihomo/awg name=awg src=/awg
```
6: Создаём контейнер:
```
/container
add envlist=mihomo interface=veth1 logging=yes mounts=awg start-on-boot=yes remote-image=ghcr.io/vanes32/mihomo/mihomo_env:latest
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
10: Выключим ipv6
```
/ipv6/settings/set disable-ipv6=yes
```
11: Добавим нужные домены в DNS-static нужными доменами:
```
/ip dns static
add forward-to=fakeip match-subdomain=yes name=showip.net type=FWD
```

# Скрипт-генератор списков в DNS-static:
- Скрипт скачивает с гитхаба нужные рулсэты и конвертирует из в записи DNS-static. Название нужных рулсэтов выбираем по ссылке https://github.com/MetaCubeX/meta-rules-dat/tree/meta/geo/geosite и вставляем в переменную "rulesetList" скрипта.
<details>
<summary>Скрипт</summary>

```
:local rulesetList {"youtube";"google-deepmind";"openai";"netflix";"intel";"tmdb";"meta";"x"}
:local addressList ""
:global forwardTo "fakeip"

:local processRuleset do={
    :global forwardTo
    :local ruleset $1

    :local oldEntries [/ip dns static find where comment=$ruleset]
    :if ([:len $oldEntries] > 0) do={
        /ip dns static remove $oldEntries
    }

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
                        :set domainName [:pick $domainName 1 [:len $domainName]]

                        :while ([:len $domainName] > 0 && [:pick $domainName 0 1] = ".") do={
                            :set domainName [:pick $domainName 1 [:len $domainName]]
                        }
                    }

                    :if ([:len $domainName] > 0) do={
                        :if ([:len [/ip dns static find where name=$domainName]] = 0) do={
                            /ip dns static add address-list=$addressList forward-to=$forwardTo match-subdomain=$matchSubdomain name=$domainName type=FWD comment=$ruleset
                        } else={
                            :log info ("[SKIP] Дубликат: " . $domainName)
                        }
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
            :set domainName [:pick $domainName 1 [:len $domainName]]

            :while ([:len $domainName] > 0 && [:pick $domainName 0 1] = ".") do={
                :set domainName [:pick $domainName 1 [:len $domainName]]
            }
        }

        :if ([:len $domainName] > 0) do={
            :if ([:len [/ip dns static find where name=$domainName]] = 0) do={
                /ip dns static add address-list=$addressList forward-to=$forwardTo match-subdomain=$matchSubdomain name=$domainName type=FWD comment=$ruleset
            } else={
                :log info ("[SKIP] duplicate: " . $domainName)
            }
        }
    }

    /file remove $fileName
}

:foreach r in=$rulesetList do={
    $processRuleset $r
}
```