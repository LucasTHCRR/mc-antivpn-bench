# Anti-VPN plugins, measured.

*Run · 13–25 December 2026*

6 unmodified plugins on the same server, with the same players and the same simulated detection services.

The same numbers as the [overview graphic](overview-dark.png), redrawn after each run. Bold marks the best value in each row.

## Detection and false positives

849 real addresses, as shipped, no API keys. Each number: addresses blocked.

|   | Connection Guard v0.7.0 | FoxGate 1.2.0-pre12 | ProxyShield 3.1.0 | VPNGuard 1.2.0 | KauriVPN 1.10.1.1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| ***Should be blocked · higher is better*** | | | | | |
| Commercial VPNs (260) | **260** | 252 | **260** | 259 | 239 |
| Newly added VPN servers (60) | **60** | **60** | **60** | 46 | 41 |
| VPNs over IPv6 (40) | **40** | **40** | **40** | 32 | 17 |
| Tor exits (80) | **80** | **80** | **80** | 77 | 74 |
| Public proxies (100) | **100** | **100** | **100** | 65 | 56 |
| **Blocked of 540** | **540** | 532 | **540** | 479 | 427 |
| ***Should get in · fewer refused is better*** | | | | | |
| Home connections (149) | **0** | 5 | 4 | 1 | 3 |
| Home connections, IPv6 (60) | **0** | 1 | 1 | 2 | 1 |
| Mobile networks (100) | **0** | 1 | **0** | **0** | 3 |
| **Refused of 309** | **0** | 7 | 5 | 3 | 7 |
| ***Rates*** | | | | | |
| True flags · bad addresses blocked | **100.0 %** | 98.5 % | **100.0 %** | 88.7 % | 79.1 % |
| False flags · good players refused | **0.0 %** | 2.3 % | 1.6 % | 1.0 % | 2.3 % |

> Connection Guard v0.7.0, FoxGate 1.2.0-pre12, ProxyShield 3.1.0, VPNGuard 1.2.0 ask ProxyCheck without a key, as shipped. ProxyCheck answers 100 such lookups a day per server; each plugin ran on a server of its own, and after its 100 ProxyCheck answered it no more, as on a busy real server.  
> Not counted: 1 contested address whose label was shown not to hold when measured (datasets/contested.json, with the evidence).  
> KauriVPN 1.10.1.1 lets every player in and checks afterwards: its blocks are kicks of a player who is already on the server. Its join times are therefore shown as "after join".  

## When detection services fail

VPN and Tor still refused while every service fails this way.

|   | Connection Guard v0.7.0 | FoxGate 1.2.0-pre12 | ProxyShield 3.1.0 | VPNGuard 1.2.0 | KauriVPN 1.10.1.1 | AdvancedAntiVPN 2.31.8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Services healthy | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Services time out | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Rate limited (429) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Broken answers | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Cut-off answers | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Home login while timing out** | **2.1 s** | 2.3 s | 6.5 s | 5 s | after join | – |

## Redis outage

Correct decisions in under 10 s while the shared cache is down.

|   | Connection Guard v0.7.0 | FoxGate 1.2.0-pre12 | ProxyShield 3.1.0 | VPNGuard 1.2.0 | KauriVPN 1.10.1.1 | AdvancedAntiVPN 2.31.8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Up | ✅ | no Redis | ✅ | no Redis | no Redis | no Redis |
| Refused | ✅ | no Redis | ✅ | no Redis | no Redis | no Redis |
| Black-holed | ✅ | no Redis | ✅ | no Redis | no Redis | no Redis |
| Restored | ✅ | no Redis | ✅ | no Redis | no Redis | no Redis |
| Start while down | ✅ | no Redis | ✅ | no Redis | no Redis | no Redis |
| – not measured in this run |  |  |  |  |  |  |

## Platforms and release quality

Fixed VPN, Tor, home and mobile joins on every platform; counts are platforms passed.

|   | Connection Guard v0.6.2 | FoxGate 1.2.0-pre12 | ProxyShield 3.1.0 | VPNGuard 1.2.0 | KauriVPN 1.10.1.1 | AdvancedAntiVPN 2.31.8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Paper | ✅ | ✅ | ✅ | ✅ | ✅ | – |
| Folia | ✅ | ✅ | ✅ | ❌ | ❌ | – |
| Velocity | ✅ | ✅ | ✅ | ✅ | ✅ | – |
| BungeeCord | ✅ | ✅ | ✅ | ✅ | ✅ | – |
| Installs cleanly | ✅ (4/4) | ✅ (4/4) | ✅ (4/4) | ❌ (3/4) | ❌ (3/4) | – |
| Blocks VPN and Tor out of the box | ✅ (4/4) | ✅ (4/4) | ✅ (4/4) | ❌ (0/4) | ❌ (3/4) | – |
| Upgrade keeps the operator's settings | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | – |
| Broken config reload stays protected | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | ❌ (1/2) | ✅ (2/2) | – |
| API keys never leak | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | – |

## Detection services on their own

*845 addresses* · Score = 100 × (share caught − 3 × share refused) − 5 per second of median time. Each service at its own quota; hosting alone is not a hit. Flag rates of all addresses; unanswered counts as not flagged.

| Service | Score | VPN, Tor, proxies caught | True flags | Home and mobile refused | False flags | Answered | Median time | Access |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| PaperStream Intel | **99.6** | **537/537** | **100.0 %** | **0/308** | **0.0 %** | 845/845 | 77 ms | keyless |
| zowi | 99.3 | 535/537 | 99.6 % | **0/308** | **0.0 %** | 841/845 | 66 ms | keyless |
| Blackbox | 91.5 | 515/537 | 95.9 % | 4/308 | 1.3 % | 845/845 | 107 ms | keyless |
| ip-check.net | 86.7 | 498/537 | 92.7 % | 4/308 | 1.3 % | 844/845 | 424 ms | keyless |
| IP-API | 80.4 | 443/537 | 82.5 % | 2/308 | 0.6 % | 845/845 | **25 ms** | keyless |
| IPQuery | 74.7 | 404/537 | 75.2 % | **0/308** | **0.0 %** | 845/845 | 109 ms | keyless |
| marvinmc.dev | 72.9 | 410/537 | 76.4 % | 2/308 | 0.6 % | 745/845 | 292 ms | keyless |
| funkemunky (KauriVPN) | 65.3 | 416/537 | 77.5 % | 10/308 | 3.2 % | 830/845 | 490 ms | keyless |
| IP2Location.io | 24.7 | 144/537 | 26.8 % | 2/308 | 0.6 % | 845/845 | 41 ms | keyless |
| iprisk.info | 18.4 | 103/537 | 19.2 % | 0/308 | 0.0 % | 745/845 | 151 ms | keyless |
| IPLocate | 9.4 | 52/537 | 9.7 % | 0/308 | 0.0 % | 100/845 | 53 ms | keyless |
| FreeIPAPI | 7.5 | 55/537 | 10.2 % | 2/308 | 0.6 % | 845/845 | 151 ms | keyless |
| ProxyCheck | 6.8 | 39/537 | 7.3 % | 0/308 | 0.0 % | 100/845 | 98 ms | keyless |
| Negativity | 0.0 | 0/537 | 0.0 % | 0/308 | 0.0 % | 745/845 | 546 ms | keyless |
| rayzs.de | 0.0 | 0/537 | – | 0/308 | – | 0/845 | – | keyless |
| ***Not ranked · the benchmark author's own service*** | | | | | | | | |
| Connection Guard Intel (see note) | not ranked | 537/537 | 100.0 % | 0/308 | 0.0 % | 845/845 | < 0.1 ms | local lists, no quota |

> Not counted: 35 Tor exits and 19 public proxies of the dataset that had left the Tor exit list or the proxy list by the start of a run shown here.  
> Own: Connection Guard Intel is the benchmark author's project and not ranked. Its VPN, Tor and proxy lists come from the same sources that label those addresses (proxies: monosans and proxifly, since 27 November 2026), so its numbers show coverage, not detection.  

---

Method, raw data and every log: github.com/gerolndnr/mc-antivpn-bench · runs 49112246485, 50581436810, 50581440366, 50581441951, 51732541141, 51732544111, 51732546742, 51732549417, 51732552123 · commit fe0a3cf  
Bold marks the best value in each row. Results describe this setup and dataset, not every server.  
Conflict of interest: maintained by the author of Connection Guard.  
Other plugin authors can contest adapters and results (METHODOLOGY 10).  
