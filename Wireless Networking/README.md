<div align="center">

```
██╗    ██╗██╗      █████╗ ███╗   ██╗
██║    ██║██║     ██╔══██╗████╗  ██║
██║ █╗ ██║██║     ███████║██╔██╗ ██║
██║███╗██║██║     ██╔══██║██║╚██╗██║
╚███╔███╔╝███████╗██║  ██║██║ ╚████║
 ╚══╝╚══╝ ╚══════╝╚═╝  ╚═╝╚═╝  ╚═══╝
   W L C  ·  L A P  ·  W P A 2  ·  R O A S
```

**Task 14 — Wireless networking: a controller-based WLAN with a lightweight access point, two WPA2-secured SSIDs on separate VLANs, and a Router-on-a-Stick backbone**

[![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)](https://www.netacad.com/cisco-packet-tracer)
[![WLC](https://img.shields.io/badge/Wireless-WLC%20%2B%20LAP--PT-000000?style=for-the-badge)](#-cat-wlc-configurationmd)
[![WPA2](https://img.shields.io/badge/Security-WPA2--PSK%20%28AES%29-D93F0B?style=for-the-badge)](#-cat-wlc-configurationmd)
[![VLANs](https://img.shields.io/badge/VLANs-10%20%7C%2020%20%7C%2099-6F42C1?style=for-the-badge)](#-cat-topologymd)
[![RoAS](https://img.shields.io/badge/Routing-Router--on--a--Stick-FF6633?style=for-the-badge)](#-cat-router-and-switch-configurationmd)
[![Status](https://img.shields.io/badge/Result-ALL%20CHECKS%20PASS-00FF41?style=for-the-badge)](#-cat-resultsmd)
[![License: MIT](https://img.shields.io/badge/License-MIT-00FF41?style=for-the-badge)](../LICENSE)

</div>

---

## `~$ Abstract`

This lab documents the design, configuration, and verification of a **controller-based wireless LAN** built in Cisco
Packet Tracer on top of a **Router-on-a-Stick (RoAS)** inter-VLAN routing backbone. **Wireless LAN ControllerA**
(`192.168.99.2`) centrally manages a **lightweight access point (LAP-PT)** and two SSIDs: **Corp-WiFi** on VLAN 10
and **Guest-WiFi** on VLAN 20, both secured with **WPA2-PSK (AES)**. VLAN 99 carries management traffic and the
wired host segment, and **RouterA** serves DHCP for every subnet.

It is written as an **engineering artifact**, not just a configuration dump: a real fault (a wireless client that
could not get a DHCP lease) was traced to a missing trunk on the access point's switch port, fixed, and re-verified.
Every claim is backed by CLI output or controller screenshots.

---

## `~$ cat brief.md`

**Objective:** Deliver segmented corporate and guest Wi-Fi from a central controller, prove that the access point
registers with the controller, that wireless clients receive addresses from the router, and that traffic is routed
between VLANs.

**Environment:** Cisco Packet Tracer simulation. No production systems or live networks were involved.

| Item | Detail |
|---|---|
| Platform | Cisco Packet Tracer (2911 router, switch, Wireless LAN Controller, LAP-PT, laptops, PC) |
| Wireless model | Controller-based (WLC plus lightweight AP), local switching and local authentication |
| SSIDs | `Corp-WiFi` (VLAN 10), `Guest-WiFi` (VLAN 20) |
| Wireless security | WPA2-PSK with AES (CCMP) |
| Wired backbone | 802.1Q trunks on SwitchA, native VLAN 99, RoAS on RouterA |
| DHCP | RouterA pools for VLANs 10, 20, and 99; internal WLC DHCP disabled |
| Verification | `show vlan brief`, `show interfaces trunk`, `show ip interface brief`, `show ip dhcp pool`, `show ip dhcp binding`, controller AP Groups view, `ipconfig /all`, `ping` |

---

## `~$ cat executive-summary.md`

> One controller defines the SSIDs, one router hands out the addresses, and one trunk carries the tagged traffic
> between them.

| Field | Value |
|---|---|
| **Title** | Controller-based WLAN with RoAS inter-VLAN routing |
| **Controller** | Wireless LAN ControllerA, management IP `192.168.99.2/24` |
| **Access point** | Light Weight Access Point0 (LAP-PT), MAC `0001.4380.A201`, status **Online** |
| **SSIDs** | Corp-WiFi on VLAN 10, Guest-WiFi on VLAN 20 |
| **Fault resolved** | Laptop1 failed DHCP until SwitchA `Fa0/3` was configured as a trunk |
| **Outcome** | Laptop1 receives `192.168.10.11` and reaches its gateway with 0% loss |
| **Status** | Configured, fixed, and verified |

---

## `~$ cat scope.md`

| In scope | Out of scope |
|---|---|
| WLC management addressing and WLAN provisioning | WPA3 and 802.1X / RADIUS (discussed under next steps) |
| LAP-PT registration and AP group membership | RF design, channel planning, and roaming |
| 802.1Q trunking, native VLAN 99, and RoAS subinterfaces | Central switching (CAPWAP data tunnelling to the WLC) |
| DHCP on RouterA and client address verification | ACL policy between guest and corporate VLANs |

---

## `~$ cat topology.md`

| Segment | VLAN | Subnet | Gateway | DHCP pool |
|:--|:--:|:--|:--|:--|
| **Corporate** | 10 (`Corp-WLAN`) | `192.168.10.0/24` | `192.168.10.1` | `CORP_POOL` |
| **Guest** | 20 (`Guest-WLAN`) | `192.168.20.0/24` | `192.168.20.1` | `GUEST_POOL` |
| **Management** | 99 (`Management`) | `192.168.99.0/24` | `192.168.99.1` | `MGMT_POOL` |

| Device | Role | Connection | Address |
|:--|:--|:--|:--|
| **RouterA** (2911) | RoAS gateway, DHCP server | Gi0/0 to SwitchA `Fa0/1` (trunk) | `.10.1`, `.20.1`, `.99.1` on Gi0/0.10, .20, .99 |
| **SwitchA** | Access and trunk switch | `Fa0/1` router, `Fa0/2` WLC, `Fa0/3` LAP-PT (trunks), `Fa0/4` PC0 (access VLAN 99) | Native VLAN 99 |
| **Wireless LAN ControllerA** | Central WLAN control | SwitchA `Fa0/2` | `192.168.99.2/24`, gateway `192.168.99.1` |
| **LAP-PT** | Lightweight AP, local switching | SwitchA `Fa0/3` | `192.168.99.11` (DHCP) |
| **PC0** | Wired host on VLAN 99 | SwitchA `Fa0/4` | `192.168.99.12` (DHCP) |
| **Laptop1** | Wireless client | Corp-WiFi | `192.168.10.11` (DHCP) |
| **Laptop2** | Wireless client | Guest-WiFi | VLAN 20 lease (DHCP) |

```mermaid
graph TD
    R["RouterA (2911)<br/>Gi0/0.10 · .20 · .99"] ---|"Fa0/1 trunk<br/>native VLAN 99"| S["SwitchA"]
    S ---|"Fa0/2 trunk"| W["Wireless LAN ControllerA<br/>192.168.99.2"]
    S ---|"Fa0/3 trunk"| A["LAP-PT<br/>MAC 0001.4380.A201"]
    S ---|"Fa0/4 access VLAN 99"| P["PC0<br/>192.168.99.12"]
    A -.->|"Corp-WiFi · VLAN 10"| L1["Laptop1"]
    A -.->|"Guest-WiFi · VLAN 20"| L2["Laptop2"]
```

<div align="center">
  <img src="Assets/Wireless-Network-Topology.png" alt="Wireless network topology" width="90%">
  <br>
  <sub><b>Fig. 1</b> — Enterprise segmented wireless and RoAS topology: RouterA, SwitchA, the WLC, LAP-PT, Laptop1, Laptop2, and PC0</sub>
</div>

---

## `~$ cat concepts.md`

| Concept | Why it matters in this lab |
|:--|:--|
| **Autonomous AP** | Each AP holds its own configuration, security policy, and firmware, which becomes inconsistent as the network grows |
| **Controller-based (WLC + LAP)** | SSIDs, security, and AP groups are defined once on the controller and applied to every lightweight AP |
| **Local switching** | Client traffic is tagged onto its VLAN at the AP and switch edge instead of being tunnelled to the WLC, so the AP's switch port must be a trunk |
| **WPA2-PSK (AES)** | Shared passphrase for authentication, CCMP/AES for encryption and integrity; weak passphrases are exposed to offline dictionary attacks |
| **WPA3** | Replaces PSK with SAE, adds forward secrecy, and enforces Protected Management Frames against deauthentication spoofing |
| **Router-on-a-Stick** | One physical router link carries several VLANs through 802.1Q subinterfaces |

---

## `~$ cat methodology.md`

| # | Step | Purpose |
|:--|:--|:--|
| 1 | Configure RouterA subinterfaces for VLANs 10, 20, and 99 with DHCP pools, and SwitchA trunks with native VLAN 99 | Build the inter-VLAN routing and DHCP foundation |
| 2 | Set the WLC management IP `192.168.99.2/24` with gateway `192.168.99.1` | Make the controller reachable on the management VLAN |
| 3 | Create Corp-WiFi (VLAN 10) and Guest-WiFi (VLAN 20) with WPA2-PSK (AES), local switching and local authentication | Define the SSIDs centrally |
| 4 | Disable internal WLC DHCP | Make RouterA the single DHCP source |
| 5 | Replace the standalone AP with LAP-PT and confirm it is Online in `default-group` | Join the AP to the controller |
| 6 | Diagnose Laptop1's DHCP failure and trunk `Fa0/3` | Carry tagged VLAN 10 frames from the AP |
| 7 | Associate Laptop1 and Laptop2, confirm leases, and test gateway and cross-VLAN reachability | Prove end to end |

---

## `~$ cat router-and-switch-configuration.md`

Configuration reconstructed from the verification output and the build steps. Compare it with your running config.

**RouterA: subinterfaces and DHCP pools**

```
interface GigabitEthernet0/0
 no shutdown
!
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface GigabitEthernet0/0.99
 encapsulation dot1Q 99 native
 ip address 192.168.99.1 255.255.255.0
!
ip dhcp pool CORP_POOL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
ip dhcp pool GUEST_POOL
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
ip dhcp pool MGMT_POOL
 network 192.168.99.0 255.255.255.0
 default-router 192.168.99.1
```

**SwitchA: VLANs and trunks**

```
vlan 10
 name Corp-WLAN
vlan 20
 name Guest-WLAN
vlan 99
 name Management
!
interface range FastEthernet0/1 - 3
 switchport trunk native vlan 99
 switchport mode trunk
!
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 99
```

| Component | Design decision |
|:--|:--|
| **Native VLAN 99** | Untagged management traffic, including the AP and controller, rides VLAN 99 on every trunk |
| **Three trunk ports** | Router, controller, and the AP each need tagged VLANs 10, 20, and 99 |
| **One DHCP server** | Every subnet, including the management VLAN, is served from RouterA |

---

## `~$ cat wlc-configuration.md`

| Setting | Value |
|:--|:--|
| Management IPv4 | `192.168.99.2` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.99.1` |
| WLAN Corp-WiFi | SSID `Corp-WiFi`, VLAN 10, WPA2-PSK (AES), local switching, local authentication |
| WLAN Guest-WiFi | SSID `Guest-WiFi`, VLAN 20, WPA2-PSK (AES), local switching, local authentication |
| AP group | `default-group` containing both WLANs and Light Weight Access Point0 |
| Internal WLC DHCP | Disabled, RouterA provides leases |

---

## `~$ cat results.md`

| Component / Metric | Expected | Observed | Status |
|:--|:--|:--|:--:|
| SwitchA VLANs | 10, 20, and 99 present and active | `Corp-WLAN`, `Guest-WLAN`, `Management` active, `Fa0/4` in VLAN 99 | ✅ Pass |
| SwitchA trunks | `Fa0/1`, `Fa0/2`, `Fa0/3` trunking, native VLAN 99 | All three: 802.1q, trunking, native VLAN 99, VLANs 1, 10, 20, 99 forwarding | ✅ Pass |
| RouterA subinterfaces | Gi0/0.10, .20, .99 up/up | `192.168.10.1`, `192.168.20.1`, `192.168.99.1` all up/up | ✅ Pass |
| RouterA DHCP pools | One pool per VLAN | `CORP_POOL`, `GUEST_POOL`, `MGMT_POOL`, each `/24` with 254 total addresses | ✅ Pass |
| LAP-PT DHCP lease | Address on the management VLAN | `192.168.99.11` bound to `0001.4380.A201` | ✅ Pass |
| PC0 DHCP lease | Address on VLAN 99 | `192.168.99.12` bound to `0001.6494.B601` | ✅ Pass |
| WLC management | Reachable management IP | `192.168.99.2/24`, gateway `192.168.99.1` | ✅ Pass |
| AP registration | LAP-PT Online in `default-group` | Light Weight Access Point0 `0001.4380.A201`, status Online | ✅ Pass |
| Laptop1 (Corp-WiFi) | VLAN 10 lease and gateway reachability | `192.168.10.11`, gateway and DHCP server `192.168.10.1`, 4/4 replies, 0% loss | ✅ Pass |
| Laptop2 (Guest-WiFi) | VLAN 20 lease | Lease from `GUEST_POOL` | ✅ Pass |
| Cross-VLAN to PC0 | Reach `192.168.99.12` | Reachable through RouterA | ✅ Pass |

---

## `~$ cat findings.md`

### Finding 1 — Local switching moves the VLAN requirement to the AP's switch port

Laptop1 associated with Corp-WiFi but failed to get an address (`DHCP request failed.`). With local switching the
AP forwards client frames onto their VLAN directly, so SwitchA `Fa0/3` has to carry tagged VLAN 10. It was not yet a
trunk. Setting `switchport trunk native vlan 99` and `switchport mode trunk` fixed it. The clue was that wireless
association worked while DHCP did not, which points at the wired path behind the AP and not at the radio.

### Finding 2 — The management VLAN carries the AP and the controller

LAP-PT received `192.168.99.11` from `MGMT_POOL` and found the controller at `192.168.99.2`, both on VLAN 99. That is
why VLAN 99 is the native VLAN on every trunk: the untagged traffic that brings the AP up has to land on the same
subnet as the controller.

### Finding 3 — A single DHCP source keeps leases predictable

With the WLC's internal DHCP disabled, RouterA is the only DHCP server. The binding table shows the AP's and PC0's
leases in one place, and pool utilisation per VLAN is visible with one command.

### Finding 4 — WPA2-PSK is adequate for the lab, not the end state

All clients share one passphrase, so a weak passphrase can be cracked offline and one leaked key exposes the whole
SSID. WPA3 (SAE and Protected Management Frames) or WPA2-Enterprise with per-user credentials removes that shared
secret.

### Finding 5 — Routing makes guest and corporate traffic reachable by default

RoAS routes between every connected VLAN. Without ACLs, a Guest-WiFi client can reach the corporate and management
subnets, as the cross-VLAN test to PC0 demonstrates. Segmentation by VLAN is not isolation until a policy enforces it.

---

## `~$ cat proof-of-concept.md`

> The addressing is fixed by the design above; run these on the lab topology.

**1. SwitchA: VLANs, trunks, and running configuration.**

```
SwitchA# show vlan brief
SwitchA# show interfaces trunk
SwitchA# show running-config
```

<div align="center">
  <img src="Assets/1.%20SwitchA%20PoC%20%28VLANs%2C%20Trunks%2C%20and%20Running%20Config%29.png" alt="SwitchA VLANs, trunks, and running configuration" width="90%">
  <br>
  <sub><b>Fig. 2</b> — SwitchA: VLANs 10, 20, and 99 active, <code>Fa0/1</code>, <code>Fa0/2</code>, and <code>Fa0/3</code> trunking 802.1q with native VLAN 99</sub>
</div>

**2. RouterA: subinterfaces, DHCP pools, and bindings.**

```
RouterA# show ip interface brief
RouterA# show ip dhcp pool
RouterA# show ip dhcp binding
```

<div align="center">
  <img src="Assets/2.%20RouterA%20PoC%20%28Subinterfaces%2C%20DHCP%20Pools%2C%20and%20Routing%20Table%29.png" alt="RouterA subinterfaces, DHCP pools, and bindings" width="90%">
  <br>
  <sub><b>Fig. 3</b> — RouterA: Gi0/0.10, .20, and .99 up/up, three DHCP pools, and the LAP-PT (<code>0001.4380.A201</code>) and PC0 leases on VLAN 99</sub>
</div>

**3. Wireless LAN Controller: management and AP registration.**

<div align="center">
  <img src="Assets/3.%20Wireless%20LAN%20Controller%20%26%20LAP-PT%20PoC%20%28management%20view%29.png" alt="Wireless LAN Controller management interface" width="90%">
  <br>
  <sub><b>Fig. 4</b> — WLC management interface: <code>192.168.99.2</code>, mask <code>255.255.255.0</code>, gateway <code>192.168.99.1</code></sub>
</div>

<div align="center">
  <img src="Assets/3.%20Wireless%20LAN%20Controller%20%26%20LAP-PT%20PoC%20-AP%20Groups.png" alt="Wireless LAN Controller AP groups" width="90%">
  <br>
  <sub><b>Fig. 5</b> — AP Groups: <code>default-group</code> holds both WLANs, and Light Weight Access Point0 (<code>0001.4380.A201</code>) is Online</sub>
</div>

**4. Client addressing and gateway reachability.**

```
C:\> ipconfig /all
C:\> ping 192.168.10.1
C:\> ping 192.168.99.12
```

<div align="center">
  <img src="Assets/4.%20End-to-End%20Client%20%26%20Inter-VLAN%20Routing%20PoC%20Commands.png" alt="End-to-end client verification" width="90%">
  <br>
  <sub><b>Fig. 6</b> — Laptop1: DHCP lease <code>192.168.10.11</code> from <code>192.168.10.1</code> and 4/4 replies from the gateway with 0% loss</sub>
</div>

---

## `~$ cat impact.md`

| Area | Outcome |
|:--|:--|
| **Central management** | SSIDs, security, and AP membership are defined once on the controller |
| **Segmentation** | Corporate, guest, and management traffic sit on separate VLANs and subnets |
| **Operational simplicity** | One DHCP server and one router interface serve every wireless and wired segment |
| **Scalability** | Another AP only needs a trunk port and membership in the AP group |
| **Security posture** | Guest access is separate, with a clear path to ACLs and stronger authentication |

---

## `~$ cat conclusion.md`

The lab delivered a working controller-based WLAN: LAP-PT registered Online with Wireless LAN ControllerA, SwitchA
trunked tagged traffic from the AP, wireless clients received addresses from RouterA, and inter-VLAN routing reached
the wired host on VLAN 99.

**Next steps for a production network:**

| Area | Direction |
|:--|:--|
| **Authentication** | Move from WPA2-PSK to WPA3 (SAE) or WPA2-Enterprise with 802.1X and RADIUS |
| **Management frames** | Require Protected Management Frames to resist deauthentication attacks |
| **Guest isolation** | Apply ACLs on RouterA so Guest-WiFi can reach the internet but not corporate or management subnets |
| **Resilience** | Add a second controller or AP capacity for redundancy |
| **Monitoring** | Enable rogue AP detection and send controller logs to a central collector |

---

## `~$ cat timeline.md`

| Stage | Action |
|:--|:--|
| Foundation | RouterA subinterfaces, DHCP pools, and SwitchA trunks |
| Controller | WLC management IP, SSIDs, WPA2-PSK, AP group |
| AP | Standalone AP replaced with LAP-PT |
| Diagnose | Laptop1 DHCP failure traced to `Fa0/3` not being a trunk |
| Fix | `Fa0/3` set to trunk with native VLAN 99 |
| Verify | Association, leases, gateway and cross-VLAN reachability |

---

## `~$ cat structure.md`

```
Network-Engineering/
└── Wireless Networking/
    ├── Assets/
    │   ├── Wireless-Network-Topology.png                                       # Fig. 1  Topology
    │   ├── 1. SwitchA PoC (VLANs, Trunks, and Running Config).png              # Fig. 2  SwitchA
    │   ├── 2. RouterA PoC (Subinterfaces, DHCP Pools, and Routing Table).png   # Fig. 3  RouterA
    │   ├── 3. Wireless LAN Controller & LAP-PT PoC (management view).png       # Fig. 4  WLC management
    │   ├── 3. Wireless LAN Controller & LAP-PT PoC -AP Groups.png              # Fig. 5  AP groups
    │   └── 4. End-to-End Client & Inter-VLAN Routing PoC Commands.png          # Fig. 6  Client verification
    ├── wireless networking.pkt               # Packet Tracer lab file
    ├── Wireless-Networking.pdf               # Full written report
    └── README.MD                             # This file
```

---

## `~$ cat skills.md`

| Domain | Demonstrated |
|---|---|
| **Wireless** | WLC provisioning, lightweight AP registration, SSID and AP group design, WPA2-PSK (AES) |
| **Switching** | VLANs, 802.1Q trunks, native VLAN planning |
| **Routing** | Router-on-a-Stick subinterfaces and inter-VLAN routing |
| **Address services** | Multi-pool DHCP on the router, single DHCP source |
| **Troubleshooting** | Fault isolation from symptom (association without DHCP) to cause (missing trunk) |
| **Security reasoning** | WPA2 versus WPA3 trade-offs, guest isolation gap and remediation |

---

## `~$ References`

- [Cisco: Wireless LAN Controller Configuration Guide](https://www.cisco.com/c/en/us/support/wireless/wireless-lan-controller-software/products-installation-and-configuration-guides-list.html)
- [Wi-Fi Alliance: WPA3 Specification](https://www.wi-fi.org/discover-wi-fi/security)
- [IEEE 802.1Q: Virtual LANs](https://standards.ieee.org/ieee/802.1Q/10323/)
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
