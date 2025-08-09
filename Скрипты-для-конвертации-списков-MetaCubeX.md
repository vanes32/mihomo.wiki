# GEOSITE
Конвертирует рулсэты с доменами в правила DNS-static FWD
<details>
<summary>Скрипт Geosite</summary>

```
:local rulesetList {"youtube";"google-deepmind"}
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
            :set domainName [:pick $line 1 [:len $domainName]]

            :while ([:len $domainName] > 0 && [:pick $domainName 0 1] = ".") do={
                :set domainName [:pick $domainName 1 [:len $domainName]]
            }
        }

        :if ([:len $domainName] > 0) do={
            /ip dns static add address-list=$addressList forward-to=$forwardTo match-subdomain=$matchSubdomain name=$domainName type=FWD comment=$ruleset
        }
    }

    /file remove $fileName
}

:foreach r in=$rulesetList do={
    $processRuleset $r
}
```
</details>