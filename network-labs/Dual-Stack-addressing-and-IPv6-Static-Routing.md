# Lab 1: Dual-Stack Addressing & IPv6 Static Routing

<img width="2308" height="1415" alt="Dual-Stack-Addressing-and-IPv6-Static-Routing" src="https://github.com/user-attachments/assets/7b0f12ce-4202-4c9a-976f-d7d1bc2d25aa" />

**Date Completed:** December 24, 2026  
**Platform:** EVE-NG (Cisco IOSv + Lubuntu Linux Hosts)  
**Skills Covered:** Dual-Stack IPv4/IPv6 Interface Addressing, Manual Link-Local Overrides (`FE80::/64`), IPv6 Static Routing (GUA & LLA Next-Hops), Linux Netplan Dual-Stack Configuration

---

## 1. Lab Topology

![Dual-Stack Addressing & IPv6 Static Routing Topology](./images/lab1-topology.png)

### Addressing Table

| Device | Interface | IPv4 Address | IPv6 Global Unicast (GUA) | IPv6 Link-Local (LLA) | Description / Connection |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | `Gi0/0` | `10.1.1.1/24` | `2001:DB8:ACAD:1::1/64` | `FE80::1` | LAN 1 (`Lubuntu-1 e0 / ens3`) |
| **R1** | `Gi0/1` | `10.1.12.1/30` | `2001:DB8:ACAD:12::1/64` | `FE80::1` | Transit Link to `R2 Gi0/1` |
| **R2** | `Gi0/1` | `10.1.12.2/30` | `2001:DB8:ACAD:12::2/64` | `FE80::2` | Transit Link to `R1 Gi0/1` |
| **R2** | `Gi0/0` | `10.1.2.1/24` | `2001:DB8:ACAD:2::1/64` | `FE80::2` | LAN 2 (`Lubuntu-2 e0 / ens3`) |
| **Lubuntu-1** | `ens3` (`e0`) | `10.1.1.10/24` | `2001:DB8:ACAD:1::10/64` | Auto (`FE80::/64`) | Lab LAN 1 Host Interface |
| **Lubuntu-1** | `ens4` (`e1`) | `192.168.36.163/24` | Auto (`FE80::/64`) | Auto (`FE80::/64`) | Management / RDP (`VM-NIC-dhcp`) |
| **Lubuntu-2** | `ens3` (`e0`) | `10.1.2.10/24` | `2001:DB8:ACAD:2::10/64` | Auto (`FE80::/64`) | Lab LAN 2 Host Interface |
| **Lubuntu-2** | `ens4` (`e1`) | `192.168.36.145/24` | Auto (`FE80::/64`) | Auto (`FE80::/64`) | Management / RDP (`VM-NIC-dhcp`) |

---

## 2. Router Configurations (Cisco IOS)

### R1 Configuration
```ios
hostname R1
!
ipv6 unicast-routing
!
interface GigabitEthernet0/0
 description LAN 1 - Lubuntu-1
 ip address 10.1.1.1 255.255.255.0
 ipv6 address FE80::1 link-local
 ipv6 address 2001:DB8:ACAD:1::1/64
 no shutdown
!
interface GigabitEthernet0/1
 description Transit Link to R2
 ip address 10.1.12.1 255.255.255.252
 ipv6 address FE80::1 link-local
 ipv6 address 2001:DB8:ACAD:12::1/64
 no shutdown
!
ip route 10.1.2.0 255.255.255.0 10.1.12.2
ipv6 route 2001:DB8:ACAD:2::/64 2001:DB8:ACAD:12::2
!
end
write memory
```

### R2 Configuration
```ios
hostname R2
!
ipv6 unicast-routing
!
interface GigabitEthernet0/0
 description LAN 2 - Lubuntu-2
 ip address 10.1.2.1 255.255.255.0
 ipv6 address FE80::2 link-local
 ipv6 address 2001:DB8:ACAD:2::1/64
 no shutdown
!
interface GigabitEthernet0/1
 description Transit Link to R1
 ip address 10.1.12.2 255.255.255.252
 ipv6 address FE80::2 link-local
 ipv6 address 2001:DB8:ACAD:12::2/64
 no shutdown
!
ip route 10.1.1.0 255.255.255.0 10.1.12.1
ipv6 route 2001:DB8:ACAD:1::/64 2001:DB8:ACAD:12::1
!
end
write memory
```

---

## 3. Linux Host Configurations (Netplan)

Both Lubuntu nodes use dual NICs:
* **`ens3` (`e0`):** Dual-stack lab interface connected to the router LAN, using granular static routes for both the remote LAN and the `12` transit network (so router-sourced pings succeed without needing a source interface).
* **`ens4` (`e1`):** Out-of-band management interface connected to EVE-NG `Management(Cloud0)` (`VM-NIC-dhcp`) for stable RDP access.

### Lubuntu-1 (`/etc/netplan/01-network-manager-all.yaml`)
*Demonstrates IPv6 static routing via Global Unicast next-hop (`2001:db8:acad:1::1`).*

```yaml
# ens3 is connected to R1 on Gi0/0
# ens4 is connected to eve-ng VNIC

network:
  version: 2
  renderer: networkd
  ethernets:
    ens3:
      dhcp4: no
      optional: true
      addresses:
        - 10.1.1.10/24
        - 2001:db8:acad:1::10/64
      routes:
        - to: 10.1.2.0/24
          via: 10.1.1.1
        - to: 10.1.12.0/30
          via: 10.1.1.1
        - to: 2001:db8:acad:2::/64
          via: 2001:db8:acad:1::1
        - to: 2001:db8:acad:12::/64
          via: 2001:db8:acad:1::1
    ens4:
      dhcp4: no
      optional: true
      addresses:
        - 192.168.36.163/24
      routes:
        - to: default
          via: 192.168.36.2
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
```

### Lubuntu-2 (`/etc/netplan/01-network-manager-all.yaml`)
*Demonstrates IPv6 static routing via Link-Local next-hop (`fe80::2`).*

```yaml
# ens3 is connected to gi0/0 on R2
# ens4 is connected to eve-ng vm-nic dhcp

network:
  version: 2
  renderer: networkd
  ethernets:
    ens3:
      dhcp4: no
      optional: true
      addresses:
        - 10.1.2.10/24
        - 2001:db8:acad:2::10/64
      routes:
        - to: 10.1.1.0/24
          via: 10.1.2.1
        - to: 10.1.12.0/30
          via: 10.1.2.1
        - to: 2001:db8:acad:1::/64
          via: fe80::2
        - to: 2001:db8:acad:12::/64
          via: fe80::2
    ens4:
      dhcp4: no
      optional: true
      addresses:
        - 192.168.36.145/24
      routes:
        - to: default
          via: 192.168.36.2
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
```

---

## 4. Verification & Troubleshooting Outputs

### Router IPv6 Routing Tables (`show ipv6 route`)

#### R1
```text
R1#show ipv6 route
IPv6 Routing Table - default - 6 entries
C   2001:DB8:ACAD:1::/64 [0/0]
     via GigabitEthernet0/0, directly connected
L   2001:DB8:ACAD:1::1/128 [0/0]
     via GigabitEthernet0/0, receive
S   2001:DB8:ACAD:2::/64 [1/0]
     via 2001:DB8:ACAD:12::2
C   2001:DB8:ACAD:12::/64 [0/0]
     via GigabitEthernet0/1, directly connected
L   2001:DB8:ACAD:12::1/128 [0/0]
     via GigabitEthernet0/1, receive
L   FF00::/8 [0/0]
     via Null0, receive
```

#### R2
```text
R2#show ipv6 route
IPv6 Routing Table - default - 6 entries
S   2001:DB8:ACAD:1::/64 [1/0]
     via 2001:DB8:ACAD:12::1
C   2001:DB8:ACAD:2::/64 [0/0]
     via GigabitEthernet0/0, directly connected
L   2001:DB8:ACAD:2::1/128 [0/0]
     via GigabitEthernet0/0, receive
C   2001:DB8:ACAD:12::/64 [0/0]
     via GigabitEthernet0/1, directly connected
L   2001:DB8:ACAD:12::2/128 [0/0]
     via GigabitEthernet0/1, receive
L   FF00::/8 [0/0]
     via Null0, receive
```

### Linux IPv6 Routing Tables (`ip -6 route`)

```bash
# Lubuntu-1
root@lubuntu:/etc/netplan# ip -6 route
2001:db8:acad:1::/64 dev ens3 proto kernel metric 256 pref medium
2001:db8:acad:1::/64 dev ens3 proto ra metric 1024 expires 2591832sec mtu 1500 hoplimit 64 pref medium
2001:db8:acad:2::/64 via 2001:db8:acad:1::1 dev ens3 proto static metric 1024 pref medium
2001:db8:acad:12::/64 via 2001:db8:acad:1::1 dev ens3 proto static metric 1024 pref medium
fe80::/64 dev ens3 proto kernel metric 256 pref medium
fe80::/64 dev ens4 proto kernel metric 256 pref medium
default via fe80::1 dev ens3 proto ra metric 1024 expires 1632sec mtu 1500 hoplimit 64 pref medium

# Lubuntu-2
root@lubuntu:/etc/netplan# ip -6 route
2001:db8:acad:1::/64 via fe80::2 dev ens3 proto static metric 1024 pref medium
2001:db8:acad:2::/64 dev ens3 proto kernel metric 256 pref medium
2001:db8:acad:2::/64 dev ens3 proto ra metric 1024 expires 2591849sec mtu 1500 hoplimit 64 pref medium
2001:db8:acad:12::/64 via fe80::2 dev ens3 proto static metric 1024 pref medium
fe80::/64 dev ens3 proto kernel metric 256 pref medium
fe80::/64 dev ens4 proto kernel metric 256 pref medium
default via fe80::2 dev ens3 proto ra metric 1024 expires 1649sec mtu 1500 hoplimit 64 pref medium
```

### End-to-End Connectivity Tests (IPv4 & IPv6)

```text
R1#ping 10.1.2.10
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/3 ms

R1#ping 2001:db8:acad:2::10
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/2 ms

R2#ping 10.1.1.10
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/2/3 ms

R2#ping 2001:db8:acad:1::10
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/2/5 ms
```

```bash
# End-to-End Host Ping: Lubuntu-1 -> Lubuntu-2 (IPv6)
root@lubuntu:/etc/netplan# ping -6 -c 4 2001:db8:acad:2::10
PING 2001:db8:acad:2::10 (2001:db8:acad:2::10) 56 data bytes
64 bytes from 2001:db8:acad:2::10: icmp_seq=1 ttl=62 time=1.38 ms
64 bytes from 2001:db8:acad:2::10: icmp_seq=2 ttl=62 time=1.98 ms
64 bytes from 2001:db8:acad:2::10: icmp_seq=3 ttl=62 time=1.54 ms
64 bytes from 2001:db8:acad:2::10: icmp_seq=4 ttl=62 time=2.07 ms

--- 2001:db8:acad:2::10 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
```

---

## 5. Key Lessons Learned

* **Dual-Stack Independence:** IPv4 and IPv6 run completely separate routing tables (`show ip route` vs. `show ipv6 route`) and forwarding planes over the same physical interfaces.
* **Aligned Addressing Scheme:** Mapping the 3rd IPv4 octet directly to the 4th IPv6 hextet (`10.1.1.0/24` $\leftrightarrow$ `2001:DB8:ACAD:1::/64`, `10.1.12.0/30` $\leftrightarrow$ `2001:DB8:ACAD:12::/64`, `10.1.2.0/24` $\leftrightarrow$ `2001:DB8:ACAD:2::/64`) makes dual-stack verification intuitive.
* **Return Routes for Transit Links:** When pinging from a router without specifying a source interface, the router uses its egress transit IP (`10.1.12.1` / `2001:DB8:ACAD:12::1`) as the source—requiring end hosts to have routes back to both the remote LAN and the `12` transit network.
* **Link-Local Reuse & Static Routing:** Because `FE80::/10` packets never leave their local wire, the same Link-Local address (`FE80::1` on `R1`, `FE80::2` on `R2`) can be reused across multiple interfaces on the same router. Consequently, IOS static routes using a Link-Local next-hop require an explicit exit interface, whereas GUA next-hops do not.
