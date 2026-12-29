# IPv6 mindmap


```mermaid
mindmap
  root((IPv6 Concept Map))
    Address Types & Scopes
      Unicast 1-to-1
        GUA 2000::/3 Public
          Lab Prefix 2001:DB8::/32
        ULA FC00::/7 or FD00::/8 Private
        LLA FE80::/10 Link-Local
          Mandatory; Never routed off link
        Loopback ::1/128
        Unspecified ::/128
      Multicast FF00::/8 1-to-Many
        Multicast Scopes
          FF01:: Interface-Local
          FF02:: Link-Local
          FF05:: Site-Local
        Well-Known Link-Local
          FF02::1 All Nodes
          FF02::2 All Routers
          FF02::5 / FF02::6 OSPFv3
          FF02::1:2 DHCPv6 Relay
        Solicited-Node Multicast
          FF02::1:FFxx:xxxx
      Anycast 1-to-Nearest
        GUA or ULA IP + anycast keyword
    Interface Assignment & IOS Commands
      Static Configuration
        Full 128-Bit Static
          ipv6 address 2001:db8:1:1::1/64
        Static Prefix + EUI-64
          ipv6 address 2001:db8:1:1::/64 eui-64
        Static Link-Local
          ipv6 address fe80::1 link-local
      Dynamic Assignment
        Pure SLAAC
          ipv6 address autoconfig
        SLAAC + Default Gateway
          ipv6 address autoconfig default
        Stateful DHCPv6
          ipv6 address dhcp
      Enablement Commands
        Global IPv6 Routing & RAs
          ipv6 unicast-routing
        Link-Local Only Enablement
          ipv6 enable
    Protocols & Mechanics
      Modified EUI-64 IID
        Split 48-bit MAC in half
        Insert FFFE in middle
        Invert 7th bit
      SLAAC 3-Phase Workflow
        Phase 1 NDP RS FF02::2 and RA FF02::1
        Phase 2 IID EUI-64 or Random
        Phase 3 NDP DAD NS FF02::1:FFxx:xxxx
      Solicited-Node Multicast Derivation
        Fixed Prefix FF02::1:FF
        Appends last 24 bits of Unicast IP
        Replaces IPv4 ARP broadcasts
      Routing & Protocol Rules
        LLA Next-Hop MUST specify exit interface
        OSPFv3 and EIGRPv6 peer over LLA
```
