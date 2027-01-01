# Anti-VPN plugins, measured.

*Run · 20 December 2026 – 1 January 2027*

6 unmodified plugins on the same server, with the same players and the same simulated detection services.

The same numbers as the [overview graphic](overview-dark.png), redrawn after each run. Bold marks the best value in each row.

## Detection and false positives

838 real addresses, as shipped, no API keys. Each number: addresses blocked.

|   | Connection Guard v0.7.0 | FoxGate 1.2.0-pre12 | ProxyShield 3.1.0 | VPNGuard 1.2.0 | KauriVPN 1.10.1.1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| ***Should be blocked · higher is better*** | | | | | |
| Commercial VPNs (250) | **250** | 245 | **250** | **250** | 219 |
| Newly added VPN servers (60) | **60** | **60** | **60** | 43 | 40 |
| VPNs over IPv6 (40) | **40** | **40** | **40** | 35 | 13 |
| Tor exits (79) | **79** | **79** | **79** | 74 | 72 |
| Public proxies (100) | **100** | **100** | **100** | 77 | 55 |
| **Blocked of 529** | **529** | 524 | **529** | 479 | 399 |
| ***Should get in · fewer refused is better*** | | | | | |
| Home connections (149) | **0** | **0** | 2 | 1 | 6 |
| Home connections, IPv6 (60) | **0** | **0** | **0** | **0** | 1 |
| Mobile networks (100) | **0** | **0** | **0** | 2 | 3 |
| **Refused of 309** | **0** | **0** | 2 | 3 | 10 |
| ***Rates*** | | | | | |
| True flags · bad addresses blocked | **100.0 %** | 99.1 % | **100.0 %** | 90.5 % | 75.4 % |
| False flags · good players refused | **0.0 %** | **0.0 %** | 0.6 % | 1.0 % | 3.2 % |

> Connection Guard v0.7.0, FoxGate 1.2.0-pre12, ProxyShield 3.1.0, VPNGuard 1.2.0 ask ProxyCheck without a key, as shipped. ProxyCheck answers 100 such lookups a day per server; each plugin ran on a server of its own, and after its 100 ProxyCheck answered it no more, as on a busy real server.  
> Not counted: 1 Tor exit of the dataset that had left the Tor exit list or the proxy list by the start of a run shown here. Flagging them is neither right nor wrong any more.  
> Not counted: 1 contested address whose label was shown not to hold when measured (datasets/contested.json, with the evidence).  
> KauriVPN 1.10.1.1 lets every player in and checks afterwards: its blocks are kicks of a player who is already on the server. Its join times are therefore shown as "after join".  

## When detection services fail

VPN and Tor still refused while every service fails this way.

|   | Connection Guard v0.7.0 | FoxGate 1.2.0-pre12 | ProxyShield 3.1.0 | VPNGuard 1.2.0 | KauriVPN 1.10.1.1 | AdvancedAntiVPN 2.31.8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Services healthy | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ |
| Services time out | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Rate limited (429) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Broken answers | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Cut-off answers | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Home login while timing out** | **2.1 s** | 2 s | 6 s | 5 s | after join | – |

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

|   | Connection Guard v0.7.0 | FoxGate 1.2.0-pre12 | ProxyShield 3.1.0 | VPNGuard 1.2.0 | KauriVPN 1.10.1.1 | AdvancedAntiVPN 2.31.8 |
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

*849 addresses* · Score = 100 × (share caught − 3 × share refused) − 5 per second of median time. Each service at its own quota; hosting alone is not a hit. Flag rates of all addresses; unanswered counts as not flagged.

| Service | Score | VPN, Tor, proxies caught | True flags | Home and mobile refused | False flags | Answered | Median time | Access |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| PaperStream Intel | **99.8** | **540/540** | **100.0 %** | **0/309** | **0.0 %** | 849/849 | 48 ms | keyless |
| zowi | 98.1 | 533/540 | 98.7 % | **0/309** | **0.0 %** | 841/849 | 118 ms | keyless |
| Blackbox | 85.6 | 513/540 | 95.0 % | 9/309 | 2.9 % | 849/849 | 126 ms | keyless |
| ip-check.net | 82.8 | 502/540 | 93.0 % | 9/309 | 2.9 % | 849/849 | 280 ms | keyless |
| IP-API (earlier run, 20 Dec) | 80.4 | 441/535 | 82.4 % | 2/308 | 0.6 % | 843/843 | **25 ms** | keyless |
| IPQuery | 70.8 | 386/540 | 71.5 % | **0/309** | **0.0 %** | 849/849 | 135 ms | keyless |
| marvinmc.dev | 70.0 | 408/540 | 75.6 % | 3/309 | 1.0 % | 749/849 | 522 ms | keyless |
| funkemunky (KauriVPN) | 66.2 | 416/540 | 77.0 % | 7/309 | 2.3 % | 849/849 | 813 ms | keyless |
| IP2Location.io | 30.2 | 166/540 | 30.7 % | 0/309 | 0.0 % | 849/849 | 115 ms | keyless |
| iprisk.info | 17.4 | 100/540 | 18.5 % | 0/309 | 0.0 % | 749/849 | 216 ms | keyless |
| FreeIPAPI | 8.0 | 49/540 | 9.1 % | 0/309 | 0.0 % | 849/849 | 222 ms | keyless |
| ProxyCheck | 6.1 | 40/540 | 7.4 % | 0/309 | 0.0 % | 100/849 | 271 ms | keyless |
| IPLocate | 4.8 | 27/540 | 5.0 % | 0/309 | 0.0 % | 50/849 | 42 ms | keyless |
| Negativity | 0.0 | 0/540 | 0.0 % | 0/309 | 0.0 % | 749/849 | 755 ms | keyless |
| rayzs.de | 0.0 | 0/540 | – | 0/309 | – | 0/849 | – | keyless |
| ***Not ranked · the benchmark author's own service*** | | | | | | | | |
| Connection Guard Intel (see note) | not ranked | 537/540 | 99.4 % | 0/309 | 0.0 % | 849/849 | < 0.1 ms | local lists, no quota |

> Not counted: 38 Tor exits and 23 public proxies of the dataset that had left the Tor exit list or the proxy list by the start of a run shown here.  
> Earlier run: a service that was down in, or not part of, the newest run keeps its earlier result, counted on the addresses of that run.  
> Own: Connection Guard Intel is the benchmark author's project and not ranked. Its VPN, Tor and proxy lists come from the same sources that label those addresses (proxies: monosans and proxifly, since 27 November 2026), so its numbers show coverage, not detection.  

---

Method, raw data and every log: github.com/gerolndnr/mc-antivpn-bench · runs 50581441951, 52061725108, 52061727102, 52061729031, 52061731080, 53099367581, 53099370114, 53099372940, 53099375076, 53099377574 · commit abb892a, fe0a3cf  
Bold marks the best value in each row. Results describe this setup and dataset, not every server.  
Conflict of interest: maintained by the author of Connection Guard.  
Other plugin authors can contest adapters and results (METHODOLOGY 10).  
