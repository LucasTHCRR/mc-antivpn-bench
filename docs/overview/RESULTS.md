# Anti-VPN plugins, measured.

*Published run · 13–17 December 2026 · Velocity*

6 unmodified plugins on the same server, with the same players and the same simulated detection services.

The same numbers as the [overview graphic](overview-dark.png), redrawn after each run. Bold marks the best value in each row.

## Stress test: 1,000 players join in 20 seconds

*Velocity · median of 3 rounds* · Players checked, by a detection service or the plugin's own list. Unchecked players got in without an answer or were cut off. Higher is better. Cut off: closed by the proxy after 30 s.

| Plugin | Result | Detail |
| --- | ---: | --- |
| Connection Guard v0.6.2 | **1,000 of 1,000** | decided within 1.5 s |
| FoxGate 1.2.0-pre12 | 753 of 1,000 | decided within 1.8 s · 247 unchecked |
| ProxyShield 3.1.0 | 740 of 1,000 | decided within 2.4 s · 260 unchecked · fast admit off (shipped: skips home networks in waves) |
| VPNGuard 1.2.0 | 10 of 1,000 | decided within 11.3 s · 990 unchecked |
| KauriVPN 1.10.1.1 | after join | lets everyone in, kicks later |
| AdvancedAntiVPN 2.31.8 | 452 of 1,000 | decided within 27.1 s · 548 unchecked · 552 cut off |

## Everyday joins

Same simulated services, same delays and free-tier limits for every plugin.

|   | Connection Guard v0.6.2 | FoxGate 1.2.0-pre12 | ProxyShield 3.1.0 | VPNGuard 1.2.0 | KauriVPN 1.10.1.1 | AdvancedAntiVPN 2.31.8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Single join, p95 | 290 ms | 588 ms | 984 ms | **287 ms** | after join | 420 ms |
| Repeat join, p50 | 2.5 ms | 303 ms | **1.7 ms** | **1.7 ms** | after join | 4.1 ms |
| Lookups, 100 same-IP joins | **1** | 5 | 2 | **1** | 2 | 300 |
| Players checked in the stress test | **1,000** | 753 | 740 | 10 | 479 | 452 |
| Start-up | 7.0 s | 9.4 s | 17.1 s | **6.7 s** | 6.9 s | 7.6 s |

## Load limit: joins a second until checks fail

*Velocity · 1 round* · Rising join rates, 10 s each, fresh players, 60 s rest; then halving to within 5/s. A rate works when 99 % get a decision, 99 % are checked and p95 stays under 5 s. Higher is better.

| Plugin | Result | Detail |
| --- | ---: | --- |
| Connection Guard v0.6.2 | **≥ 147/s** | no limit below what the test machine sends |
| FoxGate 1.2.0-pre12 | 40/s | breaks at 43/s: 32 of 430 unchecked |
| ProxyShield 3.1.0 | 58/s | breaks at 62/s: 16 of 620 unchecked · fast admit off (shipped: skips home networks in waves) |
| VPNGuard 1.2.0 | < 3/s | at 3/s: 30 of 30 unchecked, p95 10 s |
| KauriVPN 1.10.1.1 | 15/s | breaks at 18/s: 13 of 180 unchecked · checks after the join |
| AdvancedAntiVPN 2.31.8 | 6/s | breaks at 9/s: p95 6.6 s |
| *Test machine without a plugin* | 148/s | the most joins a second this runner sends |

## Detection and false positives

700 real addresses, as shipped, no API keys. Each number: addresses blocked.

|   | Connection Guard v0.7.0 | FoxGate 1.2.0-pre12 | ProxyShield 3.1.0 | VPNGuard 1.2.0 | KauriVPN 1.10.1.1 | AdvancedAntiVPN 2.31.8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| ***Should be blocked · higher is better*** | | | | | | |
| Commercial VPNs (260) | **260** | 193 | **260** | **260** | 239 | 36 |
| Newly added VPN servers (57) | **57** | 55 | **57** | 49 | 49 | 10 |
| VPNs over IPv6 (40) | **40** | 35 | **40** | 34 | 11 | 0 |
| Tor exits (27) | **27** | **27** | **27** | **27** | **27** | 7 |
| Public proxies (7) | **7** | **7** | **7** | **7** | 6 | 3 |
| **Blocked of 391** | **391** | 317 | **391** | 377 | 332 | 56 |
| ***Should get in · fewer refused is better*** | | | | | | |
| Home connections (148) | **0** | **0** | 2 | 5 | 7 | 0 |
| Home connections, IPv6 (60) | **0** | **0** | **0** | **0** | **0** | 0 |
| Mobile networks (100) | **0** | **0** | **0** | 1 | 3 | 0 |
| **Refused of 308** | **0** | **0** | 2 | 6 | 10 | 0 |
| ***Rates*** | | | | | | |
| True flags · bad addresses blocked | **100.0 %** | 81.1 % | **100.0 %** | 96.4 % | 84.9 % | 14.3 % |
| False flags · good players refused | **0.0 %** | **0.0 %** | 0.6 % | 1.9 % | 3.2 % | 0.0 % |
| ***Not graded · blocking these is a policy choice*** | | | | | | |
| Not an access network (tunnel, hosting, campus) (1) | 0 blocked | 0 blocked | 0 blocked | 0 blocked | 0 blocked | 0 blocked |

> Connection Guard v0.7.0, FoxGate 1.2.0-pre12, ProxyShield 3.1.0, VPNGuard 1.2.0, AdvancedAntiVPN 2.31.8 ask ProxyCheck without a key, as shipped. ProxyCheck answers 100 such lookups a day per server; each plugin ran on a server of its own, and after its 100 ProxyCheck answered it no more, as on a busy real server.  
> Not counted: 1 contested address whose label was shown not to hold when measured (datasets/contested.json, with the evidence).  
> KauriVPN 1.10.1.1 lets every player in and checks afterwards: its blocks are kicks of a player who is already on the server. Its join times are therefore shown as "after join".  

## When detection services fail

VPN and Tor still refused while every service fails this way.

|   | Connection Guard v0.6.2 | FoxGate 1.2.0-pre12 | ProxyShield 3.1.0 | VPNGuard 1.2.0 | KauriVPN 1.10.1.1 | AdvancedAntiVPN 2.31.8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Services healthy | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Services time out | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Rate limited (429) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Broken answers | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Cut-off answers | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Home login while timing out** | **2.1 s** | 2.3 s | 6.5 s | 5 s | after join | 3 s |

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
| Paper | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Folia | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Velocity | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| BungeeCord | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Installs cleanly | ✅ (4/4) | ✅ (4/4) | ✅ (4/4) | ❌ (3/4) | ❌ (3/4) | ❌ (3/4) |
| Blocks VPN and Tor out of the box | ✅ (4/4) | ✅ (4/4) | ✅ (4/4) | ❌ (0/4) | ❌ (3/4) | ❌ (0/4) |
| Upgrade keeps the operator's settings | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | – |
| Broken config reload stays protected | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | ❌ (1/2) | ✅ (2/2) | ❌ (1/2) |
| API keys never leak | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) | ✅ (2/2) |

## Detection services on their own

*838 addresses* · Score = 100 × (share caught − 3 × share refused) − 5 per second of median time. Each service at its own quota; hosting alone is not a hit. Flag rates of all addresses; unanswered counts as not flagged.

| Service | Score | VPN, Tor, proxies caught | True flags | Home and mobile refused | False flags | Answered | Median time | Access |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| zowi | **99.4** | 527/529 | 99.6 % | **0/309** | **0.0 %** | 838/838 | **49 ms** | keyless |
| PaperStream Intel | 99.1 | **529/529** | **100.0 %** | **0/309** | **0.0 %** | 838/838 | 176 ms | keyless |
| ipapi.is | 95.1 | 510/529 | 96.4 % | 1/309 | 0.3 % | 838/838 | 68 ms | key |
| Blackbox | 88.5 | 486/529 | 91.9 % | 3/309 | 1.0 % | 838/838 | 96 ms | keyless |
| ip-check.net | 86.9 | 483/529 | 91.3 % | 3/309 | 1.0 % | 838/838 | 303 ms | keyless |
| IP-API | 86.7 | 460/529 | 87.0 % | **0/309** | **0.0 %** | 838/838 | **49 ms** | keyless |
| VPNAPI | 83.6 | 481/529 | 90.9 % | 7/309 | 2.3 % | 838/838 | 105 ms | key |
| IPQuery | 82.1 | 440/529 | 83.2 % | **0/309** | **0.0 %** | 838/838 | 212 ms | keyless |
| IPHub | 80.2 | 432/529 | 81.7 % | **0/309** | **0.0 %** | 738/838 | 299 ms | key |
| IPLocate | 79.0 | 420/529 | 79.4 % | **0/309** | **0.0 %** | 838/838 | 76 ms | key |
| marvinmc.dev | 74.4 | 402/529 | 76.0 % | **0/309** | **0.0 %** | 738/838 | 322 ms | keyless |
| funkemunky (KauriVPN) | 72.6 | 434/529 | 82.0 % | 9/309 | 2.9 % | 838/838 | 139 ms | keyless |
| ProxyCheck | 67.6 | 360/529 | 68.1 % | **0/309** | **0.0 %** | 838/838 | 84 ms | key |
| GetIPIntel | 54.2 | 295/529 | 55.8 % | 1/309 | 0.3 % | 499/838 | 126 ms | key |
| iprisk.info | 19.5 | 107/529 | 20.2 % | 0/309 | 0.0 % | 738/838 | 138 ms | keyless |
| IP2Location.io | 16.1 | 87/529 | 16.4 % | 0/309 | 0.0 % | 838/838 | 70 ms | keyless |
| FreeIPAPI | 7.5 | 68/529 | 12.9 % | 0/309 | 0.0 % | 832/838 | 1.1 s | keyless |
| IPHunter | 0.0 | 0/529 | – | 0/309 | – | 0/838 | – | key |
| Negativity | 0.0 | 2/529 | 0.4 % | 0/309 | 0.0 % | 738/838 | 586 ms | keyless |
| rayzs.de | 0.0 | 0/529 | 0.0 % | 0/309 | 0.0 % | 838/838 | 133 ms | keyless |
| VPNDetection | 0.0 | 0/529 | – | 0/309 | – | 0/838 | – | key |
| ***Not ranked · the benchmark author's own service*** | | | | | | | | |
| Connection Guard Intel (see note) | not ranked | 526/529 | 99.4 % | 0/309 | 0.0 % | 838/838 | < 0.1 ms | local lists, no quota |

> Not counted: 35 Tor exits and 19 public proxies of the dataset that had left the Tor exit list or the proxy list by the start of a run shown here.  
> Own: Connection Guard Intel is the benchmark author's project and not ranked. Its VPN, Tor and proxy lists come from the same sources that label those addresses (proxies: monosans and proxifly, since 27 November 2026), so its numbers show coverage, not detection.  

---

Method, raw data and every log: github.com/gerolndnr/mc-antivpn-bench · runs 49114139344, 49114142235, 49114144943, 49114147747, 49114150657, 49114153441, 49788388137, 49985707894, 49985713647, 49985716482, 49985719319, 49985722072 · commit 7a76c36  
Bold marks the best value in each row. Results describe this setup and dataset, not every server.  
Conflict of interest: maintained by the author of Connection Guard.  
Other plugin authors can contest adapters and results (METHODOLOGY 10).  
