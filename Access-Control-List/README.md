<div align="center">

```
 █████╗  ██████╗██╗     
██╔══██╗██╔════╝██║     
███████║██║     ██║     
██╔══██║██║     ██║     
██║  ██║╚██████╗███████╗
╚═╝  ╚═╝ ╚═════╝╚══════╝
 S T A N D A R D  ·  E X T E N D E D  ·  H I T   C O U N T E R S
```

**Task 12 — IPv4 Access Control Lists: placement-aware standard and extended ACLs enforcing segmentation toward a server LAN across a three-router topology**

[![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)](https://www.netacad.com/cisco-packet-tracer)
[![Standard ACL](https://img.shields.io/badge/ACL-Standard%20%28Named%29-000000?style=for-the-badge)](#-cat-configurationmd)
[![Extended ACL](https://img.shields.io/badge/ACL-Extended%20%28Named%29-D93F0B?style=for-the-badge)](#-cat-configurationmd)
[![Routing](https://img.shields.io/badge/Routing-Static%20%2B%20Default-6F42C1?style=for-the-badge)](#-cat-topologymd)
[![Status](https://img.shields.io/badge/Result-POLICY%20ENFORCED-00FF41?style=for-the-badge)](#-cat-resultsmd)
[![License: MIT](https://img.shields.io/badge/License-MIT-00FF41?style=for-the-badge)](../LICENSE)

</div>

---

## `~$ Abstract`

This lab documents the design, implementation, testing, and verification of **IPv4 Access Control Lists** across a
multi-router Cisco Packet Tracer topology (**RouterA**, **RouterB**, **RouterC**) spanning five subnets. After
building end-to-end static routing and hosting HTTP, HTTPS, and DNS services on **Server-1** (`192.168.30.10`), two
policies were applied: a **standard ACL** on RouterC that blocks LAN-A from reaching Server-1, and a **named
extended ACL** on RouterB that lets LAN-B reach Server-1 for web and DNS only.

It is written as an **engineering artifact**, not just a configuration dump: each policy is justified by where it
is placed and in which direction, and each is proven by showing both the allowed and the denied behaviour from real
endpoints.

---

## `~$ cat brief.md`

**Objective:** Establish baseline connectivity to a server, then enforce two access policies with ACLs placed at the
correct router and direction, and prove the result with endpoint tests and hit counters.

**Environment:** Cisco Packet Tracer simulation. No production systems or live networks were involved.

| Item | Detail |
|---|---|
| Platform | Cisco Packet Tracer (three routers, access switches, PCs, printers, one server) |
| Routing | Static and default routes across RouterA, RouterB, and RouterC |
| Server services | HTTP, HTTPS, and DNS with a `Server1.lab` A record on Server-1 |
| Policy 1 | Standard ACL `BLOCK_LAN_A_TO_SERVER1`, outbound on RouterC Gi0/1 |
| Policy 2 | Extended ACL `PERMIT_WEB_DNS_SERVER1`, inbound on RouterB Gi0/1 |
| Verification | `ping`, `nslookup`, web access from endpoints, `show access-lists` hit counters |

---

## `~$ cat executive-summary.md`

> LAN-A is shut out of Server-1 entirely. LAN-B can reach it, but only for web and DNS.

| Field | Value |
|---|---|
| **Title** | Standard and extended ACL enforcement toward Server-1 |
| **Protected resource** | Server-1 at `192.168.30.10` (HTTP, HTTPS, DNS for `Server1.lab`) |
| **LAN-A policy** | All traffic to the Server-LAN denied by a standard ACL on RouterC |
| **LAN-B policy** | HTTP, HTTPS, and DNS permitted to Server-1; everything else to Server-1 denied |
| **Outcome** | PC-A is denied; PC-C resolves DNS but its ping to Server-1 is blocked |
| **Status** | Configured, tested, and saved |

---

## `~$ cat scope.md`

| In scope | Out of scope |
|---|---|
| Static routing and baseline reachability | Dynamic routing protocols |
| Standard ACL placement and direction | Stateful inspection or zone-based firewalls |
| Named extended ACL with port-level rules | IPv6 ACLs |
| Endpoint tests and `show access-lists` hit counters | ACL logging (not supported by this Packet Tracer image) |

---

## `~$ cat topology.md`

| Segment | Subnet | Hosts / role |
|:--|:--|:--|
| **LAN-A** | `192.168.10.0/24` | PC-A, PC-B, Printer-A (behind RouterA) |
| **LAN-B** | `192.168.20.0/24` | PC-C, PC-D, Printer-B (behind RouterB, Gi0/1) |
| **Server-LAN** | `192.168.30.0/24` | Server-1 `192.168.30.10` (behind RouterC, Gi0/1) |
| **WAN link 1** | `10.0.12.0/30` | RouterA to RouterB |
| **WAN link 2** | `10.0.23.0/30` | RouterB to RouterC |

<div align="center">
  <img src="Assets/ACL-LIST-Overview.png" alt="ACL lab topology overview" width="90%">
  <br>
  <sub><b>Fig. 1</b> — Topology overview: LAN-A, LAN-B, and the Server-LAN joined by RouterA, RouterB, and RouterC</sub>
</div>

---

## `~$ cat methodology.md`

| # | Step | Purpose |
|:--|:--|:--|
| 1 | Address router interfaces, add static and default routes, set endpoint IPs, gateways, and DNS | Build the routed baseline |
| 2 | Enable HTTP, HTTPS, and a `Server1.lab` A record on Server-1 | Give the ACLs real services to permit and deny |
| 3 | Ping Server-1 from endpoints before any ACL | Prove the path works so later failures are caused by the ACLs |
| 4 | Apply `BLOCK_LAN_A_TO_SERVER1` on RouterC Gi0/1 (out) | Block LAN-A near the destination |
| 5 | Apply `PERMIT_WEB_DNS_SERVER1` on RouterB Gi0/1 (in) | Filter LAN-B early, at its own gateway |
| 6 | Test HTTP, HTTPS, DNS (`nslookup`), and ICMP (`ping`) from PC-A and PC-C | Confirm allowed and denied flows |
| 7 | Inspect `show access-lists` counters and save configurations | Capture hit-counter evidence |

---

## `~$ cat configuration.md`

ACL configuration, reconstructed from the methodology and the verification output.

**RouterC: standard ACL, outbound toward Server-1**

```
ip access-list standard BLOCK_LAN_A_TO_SERVER1
 deny 192.168.10.0 0.0.0.255
 permit any
!
interface GigabitEthernet0/1
 ip access-group BLOCK_LAN_A_TO_SERVER1 out
```

**RouterB: named extended ACL, inbound from LAN-B**

```
ip access-list extended PERMIT_WEB_DNS_SERVER1
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq www
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq 443
 permit udp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq domain
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq domain
 deny ip 192.168.20.0 0.0.0.255 host 192.168.30.10
 permit ip any any
!
interface GigabitEthernet0/1
 ip access-group PERMIT_WEB_DNS_SERVER1 in
```

| Component | Design decision |
|:--|:--|
| **Standard ACL, outbound, at RouterC** | Standard ACLs match source only, so they belong near the destination; outbound keeps LAN-A's local traffic untouched |
| **Extended ACL, inbound, at RouterB** | Extended ACLs match protocol and port, so they belong near the source; inbound drops unwanted LAN-B traffic before it crosses the WAN |
| **Both TCP and UDP 53** | DNS normally uses UDP, with TCP for large responses and zone transfers |
| **Trailing `permit ip any any`** | Stops the implicit deny from dropping unrelated traffic on the interface |

---

## `~$ cat results.md`

| Test | Source | Expected | Observed | Status |
|:--|:--|:--|:--|:--:|
| Baseline ping to `192.168.30.10`, first run | PC-A | Replies | 1/4 replies (75% loss), three timeouts, then a reply with TTL 125 | ⚠️ First-packet delay |
| Baseline ping, second run | PC-A | Replies | 4/4 replies, 0% loss, TTL 125 | ✅ Pass |
| Ping to `192.168.30.10` after the standard ACL | PC-A | Denied | `Destination host unreachable` from `10.0.23.2`, 100% loss, repeated twice | ✅ Blocked |
| `nslookup Server1.lab` | PC-C | Resolves | Server `192.168.30.10`, answer `server1.lab` = `192.168.30.10` | ✅ Permitted |
| Ping to `192.168.30.10` after the extended ACL | PC-C | Denied | `Destination host unreachable` from `192.168.20.1`, 100% loss | ✅ Blocked |
| DNS rule hit counters | RouterB | UDP rule increments | UDP 53 rule incremented, TCP 53 rule stayed at zero | ✅ Pass |

---

## `~$ cat findings.md`

### Finding 1 — Placement and direction decide what an ACL can do

The standard ACL sits **outbound on RouterC Gi0/1**, next to Server-1, so it blocks LAN-A traffic toward the server
without touching LAN-A's own local traffic. The extended ACL sits **inbound on RouterB Gi0/1**, so LAN-B's
unwanted traffic is filtered early, before it crosses downstream links. This follows the usual guidance: standard
ACLs near the destination, extended ACLs near the source.

### Finding 2 — Normal DNS lookups only exercise the UDP rule

`nslookup` queries use UDP port 53, which incremented the UDP DNS rule on RouterB. The TCP port 53 rule stayed at
zero because TCP fallback and zone transfers were never triggered by a basic lookup. A zero counter on a permit rule
is therefore not a misconfiguration; it can simply mean that traffic type was never sent.

### Finding 3 — The `log` keyword is not supported by this IOS image

Appending `log` to the `deny ip` line produced `% Invalid input detected at '^' marker` in this Packet Tracer
build, so the deny was configured without it. On real IOS, adding `log` is a worthwhile way to see which flows are
being blocked.

### Finding 4 — The trailing permit prevents collateral damage

The implicit `deny any` at the end of every ACL would drop all other traffic crossing RouterB Gi0/1. Ending
`PERMIT_WEB_DNS_SERVER1` with `permit ip any any` keeps everything outside the restricted LAN-B to Server-1 pair
flowing.

### Finding 5 — ICMP error source shows which router enforced the policy

PC-A's blocked pings were answered from `10.0.23.2` (an address on the RouterB to RouterC link), while PC-C's were
answered from `192.168.20.1`, its own gateway on RouterB. Reading the reporting address shows how far a packet got
before the ACL stopped it.

---

## `~$ cat proof-of-concept.md`

> Run these on the lab topology. Test before applying the ACLs, then again after.

**1. Routing baseline.**

```
Router# show ip interface brief
Router# show ip route
```

<div align="center">
  <img src="Assets/1.%20Interface%20%26%20Routing%20Verification%20%28RouterB%29.png" alt="Interface and routing verification" width="90%">
  <br>
  <sub><b>Fig. 2</b> — Interface and routing verification on RouterB</sub>
</div>

**2. Pre-ACL baseline reachability (PC-A).** The path to Server-1 works before any policy is applied.

```
C:\> ping 192.168.30.10
```

<div align="center">
  <img src="Assets/2-Pre-ACL%20baseline%20ping-Successful.png" alt="Pre-ACL baseline ping from PC-A" width="90%">
  <br>
  <sub><b>Fig. 3</b> — PC-A baseline: first run loses packets while ARP resolves, second run gets 4/4 replies (TTL 125)</sub>
</div>

**3. Standard ACL blocking (PC-A).** LAN-A is denied after `BLOCK_LAN_A_TO_SERVER1` is applied.

<div align="center">
  <img src="Assets/3-Blocked%20traffic%20from%20LAN-A%20to%20Server-1.png" alt="Blocked traffic from LAN-A to Server-1" width="90%">
  <br>
  <sub><b>Fig. 4</b> — PC-A: baseline replies, then <code>Destination host unreachable</code> with 100% loss once the standard ACL is active</sub>
</div>

**4. Permitted traffic through RouterC.**

<div align="center">
  <img src="Assets/4-Permitted%20traffic%20through%20RouterC.png" alt="Permitted traffic through RouterC" width="90%">
  <br>
  <sub><b>Fig. 5</b> — Permitted traffic reaching Server-1 through RouterC</sub>
</div>

**5. Extended ACL permitting DNS (PC-C).**

```
C:\> nslookup Server1.lab
```

<div align="center">
  <img src="Assets/5-Allowed%20DNS%20%28UDP-TCP%2053%29.png" alt="Allowed DNS lookup from PC-C" width="90%">
  <br>
  <sub><b>Fig. 6</b> — PC-C: <code>Server1.lab</code> resolves to <code>192.168.30.10</code> through the permitted DNS rule</sub>
</div>

**6. Extended ACL denying everything else (PC-C).**

```
C:\> ping 192.168.30.10
```

<div align="center">
  <img src="Assets/6-Blocked%20non-permitted%20traffic%20%28ICMP.png" alt="Blocked ICMP from PC-C" width="90%">
  <br>
  <sub><b>Fig. 7</b> — PC-C: ping to Server-1 returns <code>Destination host unreachable</code> from <code>192.168.20.1</code>, 100% loss</sub>
</div>

**7. Hit-counter evidence (RouterB).**

```
RouterB# show access-lists
RouterB# show ip interface GigabitEthernet0/1
```

---

## `~$ cat impact.md`

| Area | Outcome |
|:--|:--|
| **Segmentation** | A sensitive server is reachable only by the hosts and services that need it |
| **Least privilege** | LAN-B gets web and DNS only, not the full protocol range |
| **Efficiency** | Filtering at the source router stops unwanted traffic before it crosses the WAN |
| **Auditability** | Per-rule hit counters show which rules are actually matching |

---

## `~$ cat conclusion.md`

Static routing and Server-1's services gave end-to-end communication, and the two ACLs enforced the required
boundaries: `BLOCK_LAN_A_TO_SERVER1` on RouterC and `PERMIT_WEB_DNS_SERVER1` on RouterB. Allowed and denied flows
were both demonstrated from endpoints, and configurations were saved.

**Next steps for a production network:**

| Area | Direction |
|:--|:--|
| **Logging** | Add `log` to deny rules on real IOS and forward to a syslog or SIEM |
| **Granularity** | Permit only the specific hosts and ports each LAN needs, instead of a final `permit ip any any` |
| **Stateful filtering** | Use a firewall or reflexive/zone-based policy for return-traffic control |
| **Maintenance** | Add remarks and version the ACLs so changes are reviewable |

---

## `~$ cat timeline.md`

| Stage | Action |
|:--|:--|
| Build | Three-router topology, addressing, static and default routes |
| Services | HTTP, HTTPS, and `Server1.lab` DNS record on Server-1 |
| Baseline | Pings to Server-1 confirm the path before any ACL |
| Enforce | Standard ACL on RouterC, extended ACL on RouterB |
| Verify | Endpoint tests plus `show access-lists` hit counters |
| Commit | Router and Packet Tracer configurations saved |

---

## `~$ cat structure.md`

```
Network-Engineering/
└── Access-Control-List/
    ├── Assets/
    │   ├── ACL-LIST-Overview.png                                    # Fig. 1  Topology overview
    │   ├── 1. Interface & Routing Verification (RouterB).png        # Fig. 2  Routing baseline
    │   ├── 2-Pre-ACL baseline ping-Successful.png                   # Fig. 3  Baseline ping
    │   ├── 3-Blocked traffic from LAN-A to Server-1.png             # Fig. 4  Standard ACL block
    │   ├── 4-Permitted traffic through RouterC.png                  # Fig. 5  Permitted traffic
    │   ├── 5-Allowed DNS (UDP-TCP 53).png                           # Fig. 6  Allowed DNS
    │   └── 6-Blocked non-permitted traffic (ICMP.png                # Fig. 7  Blocked ICMP
    ├── Access Control Lists.pdf              # Full written report
    ├── Acl List Cisco.pkt                    # Packet Tracer lab file
    └── README.md                             # This file
```

---

## `~$ cat skills.md`

| Domain | Demonstrated |
|---|---|
| **Access control** | Standard and named extended ACLs, wildcard masks, protocol and port matching |
| **Design judgment** | ACL placement and direction relative to source and destination |
| **Routing** | Static and default routing across a three-router path |
| **Services** | HTTP, HTTPS, and DNS hosting on a lab server |
| **Verification** | Endpoint testing, ICMP error analysis, `show access-lists` hit counters |

---

## `~$ References`

- [Cisco: Configuring IP Access Lists](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html)
- [Cisco: IP Access List Overview](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_data_acl/configuration/xe-16/sec-data-acl-xe-16-book/sec-acl-overview.html)
- [RFC 1035: Domain Names, Implementation and Specification](https://datatracker.ietf.org/doc/html/rfc1035)

---

## `~$ contact --info`

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](#)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/vetementsvmnts)

---

<div align="center">

*This lab was performed in a Cisco Packet Tracer simulation for educational and portfolio purposes. No production
systems, live networks, or unauthorized targets were involved.*

</div>
