# 🌐 IPv6 EVE-NG Lab To-Do List

## Reference & Visual Study Aids
- [x] **Interactive IPv6 Mindmap:** Built and deployed a collapsible, zoomable visual reference covering IPv6 address scopes, Cisco IOS interface commands, and SLAAC/NDP mechanics
- [x] **Verify:** ([Open Interactive IPv6 Mindmap](https://edster-labs.github.io/infra-sandbox-/network-labs/ipv6-mind_map.html))

---

## Lab 1: Dual-Stack Addressing & IPv6 Static Routing
**Topology:** `Lubuntu-1` ── `R1` ── `R2` ── `Lubuntu-2`

- [x] Enable IPv6 routing globally on both routers (`ipv6 unicast-routing`)
- [x] Configure Global Unicast Addresses (`2001:db8:acad::/64` subnets) on all router interfaces
- [x] Override auto-generated Link-Local addresses with clean manual ones (`fe80::1` on R1, `fe80::2` on R2)
- [x] Configure dual-stack IPv4 + IPv6 addresses on both Lubuntu hosts
- [x] Configure floating and standard IPv6 static routes (`ipv6 route ...`) using both global next-hop and link-local + exit-interface syntax
- [x]  **Verify:** ([View Lab 1 Writeup & Verification](https://edster-labs.github.io/infra-sandbox-/network-labs/Dual-Stack-addressing-and-IPv6-Static-Routing.html))
  - `show ipv6 interface brief`
  - `show ipv6 route`
  - `show ipv6 neighbors` (NDP cache check)
  - End-to-end `ping` and `traceroute` between Lubuntu-1 and Lubuntu-2

---

## Lab 2: SLAAC, EUI-64 & DHCPv6 (Stateless vs. Stateful)
**Topology:** `R1 (DHCPv6/RA Server)` ── `Switch` ── `Lubuntu-1` & `Lubuntu-2`

- [ ] Configure an interface on `R1` with a `/64` prefix and verify automatic SLAAC address generation on Lubuntu hosts via Router Advertisements (RAs)
- [ ] Test **EUI-64** interface ID generation on a second router interface (`ipv6 address 2001:db8:acad:2::/64 eui-64`) and verify the `FFFE` insertion + 7th-bit flip
- [ ] Configure **Stateless DHCPv6** (SLAAC for IP + DHCPv6 for DNS/domain name) using `ipv6 nd other-config-flag` (`O` flag = 1)
- [ ] Configure **Stateful DHCPv6** (DHCPv6 assigns full IPv6 address + DNS) using `ipv6 nd managed-config-flag` (`M` flag = 1)
- [ ] **Verify:**
  - `show ipv6 interface <int>` (check ND flags: Managed/Other config)
  - `show ipv6 dhcp pool` & `show ipv6 dhcp binding`
  - Capture ICMPv6 RS/RA packets in Wireshark to inspect `M`, `O`, and `A` flags

---

## Lab 3: Single-Area OSPFv3
**Topology:** 3-Router Triangle (`R1` ── `R2` ── `R3` ── `R1`) + Loopbacks

- [ ] Enable `ipv6 unicast-routing` and configure IPv6 addresses + Loopback0 interfaces on all three routers
- [ ] Create the OSPFv3 process (`ipv6 router ospf 1`) and explicitly set a 32-bit `router-id` (`1.1.1.1`, `2.2.2.2`, `3.3.3.3`)
- [ ] Enable OSPFv3 directly under each participating interface (`ipv6 ospf 1 area 0`)—no `network` statements needed
- [ ] Configure `passive-interface` on LAN/Loopback interfaces
- [ ] **Verify:**
  - `show ipv6 ospf neighbor` (verify neighbors form using `FE80::` link-local addresses)
  - `show ipv6 ospf interface brief`
  - `show ipv6 route ospf`
  - Confirm full reachability across all Loopback IPv6 addresses
