# Anti-VPN plugins, measured.

*Run · 13–16 December 2026*

6 unmodified plugins on the same server, with the same players and the same simulated detection services.

The same numbers as the [overview graphic](overview-dark.png), redrawn after each run. Bold marks the best value in each row.

## Detection and false positives

846 real addresses, as shipped, no API keys. Each number: addresses blocked.

|   | Connection Guard v0.6.2 | FoxGate 1.2.0-pre12 | ProxyShield 3.1.0 | VPNGuard 1.2.0 | KauriVPN 1.10.1.1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| ***Should be blocked · higher is better*** | | | | | |
| Commercial VPNs (260) | **260** | 196 | **260** | **260** | 237 |
| Newly added VPN servers (57) | **57** | 52 | **57** | 52 | 51 |
| VPNs over IPv6 (40) | **40** | 33 | **40** | 33 | 15 |
| Tor exits (80) | **80** | **80** | **80** | 76 | 76 |
| Public proxies (100) | **100** | **100** | **100** | 80 | 62 |
| **Blocked of 537** | **537** | 461 | **537** | 501 | 441 |
| ***Should get in · fewer refused is better*** | | | | | |
| Home connections (148) | **0** | **0** | 5 | 4 | 6 |
| Home connections, IPv6 (60) | **0** | **0** | 1 | **0** | **0** |
| Mobile networks (100) | **0** | **0** | **0** | 2 | 4 |
| **Refused of 308** | **0** | **0** | 6 | 6 | 10 |
| ***Rates*** | | | | | |
| True flags · bad addresses blocked | **100.0 %** | 85.8 % | **100.0 %** | 93.3 % | 82.1 % |
| False flags · good players refused | **0.0 %** | **0.0 %** | 1.9 % | 1.9 % | 3.2 % |
| ***Not graded · blocking these is a policy choice*** | | | | | |
| Not an access network (tunnel, hosting, campus) (1) | 0 blocked | 0 blocked | 0 blocked | 0 blocked | 0 blocked |

> Connection Guard v0.6.2, FoxGate 1.2.0-pre12, ProxyShield 3.1.0, VPNGuard 1.2.0 ask ProxyCheck without a key, as shipped. ProxyCheck answers 100 such lookups a day per server; each plugin ran on a server of its own, and after its 100 ProxyCheck answered it no more, as on a busy real server.  
> Not counted: 1 contested address whose label was shown not to hold when measured (datasets/contested.json, with the evidence).  
> KauriVPN 1.10.1.1 lets every player in and checks afterwards: its blocks are kicks of a player who is already on the server. Its join times are therefore shown as "after join".  

## When detection services fail

VPN and Tor still refused while every service fails this way.

|   | Connection Guard v0.6.2 | FoxGate 1.2.0-pre12 | ProxyShield 3.1.0 | VPNGuard 1.2.0 | KauriVPN 1.10.1.1 | AdvancedAntiVPN 2.31.8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Services healthy | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Services time out | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Rate limited (429) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Broken answers | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Cut-off answers | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Home login while timing out** | **2.1 s** | 2.3 s | 6.5 s | 5 s | after join | – |

## Redis outage

Correct decisions in under 10 s while the shared cache is down.

|   | Connection Guard v0.6.2 | FoxGate 1.2.0-pre12 | ProxyShield 3.1.0 | VPNGuard 1.2.0 | KauriVPN 1.10.1.1 | AdvancedAntiVPN 2.31.8 |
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

*835 addresses* · Score = 100 × (share caught − 3 × share refused) − 5 per second of median time. Each service at its own quota; hosting alone is not a hit. Flag rates of all addresses; unanswered counts as not flagged.

| Service | Score | VPN, Tor, proxies caught | True flags | Home and mobile refused | False flags | Answered | Median time | Access |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Connection Guard Intel (own, see note) | **99.6** | 527/529 | 99.6 % | **0/306** | **0.0 %** | 835/835 | **< 0.1 ms** | **local lists, no quota** |
| PaperStream Intel | 99.1 | **528/529** | **99.8 %** | **0/306** | **0.0 %** | 835/835 | 136 ms | keyless |
| zowi | 97.4 | 517/529 | 97.7 % | **0/306** | **0.0 %** | 826/835 | 66 ms | keyless |
| Blackbox | 87.1 | 490/529 | 92.6 % | 5/306 | 1.6 % | 835/835 | 121 ms | keyless |
| IP-API | 85.9 | 455/529 | 86.0 % | **0/306** | **0.0 %** | 835/835 | 26 ms | keyless |
| ip-check.net | 85.3 | 489/529 | 92.4 % | 5/306 | 1.6 % | 835/835 | 448 ms | keyless |
| IPQuery | 80.5 | 429/529 | 81.1 % | **0/306** | **0.0 %** | 835/835 | 110 ms | keyless |
| funkemunky (KauriVPN) | 72.6 | 439/529 | 83.0 % | 10/306 | 3.3 % | 835/835 | 123 ms | keyless |
| marvinmc.dev | 72.2 | 400/529 | 75.6 % | 2/306 | 0.7 % | 735/835 | 292 ms | keyless |
| iprisk.info | 19.5 | 107/529 | 20.2 % | 0/306 | 0.0 % | 735/835 | 153 ms | keyless |
| IP2Location.io | 15.5 | 83/529 | 15.7 % | 0/306 | 0.0 % | 835/835 | 42 ms | keyless |
| IPLocate | 9.0 | 49/529 | 9.3 % | 0/306 | 0.0 % | 100/835 | 52 ms | keyless |
| ProxyCheck | 7.8 | 44/529 | 8.3 % | 0/306 | 0.0 % | 100/835 | 96 ms | keyless |
| FreeIPAPI | 6.3 | 63/529 | 11.9 % | 0/306 | 0.0 % | 763/835 | 1.1 s | keyless |
| Negativity | 0.0 | 0/529 | 0.0 % | 0/306 | 0.0 % | 735/835 | 596 ms | keyless |
| rayzs.de | 0.0 | 0/529 | 0.0 % | 0/306 | 0.0 % | 835/835 | 258 ms | keyless |

> Not counted: 35 Tor exits and 19 public proxies of the dataset that had left the Tor exit list or the proxy list by the start of a run shown here.  
> Own: Connection Guard Intel is the benchmark author's project. Its VPN, Tor and proxy lists come from the same sources that label those addresses (proxies: monosans and proxifly, since 27 November 2026), so those numbers show coverage.  

---

Method, raw data and every log: github.com/gerolndnr/mc-antivpn-bench · runs 49112244357, 49112246485, 49112248609, 49112250541, 49787091429, 49787095132, 49787099186, 49787103107, 49787107410 · commit 84a0f2b  
Bold marks the best value in each row. Results describe this setup and dataset, not every server.  
Conflict of interest: maintained by the author of Connection Guard.  
Other plugin authors can contest adapters and results (METHODOLOGY 10).  
