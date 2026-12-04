<div align="center">

```
██╗██████╗ ██╗   ██╗ ██████╗ 
██║██╔══██╗██║   ██║██╔════╝ 
██║██████╔╝██║   ██║███████╗ 
██║██╔═══╝ ╚██╗ ██╔╝██╔═══██╗
██║██║      ╚████╔╝ ╚██████╔╝
╚═╝╚═╝       ╚═══╝   ╚═════╝ 
 D U A L - S T A C K  ·  S L A A C  ·  E U I - 6 4
```

**Task 11 — IPv6 addressing and dual-stack routing: IPv4 and IPv6 on one router across two segmented LANs, with SLAAC autoconfiguration on every host**

[![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)](https://www.netacad.com/cisco-packet-tracer)
[![IPv6](https://img.shields.io/badge/IPv6-Dual--Stack-000000?style=for-the-badge)](#-cat-configurationmd)
[![SLAAC](https://img.shields.io/badge/Autoconfig-SLAAC%20%2B%20EUI--64-6F42C1?style=for-the-badge)](#-cat-eui-64md)
[![Router](https://img.shields.io/badge/Router-Cisco%202911-D93F0B?style=for-the-badge)](#-cat-topologymd)
[![Status](https://img.shields.io/badge/Result-OBJECTIVES%20MET-00FF41?style=for-the-badge)](#-cat-resultsmd)
[![License: MIT](https://img.shields.io/badge/License-MIT-00FF41?style=for-the-badge)](../LICENSE)

</div>

---

## `~$ Abstract`

This lab documents the design, configuration, and verification of a **dual-stack IPv4/IPv6 network** built in Cisco
Packet Tracer. A single gateway router (**RouterA**, Cisco 2911) routes between two segmented LANs, **LAN-A** and
**LAN-B**, each served by its own access switch. IPv6 routing is enabled with `ipv6 unicast-routing`, both router
interfaces carry IPv4 and IPv6 addresses, and all six end hosts receive their IPv6 Global Unicast Address
automatically through **SLAAC** using **Modified EUI-64**.

It is written as an **engineering artifact**, not just a configuration dump: the EUI-64 derivation is worked by hand
and cross-checked against the host output, and the first-packet ARP / Neighbor Discovery delay seen in testing is
documented as it occurred rather than smoothed over.

---

## `~$ cat brief.md`

**Objective:** Run IPv4 and IPv6 side by side on a routed, two-subnet network, let hosts configure their own IPv6
addresses from Router Advertisements, and prove reachability to the gateway and across subnets.

**Environment:** Cisco Packet Tracer simulation. No production systems or live networks were involved.

| Item | Detail |
|---|---|
| Platform | Cisco Packet Tracer (Cisco 2911 router, two access switches) |
| Routing | Single router, directly connected subnets, `ipv6 unicast-routing` |
| Addressing | Static IPv4 on hosts, IPv6 via SLAAC (Automatic) |
| Segments | LAN-A `192.168.10.0/24` + `2001:db8:10::/64`, LAN-B `192.168.20.0/24` + `2001:db8:20::/64` |
| Hosts | PC1, PC2, ServerA (LAN-A) and ServerB, PC3, PC4 (LAN-B) |
| Verification | `show ipv6 interface brief`, `show ipv6 route`, `show ip interface brief`, `show ip route`, host IP configuration, `ping` |

---

## `~$ cat executive-summary.md`

> Two subnets, two protocol stacks, one gateway: hosts keep their IPv4 addresses and build their own IPv6 addresses
> from the router's advertised prefix.

| Field | Value |
|---|---|
| **Title** | Dual-stack IPv4/IPv6 routing with SLAAC across two LANs |
| **Gateway** | RouterA: Gi0/0 faces LAN-A, Gi0/1 faces LAN-B |
| **IPv6 prefixes** | `2001:db8:10::/64` (LAN-A), `2001:db8:20::/64` (LAN-B) |
| **Host autoconfiguration** | All six hosts derive a GUA from the advertised prefix using EUI-64 |
| **Outcome** | Both prefixes appear as connected routes; cross-subnet IPv4 pings succeed, with a first-packet delay while ARP resolves |
| **Status** | Configured, verified, and documented |

---

## `~$ cat scope.md`

| In scope | Out of scope |
|---|---|
| Dual-stack addressing on both router interfaces | Dynamic routing protocols (OSPFv2 / OSPFv3) |
| IPv6 SLAAC and EUI-64 on all end hosts | DHCPv6 (stateful) |
| Router and host verification, gateway and cross-subnet pings | First-hop redundancy (HSRP / VRRP) |
| Hand-worked EUI-64 derivation | ACL or firewall filtering between segments |

---

## `~$ cat topology.md`

| Device | Role | Segment | IPv4 | IPv6 |
|:--|:--|:--|:--|:--|
| **RouterA** (Gi0/0) | Gateway for LAN-A | LAN-A | `192.168.10.1/24` | `2001:db8:10::1/64`, link-local `fe80::1` |
| **RouterA** (Gi0/1) | Gateway for LAN-B | LAN-B | `192.168.20.1/24` | `2001:db8:20::1/64`, link-local `fe80::2` |
| **PC1** | Client | LAN-A | `192.168.10.10` | SLAAC |
| **PC2** | Client | LAN-A | `192.168.10.11` | SLAAC |
| **ServerA** | Server (renamed from Server0) | LAN-A | `192.168.10.12` | SLAAC |
| **ServerB** | Server | LAN-B | `192.168.20.10` | SLAAC |
| **PC3** | Client | LAN-B | `192.168.20.11` | SLAAC |
| **PC4** | Client | LAN-B | `192.168.20.12` | SLAAC |

<div align="center">
  <img src="Assets/01_topology_dual_stack_overview.png" alt="Dual-stack topology overview" width="90%">
  <br>
  <sub><b>Fig. 1</b> — Labeled topology: RouterA, SwitchA and SwitchB, LAN-A and LAN-B zones, gateway callouts, and host addresses</sub>
</div>

---

## `~$ cat concepts.md`

| Concept | Why it matters in this lab |
|:--|:--|
| **Dual-stack** | Keeps IPv4 reachability while adopting IPv6, without translation overhead |
| **Global Unicast (GUA)** | Routable addresses; `2001:db8::/32` is the documentation range used here |
| **Link-Local (LLA)** | `fe80::/64` on every IPv6 interface; used for Neighbor Discovery and as the default gateway |
| **Unique Local (ULA)** | `fc00::/7` (in practice `fd00::/8`) for private addressing; not used in this lab |
| **Multicast** | `ff00::/8` replaces IPv4 broadcast for Router Advertisements, Router Solicitation, and Neighbor Solicitation |
| **SLAAC** | The router advertises the `/64` prefix; each host builds its own interface ID |
| **Modified EUI-64** | 48-bit MAC split in half, `FFFE` inserted, 7th (U/L) bit flipped, giving a 64-bit interface ID |

---

## `~$ cat methodology.md`

| # | Step | Purpose |
|:--|:--|:--|
| 1 | Build the two-LAN topology and rename Server0 to ServerA | Segment hosts behind SwitchA and SwitchB |
| 2 | Enable `ipv6 unicast-routing` on RouterA | Allow the router to forward IPv6 and send Router Advertisements |
| 3 | Address Gi0/0 and Gi0/1 with IPv4, IPv6 GUA, and explicit link-local | Make the router the dual-stack gateway for both LANs |
| 4 | Set static IPv4 and gateway on all six hosts | Provide the IPv4 half of the dual stack |
| 5 | Set IPv6 to Automatic on all six hosts | Let each host derive its GUA through SLAAC and EUI-64 |
| 6 | Verify router interfaces and routing tables | Confirm up/up state and connected routes for both prefixes |
| 7 | Inspect host configuration and run gateway and cross-subnet pings | Prove addressing and reachability end to end |

---

## `~$ cat configuration.md`

RouterA configuration, reconstructed from the build steps and the verification output.

```
ipv6 unicast-routing
!
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 ipv6 address 2001:DB8:10::1/64
 ipv6 address FE80::1 link-local
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.0
 ipv6 address 2001:DB8:20::1/64
 ipv6 address FE80::2 link-local
 no shutdown
```

| Component | Design decision |
|:--|:--|
| **Explicit link-locals** | `fe80::1` and `fe80::2` replace auto-generated values, so hosts show a readable, stable default gateway |
| **Per-LAN /64** | Each LAN gets its own `/64`, the size SLAAC requires |
| **Host IPv4** | Static, with gateway `.10.1` on LAN-A and `.20.1` on LAN-B |
| **Host IPv6** | Automatic, so the host assigns its own GUA and learns `fe80::1` or `fe80::2` as gateway |

---

## `~$ cat eui-64.md`

Hand-worked derivation for **PC1** (`MAC 0090.2BC4.347A`) on the LAN-A prefix `2001:db8:10::/64`.

| Step | Operation | Result |
|:--|:--|:--|
| 1 | Write the MAC as bytes | `00:90:2B:C4:34:7A` |
| 2 | Split into OUI and device halves | `00902B` and `C4347A` |
| 3 | Insert `FFFE` in the middle | `00902B FFFE C4347A` |
| 4 | Flip the 7th (U/L) bit of the first byte: `00` to `02` | `02902B FFFE C4347A` |
| 5 | Group as an interface ID | `0290:2BFF:FEC4:347A` |
| 6 | Append to the prefix | `2001:db8:10:0:290:2bff:fec4:347a/64` |

The same method matches the other hosts' output: PC3 (`MAC 0040.0B7B.33B5`) yields interface ID
`0240:0BFF:FE7B:33B5`, and PC4 (`MAC 00E0.A35E.B410`) yields `02E0:A3FF:FE5E:B410`. Packet Tracer drops leading
zeros when it displays them, which is why PC1 reads `290:2BFF:FEC4:347A`.

---

## `~$ cat results.md`

| Component / Metric | Expected | Observed | Status |
|:--|:--|:--|:--:|
| RouterA Gi0/0 | up/up with IPv4 and IPv6 | up/up, `2001:DB8:10::1`, link-local `FE80::1` | ✅ Pass |
| RouterA Gi0/1 | up/up with IPv4 and IPv6 | up/up, `2001:DB8:20::1`, link-local `FE80::2` | ✅ Pass |
| IPv6 routing table | Both prefixes connected | 5 entries: `C` and `L` for each `/64`, plus `L FF00::/8` | ✅ Pass |
| IPv4 routing table | Both subnets connected | `C` and `L` for `192.168.10.0/24` and `192.168.20.0/24` | ✅ Pass |
| PC1 SLAAC (LAN-A) | GUA from `2001:db8:10::/64`, gateway `fe80::1` | `2001:DB8:10:0:290:2BFF:FEC4:347A/64`, gateway `FE80::1` | ✅ Pass |
| PC3 SLAAC (LAN-B) | GUA from `2001:db8:20::/64`, gateway `fe80::2` | `2001:DB8:20:0:240:BFF:FE7B:33B5/64`, gateway `FE80::2` | ✅ Pass |
| PC4 SLAAC (LAN-B) | GUA from `2001:db8:20::/64`, gateway `fe80::2` | `2001:DB8:20:0:2E0:A3FF:FE5E:B410/64`, gateway `FE80::2` | ✅ Pass |
| PC3 to `192.168.10.10` (cross-subnet), first run | Replies | 3/4 replies, first packet timed out (25% loss), TTL 127 | ⚠️ First-packet delay |
| PC3 to `192.168.10.10`, second run | Replies | 4/4 replies, 0% loss, TTL 127 | ✅ Pass |
| PC3 to `192.168.20.12` (same subnet) | Replies | 4/4 replies, 0% loss, TTL 128 | ✅ Pass |

---

## `~$ cat findings.md`

### Finding 1 — The first cross-subnet packet is lost while ARP resolves

The first ping from PC3 to `192.168.10.10` returned `Request timed out.` followed by three replies (3/4, 25% loss).
Repeating it gave 4/4 with 0% loss. The initial timeout is ARP resolving the next hop; IPv6 behaves the same way
while Neighbor Discovery builds its cache. Steady-state results are clean, but the first packet after a cold start
is not guaranteed.

### Finding 2 — TTL proves the path crossed the router

Replies from `192.168.10.10` arrived with TTL 127, while the same-subnet reply from `192.168.20.12` arrived with
TTL 128. The one-hop decrement shows the cross-subnet traffic was routed at Layer 3 by RouterA, and the same-subnet
traffic stayed inside one broadcast domain.

### Finding 3 — IPv6 hosts use link-local addresses as gateways

Hosts show `FE80::1` or `FE80::2` as their IPv6 default gateway, not the GUA. Link-locals handle the local hop, while
the GUAs (`2001:db8:10::/64` and `2001:db8:20::/64`) identify the subnets that are routed between. This is why
explicit link-locals on the router make the host output easy to read.

### Finding 4 — Both stacks are configured per interface, not per protocol

Each router interface carries IPv4 and IPv6 independently, and both tables show the same two directly connected
networks. Enabling `ipv6 unicast-routing` is what turns the router from an IPv6 host into an IPv6 gateway.

---

## `~$ cat proof-of-concept.md`

> The addressing is fixed by the design above; run these on the lab topology.

**1. Labeled topology.** See Fig. 1 under *topology*.

**2. Router IPv6 verification (RouterA).** Interfaces are up/up with both addresses, and both prefixes are
directly connected.

```
Router# show ipv6 interface brief
Router# show ipv6 route
```

<div align="center">
  <img src="Assets/02_router0_ipv6_interfaces_and_routes.png" alt="RouterA IPv6 interfaces and routes" width="90%">
  <br>
  <sub><b>Fig. 2</b> — RouterA: Gi0/0 and Gi0/1 up/up, GUAs and link-locals assigned, <code>C</code> and <code>L</code> routes for both <code>/64</code> prefixes</sub>
</div>

**3. Router IPv4 verification and configuration (RouterA).**

```
Router# show ip interface brief
Router# show ip route
Router# show running-config
```

<div align="center">
  <img src="Assets/03_router0_ipv4_and_running_config.png" alt="RouterA IPv4 verification and running configuration" width="90%">
  <br>
  <sub><b>Fig. 3</b> — RouterA: IPv4 interface and route checks alongside the running configuration</sub>
</div>

**4. Host SLAAC and IPv4 configuration.** Static IPv4 with an Automatic IPv6 address on both LANs.

<div align="center">
  <img src="Assets/04_pc1_slaac_and_ipv4_config.png" alt="PC1 SLAAC and IPv4 configuration" width="90%">
  <br>
  <sub><b>Fig. 4</b> — PC1 (LAN-A): IPv4 <code>192.168.10.10</code>, SLAAC address <code>2001:DB8:10:0:290:2BFF:FEC4:347A/64</code>, gateway <code>FE80::1</code></sub>
</div>

<div align="center">
  <img src="Assets/05_pc3_slaac_and_ipv4_config.png" alt="PC3 SLAAC and IPv4 configuration" width="90%">
  <br>
  <sub><b>Fig. 5</b> — PC3 (LAN-B): IPv4 <code>192.168.20.11</code>, SLAAC address <code>2001:DB8:20:0:240:BFF:FE7B:33B5/64</code>, gateway <code>FE80::2</code></sub>
</div>

**5. Gateway and cross-subnet reachability.**

```
C:\> ping 192.168.10.1
C:\> ping 2001:db8:10::1
C:\> ping 192.168.10.10
C:\> ping 192.168.20.12
```

<div align="center">
  <img src="Assets/06_pc1_to_gateway_ipv4_ipv6_ping.png" alt="PC1 pings to the gateway over IPv4 and IPv6" width="90%">
  <br>
  <sub><b>Fig. 6</b> — PC1 to its RouterA gateway over IPv4 and IPv6</sub>
</div>

<div align="center">
  <img src="Assets/07_cross_subnet_ipv4_pings_pc3_pc4.png" alt="Cross-subnet IPv4 pings from PC3 with PC4 configuration" width="90%">
  <br>
  <sub><b>Fig. 7</b> — PC3 cross-subnet and same-subnet pings (first-packet timeout, then clean replies), with PC4's SLAAC configuration</sub>
</div>

---

## `~$ cat impact.md`

| Area | Outcome |
|:--|:--|
| **Address space** | A `/64` per LAN removes the need for NAT-style address conservation |
| **Operations** | SLAAC removes per-host IPv6 assignment and needs no DHCPv6 server |
| **Migration** | Dual-stack lets IPv4 services keep working while IPv6 is introduced |
| **Troubleshooting** | TTL and ARP / ND behaviour show where a packet was routed or delayed |

---

## `~$ cat conclusion.md`

Dual-stack routing and SLAAC autoconfiguration worked across both subnets on RouterA. Both interfaces came up with
IPv4 and IPv6, both prefixes appeared as connected routes, every host derived a correct EUI-64 address, and
cross-subnet traffic succeeded once ARP resolved the next hop.

**Next steps for a production network:**

| Area | Direction |
|:--|:--|
| **Redundancy** | Add a second router with a first-hop redundancy protocol (HSRP or VRRP) |
| **Routing** | Introduce OSPFv2 and OSPFv3 for multi-router topologies |
| **Addressing** | Add DHCPv6 where stateful options (DNS, domain) are needed |
| **Security** | Apply ACLs or firewall filtering between segments, including IPv6 ND and RA protections |

---

## `~$ cat timeline.md`

| Stage | Action |
|:--|:--|
| Build | Two-LAN topology in Packet Tracer, Server0 renamed to ServerA |
| Configure | `ipv6 unicast-routing`, dual-stack addressing on Gi0/0 and Gi0/1 |
| Provision | Static IPv4 and Automatic IPv6 on all six hosts |
| Verify | Router tables, host configuration, gateway and cross-subnet pings |
| Document | EUI-64 derivation, screenshots, and this report |

---

## `~$ cat structure.md`

```
Network-Engineering/
└── IPv6 Addressing and Dual-Stack Routing/
    ├── Assets/
    │   ├── 01_topology_dual_stack_overview.png        # Fig. 1  Labeled topology
    │   ├── 02_router0_ipv6_interfaces_and_routes.png  # Fig. 2  RouterA IPv6 checks
    │   ├── 03_router0_ipv4_and_running_config.png     # Fig. 3  RouterA IPv4 and config
    │   ├── 04_pc1_slaac_and_ipv4_config.png           # Fig. 4  PC1 SLAAC
    │   ├── 05_pc3_slaac_and_ipv4_config.png           # Fig. 5  PC3 SLAAC
    │   ├── 06_pc1_to_gateway_ipv4_ipv6_ping.png       # Fig. 6  Gateway pings
    │   └── 07_cross_subnet_ipv4_pings_pc3_pc4.png     # Fig. 7  Cross-subnet pings
    ├── Documentation/
    │   └── IPv6 Addressing and Dual-Stack Routing.pdf # Full written report
    └── README.MD                                      # This file
```

---

## `~$ cat skills.md`

| Domain | Demonstrated |
|---|---|
| **IPv6** | GUA and link-local planning, `ipv6 unicast-routing`, SLAAC, Modified EUI-64 |
| **Dual-stack design** | Parallel IPv4 and IPv6 addressing on routed interfaces |
| **Verification** | Router table inspection, host configuration review, ping analysis (TTL, first-packet delay) |
| **Network segmentation** | Two LANs behind one gateway with separate prefixes |
| **Documentation** | Evidence-backed reporting with a worked derivation and honest test notes |

---

## `~$ References`

- [RFC 8200: Internet Protocol, Version 6 (IPv6) Specification](https://datatracker.ietf.org/doc/html/rfc8200)
- [RFC 4291: IP Version 6 Addressing Architecture](https://datatracker.ietf.org/doc/html/rfc4291)
- [RFC 4862: IPv6 Stateless Address Autoconfiguration](https://datatracker.ietf.org/doc/html/rfc4862)
- [RFC 3849: IPv6 Address Prefix Reserved for Documentation](https://datatracker.ietf.org/doc/html/rfc3849)

---

## `~$ contact --info`

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](#)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/vetementsvmnts)

---

<div align="center">

*This lab was performed in a Cisco Packet Tracer simulation for educational and portfolio purposes. No production
systems, live networks, or unauthorized targets were involved.*

</div>
