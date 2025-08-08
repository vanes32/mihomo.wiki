# GEOSITE
Конвертирует рулсэты с доменами в правила DNS-static FWD
<details>
<summary>Скрипт Geosite</summary>

```
:local ruleset "openai"
:local addressList "to_mihomo"
:local forwardTo "google"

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
</details>



# GEOIP
Конвертирует рулсэты с ip адресами и подсетями в address-list`ы

<details>
<summary>Скрипт Geoip</summary>

```
:local ruleset "telegram"
:local addressList $ruleset

:local url ("https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/refs/heads/meta/geo/geoip/" . $ruleset . ".list")
:local fileName ("geoip-" . $ruleset . ".txt")

/tool fetch url=$url dst-path=$fileName mode=https keep-result=yes

:foreach i in=[/ip firewall address-list find where list=$addressList and comment=$ruleset] do={
    /ip firewall address-list remove $i
}

:local content [/file get $fileName contents]
:local line ""
:local char ""
:local length [:len $content]
:local i 0

:while ($i < $length) do={
    :set char [:pick $content $i ($i + 1)]

    :if ($char = "\r") do={} else={
        :if ($char = "\n") do={

            :if (([:len $line] > 0) && ([:pick $line 0 1] != "#") && ([:find $line ":"] = [:nothing])) do={
                /ip firewall address-list add address=$line list=$addressList comment=$ruleset
            }

            :set line ""
        } else={
            :set line ($line . $char)
        }
    }

    :set i ($i + 1)
}

:if (([:len $line] > 0) && ([:pick $line 0 1] != "#") && ([:find $line ":"] = [:nothing])) do={
    /ip firewall address-list add address=$line list=$addressList comment=$ruleset
}

/file remove $fileName
```
</details>