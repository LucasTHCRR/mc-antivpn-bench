# Anti-VPN plugins, measured.

*Run · 6–11 December 2026*

6 unmodified plugins on the same server, with the same players and the same simulated detection services.

The same numbers as the [overview graphic](overview-dark.png), redrawn after each run. Bold marks the best value in each row.

## Detection and false positives

837 real addresses, as shipped, no API keys. Each number: addresses blocked.

|   | Connection Guard v0.6.2 | FoxGate 1.2.0-pre12 | ProxyShield 3.1.0 | VPNGuard 1.2.0 | KauriVPN 1.10.1.1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| ***Should be blocked · higher is better*** | | | | | |
| Commercial VPNs (260) | **260** | 256 | **260** | **260** | 239 |
| Newly added VPN servers (49) | **49** | **49** | **49** | 44 | 42 |
| VPNs over IPv6 (40) | **40** | **40** | **40** | 35 | 16 |
| Tor exits (80) | **80** | **80** | **80** | 75 | 76 |
| Public proxies (100) | **100** | **100** | **100** | 83 | 67 |
| **Blocked of 529** | **529** | 525 | **529** | 497 | 440 |
| ***Should get in · fewer refused is better*** | | | | | |
| Home connections (148) | **0** | **0** | 1 | 1 | 4 |
| Home connections, IPv6 (60) | **0** | **0** | **0** | **0** | 3 |
| Mobile networks (98) | **0** | **0** | **0** | 2 | 3 |
| **Refused of 306** | **0** | **0** | 1 | 3 | 10 |
| ***Rates*** | | | | | |
| True flags · bad addresses blocked | **100.0 %** | 99.2 % | **100.0 %** | 94.0 % | 83.2 % |
| False flags · good players refused | **0.0 %** | **0.0 %** | 0.3 % | 1.0 % | 3.3 % |
| ***Not graded · blocking these is a policy choice*** | | | | | |
| Not an access network (tunnel, hosting, campus) (2) | 0 blocked | 0 blocked | 0 blocked | 0 blocked | 0 blocked |

> Connection Guard v0.6.2, FoxGate 1.2.0-pre12, ProxyShield 3.1.0, VPNGuard 1.2.0 ask ProxyCheck without a key, as shipped. ProxyCheck answers 100 such lookups a day per server; each plugin ran on a server of its own, and after its 100 ProxyCheck answered it no more, as on a busy real server.  
> Not counted: 1 contested address whose label was shown not to hold when measured (datasets/contested.json, with the evidence).  
> KauriVPN 1.10.1.1 lets every player in and checks afterwards: its blocks are kicks of a player who is already on the server. Its join times are therefore shown as "after join".  

## When detection services fail

VPN and Tor still refused while every service fails this way.

|   | Connection Guard v0.6.2 | FoxGate 1.2.0-pre12 | ProxyShield 3.1.0 | VPNGuard 1.2.0 | KauriVPN 1.10.1.1 | AdvancedAntiVPN 2.31.8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Services healthy | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Services time out | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Rate limited (429) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Broken answers | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Cut-off answers | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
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
| Paper | ✅ | ✅ | ✅ | ✅ | ❌ | – |
| Folia | ✅ | ✅ | ✅ | ❌ | ❌ | – |
| Velocity | ✅ | ✅ | ✅ | ✅ | ❌ | – |
| BungeeCord | ✅ | ✅ | ✅ | ✅ | ❌ | – |
| Installs cleanly | ✅ (4/4) | ✅ (4/4) | ✅ (4/4) | ❌ (3/4) | ❌ (3/4) | – |
| Blocks VPN and Tor out of the box | ✅ (4/4) | ✅ (4/4) | ✅ (4/4) | ❌ (0/4) | ❌ (0/4) | – |
| Upgrade keeps the operator's settings | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | – |
| Broken config reload stays protected | ✅ (2/2) | ❌ (0/2) | ✅ (2/2) | ❌ (1/2) | – | – |
| API keys never leak | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | – |

## Detection services on their own

*827 addresses* · Score = 100 × (share caught − 3 × share refused) − 5 per second of median time. Each service at its own quota; hosting alone is not a hit. Flag rates of all addresses; unanswered counts as not flagged.

| Service | Score | VPN, Tor, proxies caught | True flags | Home and mobile refused | False flags | Answered | Median time | Access |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Connection Guard Intel (own, see note) | **100.0** | **520/520** | **100.0 %** | **0/307** | **0.0 %** | 827/827 | **< 0.1 ms** | **local lists, no quota** |
| zowi | 96.8 | 506/520 | 97.3 % | **0/307** | **0.0 %** | 827/827 | 111 ms | keyless |
| IP-API | 89.4 | 466/520 | 89.6 % | **0/307** | **0.0 %** | 827/827 | 37 ms | keyless |
| Blackbox | 88.5 | 502/520 | 96.5 % | 7/307 | 2.3 % | 826/827 | 236 ms | keyless |
| IPQuery | 87.3 | 459/520 | 88.3 % | **0/307** | **0.0 %** | 827/827 | 202 ms | keyless |
| PaperStream Intel | 79.9 | 433/520 | 83.3 % | 1/307 | 0.3 % | 827/827 | 469 ms | keyless |
| marvinmc.dev | 73.5 | 395/520 | 76.0 % | **0/307** | **0.0 %** | 727/827 | 491 ms | keyless |
| iprisk.info | 16.8 | 93/520 | 17.9 % | 0/307 | 0.0 % | 727/827 | 211 ms | keyless |
| IP2Location.io | 15.6 | 84/520 | 16.2 % | 0/307 | 0.0 % | 827/827 | 120 ms | keyless |
| ProxyCheck | 10.6 | 63/520 | 12.1 % | 0/307 | 0.0 % | 100/827 | 298 ms | keyless |
| IPLocate | 4.9 | 27/520 | 5.2 % | 0/307 | 0.0 % | 50/827 | 67 ms | keyless |
| FreeIPAPI | 0.0 | 0/520 | 0.0 % | 0/307 | 0.0 % | 824/827 | 3.7 s | keyless |
| Negativity | 0.0 | 0/520 | 0.0 % | 1/307 | 0.3 % | 727/827 | 768 ms | keyless |
| rayzs.de | 0.0 | 0/520 | 0.0 % | 0/307 | 0.0 % | 827/827 | 207 ms | keyless |
| funkemunky (KauriVPN) | unavailable | 0/520 | – | 0/307 | – | 0/827 | – | keyless |
| ip-check.net | unavailable | 0/520 | – | 0/307 | – | 0/827 | – | keyless |

> Not counted: 32 Tor exits and 20 public proxies of the dataset that had left the Tor exit list or the proxy list by the start of a run shown here.  
> Own: Connection Guard Intel is the benchmark author's project. Its VPN, Tor and proxy lists come from the same sources that label those addresses (proxies: monosans and proxifly, since 27 November 2026), so those numbers show coverage.  

---

Method, raw data and every log: github.com/gerolndnr/mc-antivpn-bench · runs 47620511858, 47620513706, 47620515196, 47620516777, 48804681413, 48804684736, 48804689012, 48804694070, 48804698160 · commit 0379191  
Bold marks the best value in each row. Results describe this setup and dataset, not every server.  
Conflict of interest: maintained by the author of Connection Guard.  
Other plugin authors can contest adapters and results (METHODOLOGY 10).  
