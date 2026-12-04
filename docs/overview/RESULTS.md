# Anti-VPN plugins, measured.

*Run · 4 December 2026*

5 unmodified plugins on the same server, with the same players and the same simulated detection services.

The same numbers as the [overview graphic](overview-dark.png), redrawn after each run. Bold marks the best value in each row.

## Detection and false positives

828 real addresses, as shipped, no API keys. Each number: addresses blocked.

|   | Connection Guard v0.6.2 | FoxGate 1.2.0-pre12 | ProxyShield 3.1.0 | VPNGuard 1.2.0 | KauriVPN 1.10.1.1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| ***Should be blocked · higher is better*** | | | | | |
| Commercial VPNs (260) | **260** | 257 | **260** | 259 | 233 |
| Newly added VPN servers (40) | **40** | **40** | **40** | **40** | **40** |
| VPNs over IPv6 (40) | **40** | 39 | **40** | 33 | 13 |
| Tor exits (80) | **80** | **80** | **80** | 79 | 79 |
| Public proxies (100) | **100** | **100** | **100** | 97 | 66 |
| **Blocked of 520** | **520** | 516 | **520** | 508 | 431 |
| ***Should get in · fewer refused is better*** | | | | | |
| Home connections (149) | **0** | 1 | 1 | 1 | 6 |
| Home connections, IPv6 (60) | **1** | **1** | 2 | 3 | 3 |
| Mobile networks (98) | **1** | **1** | **1** | **1** | 3 |
| **Refused of 307** | **2** | 3 | 4 | 5 | 12 |
| ***Rates*** | | | | | |
| True flags · bad addresses blocked | **100.0 %** | 99.2 % | **100.0 %** | 97.7 % | 82.9 % |
| False flags · good players refused | **0.7 %** | 1.0 % | 1.3 % | 1.6 % | 3.9 % |
| ***Not graded · blocking these is a policy choice*** | | | | | |
| Not an access network (tunnel, hosting, campus) (1) | 0 blocked | 0 blocked | 0 blocked | 0 blocked | 0 blocked |

> Connection Guard v0.6.2, FoxGate 1.2.0-pre12, ProxyShield 3.1.0, VPNGuard 1.2.0 ask ProxyCheck without a key, as shipped. ProxyCheck answers 100 such lookups a day per server; each plugin ran on a server of its own, and after its 100 ProxyCheck answered it no more, as on a busy real server.  
> Not counted: 1 contested address whose label was shown not to hold when measured (datasets/contested.json, with the evidence).  
> KauriVPN 1.10.1.1 lets every player in and checks afterwards: its blocks are kicks of a player who is already on the server. Its join times are therefore shown as "after join".  

---

Method, raw data and every log: github.com/gerolndnr/mc-antivpn-bench · runs 47342723605, 47342727578, 47342732200, 47342736649, 47342741573  
Bold marks the best value in each row. Results describe this setup and dataset, not every server.  
Conflict of interest: maintained by the author of Connection Guard.  
Other plugin authors can contest adapters and results (METHODOLOGY 10).  
