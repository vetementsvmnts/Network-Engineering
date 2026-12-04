<div align="center">

```
 ██████╗ ███████╗██████╗ ███████╗
██╔═══██╗██╔════╝██╔══██╗██╔════╝
██║   ██║███████╗██████╔╝█████╗  
██║   ██║╚════██║██╔═══╝ ██╔══╝  
╚██████╔╝███████║██║     ██║     
 ╚═════╝ ╚══════╝╚═╝     ╚═╝     
 D H C P   R E L A Y  ·  O S P F  ·  P A T
```

**Task 10 — Enterprise edge connectivity: DHCP Relay, OSPF default-route propagation, and Port Address Translation (NAT Overload) across a three-router topology**

[![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)](https://www.netacad.com/cisco-packet-tracer)
[![OSPF](https://img.shields.io/badge/Routing-OSPF%20Area%200-000000?style=for-the-badge)](#-cat-configurationmd)
[![PAT](https://img.shields.io/badge/NAT-PAT%20Overload-D93F0B?style=for-the-badge)](#-cat-configurationmd)
[![DHCP](https://img.shields.io/badge/DHCP-Relay%20%2B%20Central%20Server-6F42C1?style=for-the-badge)](#-cat-configurationmd)
[![Status](https://img.shields.io/badge/Result-ALL%20CHECKS%20PASS-00FF41?style=for-the-badge)](#-cat-resultsmd)
[![License: MIT](https://img.shields.io/badge/License-MIT-00FF41?style=for-the-badge)](../LICENSE)

</div>

---

## `~$ Abstract`

This lab documents the design, troubleshooting, verification, and validation of an **enterprise-style edge routing
and address translation architecture** built in Cisco Packet Tracer. Across three routers (**RouterA**,
**RouterB**, **RouterC**), addressing is centralised with **DHCP and a DHCP relay**, internal routes converge
through **OSPF Area 0**, a **default route is originated and propagated**, and the edge router performs **Port
Address Translation (PAT / NAT Overload)** so private RFC 1918 clients can reach an external network through a
single public interface.

It is written as an **engineering artifact**, not just a configuration dump: a real fault (a NAT binding pointing
at the wrong serial interface) was diagnosed from ICMP error behaviour, fixed, and re-verified. Every claim is
backed by CLI output and screenshots, so the result can be reproduced from the included `.pkt` file.

---

## `~$ cat brief.md`

**Objective:** Give two internal LAN clients dynamic addressing and end-to-end reachability to an external ISP
gateway (`209.165.200.226`), using OSPF for internal convergence, a propagated default route for exit traffic,
and PAT on the edge router to translate private source addresses.

**Environment:** Cisco Packet Tracer simulation. No production systems or live networks were involved.

| Item | Detail |
|---|---|
| Platform | Cisco Packet Tracer (Cisco 2911 edge router) |
| Services | DHCP (central server on RouterB), DHCP relay (RouterA), OSPF Area 0, default-route origination, PAT |
| Clients | PC1 `192.168.10.0/24`, PC2 `192.168.11.0/24` (both DHCP) |
| Upstream peer | RouterC (ISP simulation) at `209.165.200.226/30` |
| Verification | `show ip ospf neighbor`, `show ip route`, `show ip nat statistics`, `show ip nat translations`, `ipconfig /all`, `ping` |

---

## `~$ cat executive-summary.md`

> Internal clients get their addresses from a central DHCP server, learn the exit path through OSPF, and leave the
> network behind one translated public address.

| Field | Value |
|---|---|
| **Title** | Enterprise edge connectivity via DHCP relay, OSPF default routing, and PAT |
| **Outcome** | **PC1 and PC2 reach `209.165.200.226` with 0% packet loss** |
| **Edge gateway** | RouterB: DHCP server, OSPF neighbour, NAT inside/outside boundary |
| **Fault resolved** | NAT `outside` and `overload` still bound to `Serial0/3/1` while the WAN link was on `Serial0/2/0` |
| **Status** | Configured, fixed, verified, and saved with `write memory` |

---

## `~$ cat scope.md`

| In scope | Out of scope |
|---|---|
| DHCP addressing and relay for both LAN subnets | Real ISP or internet connectivity |
| OSPF adjacency and default-route propagation | Security hardening (ACL policy, AAA, port security) |
| PAT on the edge router and its statistics | IPv6 addressing |
| End-to-end ICMP reachability from PC1 and PC2 | Performance or load testing |

---

## `~$ cat topology.md`

| Device | Role | Interface | Address |
|:--|:--|:--|:--|
| **PC1** | Internal client (DHCP) | FastEthernet0 | `192.168.10.11/24`, gateway `192.168.10.1` |
| **PC2** | Internal client (DHCP) | FastEthernet0 | `192.168.11.11/24`, gateway `192.168.11.1` |
| **RouterA** | Internal distribution, LAN gateway, DHCP relay | Serial0/3/0 | `10.1.1.1/30` |
| **RouterB** | Edge gateway, DHCP server, OSPF, PAT | Gi0/0 | `192.168.20.1/24` (NAT inside) |
| | | Serial0/3/0 | `10.1.1.2/30` (NAT inside, link to RouterA) |
| | | Serial0/2/0 | `209.165.200.225/30` (NAT outside, WAN) |
| **RouterC** | External / ISP simulation | WAN | `209.165.200.226/30` |

<div align="center">
  <img src="Assets/DHCP%2C%20DNS%20and%20NAT-PAT-Overview.png" alt="Lab topology overview" width="90%">
  <br>
  <sub><b>Fig. 1</b> — Lab overview: PC1 and PC2, RouterA, RouterB, and the upstream RouterC</sub>
</div>

---

## `~$ cat methodology.md`

The lab moved from addressing to routing to translation, then verified each layer on its own before testing end to end.

| # | Step | Purpose |
|:--|:--|:--|
| 1 | Bring up serial links and assign addressing | Establish the RouterA to RouterB and RouterB to RouterC links |
| 2 | Configure DHCP pools on RouterB and relay on RouterA | Centralise addressing for both LAN subnets |
| 3 | Enable OSPF Area 0 and originate a default route | Converge internal routes and give clients an exit path |
| 4 | Define NAT inside/outside boundaries and PAT overload | Translate private sources to the WAN interface address |
| 5 | Verify each layer from the CLI | Confirm links, adjacency, routes, and NAT state independently |
| 6 | Ping the ISP gateway from PC1 and PC2 | Prove end-to-end reachability |
| 7 | Save configuration | `write memory` to commit to NVRAM |

---

## `~$ cat configuration.md`

Key configuration observed on **RouterB**, taken from the verification screenshots.

```
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.11.1 192.168.11.10
ip dhcp pool LAN10
 network 192.168.10.0 255.255.255.0
ip dhcp pool LAN11
 network 192.168.11.0 255.255.255.0
!
interface GigabitEthernet0/0
 ip address 192.168.20.1 255.255.255.0
 ip nat inside
interface Serial0/2/0
 ip address 209.165.200.225 255.255.255.252
 ip nat outside
interface Serial0/3/0
 ip address 10.1.1.2 255.255.255.252
 ip nat inside
!
router ospf 1
 network 10.1.1.0 0.0.0.3 area 0
 network 192.168.20.0 0.0.0.255 area 0
 default-information originate
!
ip nat inside source list NAT interface Serial0/2/0 overload
```

| Component | Design decision |
|:--|:--|
| **DHCP** | One central server on RouterB with a pool per LAN; the first ten addresses of each subnet are excluded for infrastructure |
| **DHCP relay** | RouterA forwards client broadcasts to RouterB, which is why PC1 reports `10.1.1.2` as its DHCP server |
| **OSPF** | Single area 0; RouterB advertises a default route so internal routers learn the exit |
| **PAT** | Overload on the WAN interface, so all internal hosts share `209.165.200.225` |

---

## `~$ cat results.md`

All functional requirements for DHCP addressing, OSPF routing, default-route propagation, and PAT were met.

| Component / Metric | Expected | Observed | Status |
|:--|:--|:--|:--:|
| WAN link (RouterB Se0/2/0) | up/up with `209.165.200.225/30` | up/up, `209.165.200.225` | ✅ Pass |
| Internal serial (RouterB Se0/3/0) | up/up with `10.1.1.2/30` | up/up, `10.1.1.2` | ✅ Pass |
| OSPF adjacency and default route | FULL state, `0.0.0.0/0` propagated | Neighbour `192.168.11.1` FULL, `S* 0.0.0.0/0` active | ✅ Pass |
| NAT interface boundaries | Inside: Gi0/0, Se0/3/0. Outside: Se0/2/0 | Confirmed in `show ip nat statistics` | ✅ Pass |
| PAT overload binding | Bound to Serial0/2/0 | `ip nat inside source list NAT interface Serial0/2/0 overload` | ✅ Pass |
| PC1 (`192.168.10.0/24`) connectivity | Replies from `209.165.200.226` | 4/4 replies, 0% loss | ✅ Pass |
| PC2 (`192.168.11.0/24`) connectivity | Replies from `209.165.200.226` | 4/4 replies, 0% loss | ✅ Pass |
| NAT translation accounting | Positive hit count matching ICMP traffic | Hits: 8, Expired translations: 8 after test pings | ✅ Pass |

---

## `~$ cat findings.md`

### Finding 1 — NAT bound to the wrong serial interface

Outbound ICMP initially returned `Request timed out.` even though the routing paths were valid. Inspection showed
that `ip nat outside` and the `overload` statement still referenced `Serial0/3/1`, while the physical WAN link ran
on `Serial0/2/0`. Packets left `Serial0/2/0` **without being translated**, so RouterC received untranslated
RFC 1918 sources (`192.168.10.x` / `192.168.11.x`) and had no return route to them.

### Finding 2 — ICMP error types isolate the fault layer

The change from `Destination host unreachable.` (returned by the local gateway `192.168.10.1` when no route
existed) to `Request timed out.` (outbound forwarding worked, but no return path or translation existed) placed the
fault at the **edge NAT boundary**, not in internal OSPF routing. Reading the error type saved time compared with
re-checking every layer.

### Finding 3 — PAT entries age out into the statistics counters

On Cisco IOS, dynamic ICMP PAT entries remain in `show ip nat translations` only briefly, then move into the
`Expired translations` counter in `show ip nat statistics` (`Hits: 8`, `Expired translations: 8`). Checking both
commands gives the active and the historical picture of translation activity.

---

## `~$ cat troubleshooting.md`

| Stage | Symptom | Meaning | Action |
|:--|:--|:--|:--|
| 1 | `Destination host unreachable.` from `192.168.10.1` | No route at the local gateway | Fix link and routing so the default route is learned |
| 2 | `Request timed out.` | Packets leave but never return | Check NAT boundary and overload binding |
| 3 | NAT referenced `Serial0/3/1` | Translation never triggered on `Serial0/2/0` | Rebind `ip nat outside` and `overload` to `Serial0/2/0` |
| 4 | `4/4` replies, `0% loss` | End-to-end path and translation working | Save with `write memory` |

**Illustrative correction pattern (IOS):**

```
interface Serial0/2/0
 ip nat outside
!
no ip nat inside source list NAT interface Serial0/3/1 overload
ip nat inside source list NAT interface Serial0/2/0 overload
```

---

## `~$ cat proof-of-concept.md`

> Run these on the lab topology. Replace nothing; the addressing is fixed by the design above.

**1. Interface and routing verification (RouterB).** Serial links are up/up, OSPF is FULL, and the default route is
present.

```
RouterB# show ip interface brief
RouterB# show ip ospf neighbor
RouterB# show ip route
```

<div align="center">
  <img src="Assets/1.%20Interface%20%26%20Routing%20Verification%20%28RouterB%29.png" alt="Interface and routing verification on RouterB" width="90%">
  <br>
  <sub><b>Fig. 2</b> — RouterB: serial interfaces up/up, OSPF neighbour FULL, and <code>S* 0.0.0.0/0</code> via <code>209.165.200.226</code></sub>
</div>

**2. NAT/PAT configuration and statistics (RouterB).** Inside and outside boundaries and the overload binding.

```
RouterB# show running-config | include nat|access-list NAT
RouterB# show ip nat statistics
```

<div align="center">
  <img src="Assets/2.NAT-PAT%20Configuration%20%26%20Statistics%20Verification%20%28RouterB%29.png" alt="NAT and PAT configuration and statistics on RouterB" width="90%">
  <br>
  <sub><b>Fig. 3</b> — RouterB: <code>ip nat inside source list NAT interface Serial0/2/0 overload</code> with Gi0/0 and Se0/3/0 inside, Se0/2/0 outside</sub>
</div>

**3. Additional supporting verification (RouterA, RouterB, PC1, PC2).** OSPF neighbour from RouterA's side, DHCP
state, and the client view.

```
RouterA# show ip ospf neighbor
RouterA# show ip dhcp binding
RouterA# show ip dhcp pool
```

<div align="center">
  <img src="Assets/3.%20Additional%20Supporting%20Verification%20Commands%20%28RouterA%2C%20RouterB%2C%20PC1%2C%20PC2%29.png" alt="Additional supporting verification commands across routers and PCs" width="90%">
  <br>
  <sub><b>Fig. 4</b> — Supporting evidence from RouterA, RouterB, and PC1: neighbour adjacency and NAT state cross-checked</sub>
</div>

**4. End-to-end reachability (PC1 and PC2).** The final test: both clients ping the ISP gateway.

```
C:\> ping 209.165.200.226
C:\> ipconfig /all
```

<div align="center">
  <img src="Assets/4.%20End-to-End%20Reachability%20Verification%20%28PC1%20and%20PC2%29.png" alt="End-to-end reachability from PC1 and PC2" width="90%">
  <br>
  <sub><b>Fig. 5</b> — PC1 and PC2 each receive 4/4 replies from <code>209.165.200.226</code> with 0% loss, on DHCP-assigned addresses</sub>
</div>

---

## `~$ cat impact.md`

| Area | Outcome |
|:--|:--|
| **Address conservation** | Many private hosts share one public IPv4 address through PAT |
| **Operational simplicity** | One DHCP server and one default route cover every internal subnet |
| **Resilience** | OSPF re-converges internal routes without manual static changes |
| **Troubleshooting** | ICMP error types and NAT counters give a fast route to the failing layer |
| **Scalability** | A new LAN needs a pool, a relay, and an OSPF network statement, not a redesign |

---

## `~$ cat conclusion.md`

The lab integrated centralised DHCP, dynamic OSPF routing with default-route advertisement, and PAT across a
multi-subnet enterprise topology. By aligning the physical serial interfaces, the OSPF default route, and the NAT
inside/outside boundaries on RouterB, multiple private subnets share a single public WAN interface
(`209.165.200.225`) with zero-loss reachability to `209.165.200.226`. Configurations were saved with
`write memory` and validated with the proof-of-concept evidence above.

---

## `~$ cat timeline.md`

| Stage | Action |
|:--|:--|
| Build | Topology, serial links, and addressing in Packet Tracer |
| Configure | DHCP and relay, OSPF with default-route origination, PAT |
| Diagnose | Timeouts traced to a NAT binding on the wrong serial interface |
| Fix | `ip nat outside` and `overload` rebound to `Serial0/2/0` |
| Verify | Link, adjacency, route, and NAT checks, then 0% loss pings from PC1 and PC2 |
| Commit | `write memory` |

---

## `~$ cat structure.md`

```
Network-Engineering/
└── Dynamic Routing (OSPF), DHCP Relay, and Port Address Translation Lab/
    ├── Assets/
    │   ├── DHCP, DNS and NAT-PAT-Overview.png                                       # Fig. 1  Topology overview
    │   ├── 1. Interface & Routing Verification (RouterB).png                        # Fig. 2  Interfaces, OSPF, routes
    │   ├── 2.NAT-PAT Configuration & Statistics Verification (RouterB).png          # Fig. 3  NAT/PAT config and stats
    │   ├── 3. Additional Supporting Verification Commands (RouterA, RouterB, PC1, PC2).png  # Fig. 4  Supporting checks
    │   └── 4. End-to-End Reachability Verification (PC1 and PC2).png                # Fig. 5  End-to-end pings
    ├── DHCP, DNS and NAT-PAT.pkt             # Packet Tracer lab file
    ├── DHCP,DNS & NAT-PAT.pdf                # Full written report
    └── README.MD                             # This file
```

---

## `~$ cat skills.md`

| Domain | Demonstrated |
|---|---|
| **Routing** | OSPF Area 0 adjacency, default-route origination and propagation |
| **Address services** | Central DHCP server, DHCP relay, excluded-address planning |
| **NAT** | PAT / NAT Overload, inside/outside boundary design, translation statistics |
| **Troubleshooting** | Fault isolation from ICMP error types, layer-by-layer CLI verification |
| **Documentation** | Evidence-backed reporting with reproducible commands and expected outcomes |

---

## `~$ References`

- [Cisco: Configuring Network Address Translation](https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/26704-nat-faq-00.html)
- [Cisco: Configuring OSPF](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_ospf/configuration/xe-16/iro-xe-16-book/iro-cfg.html)
- [RFC 1918: Address Allocation for Private Internets](https://datatracker.ietf.org/doc/html/rfc1918)
- [RFC 2131: Dynamic Host Configuration Protocol](https://datatracker.ietf.org/doc/html/rfc2131)

---

## `~$ contact --info`

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](#)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/vetementsvmnts)

---

<div align="center">

*This lab was performed in a Cisco Packet Tracer simulation for educational and portfolio purposes. No production
systems, live networks, or unauthorized targets were involved.*

</div>
