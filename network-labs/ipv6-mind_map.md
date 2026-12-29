# Interactive IPv6 Mindmap

<section style="max-width: 720px !important; margin: 0 0 24px 0 !important;">
  <p>An interactive, collapsible visual guide to all IPv6 address types, Cisco IOS configuration commands and host address generation mechanics.</p>
</section>

<style>
.markmap-wrapper {
  position: relative !important;
  width: 96vw !important;
  max-width: none !important;
  left: 50% !important;
  transform: translateX(-50%) !important;
  margin-top: 16px !important;
  margin-bottom: 32px !important;
}
.markmap {
  width: 100% !important;
  height: 82vh !important;
  min-height: 750px !important;
  background: #181825 !important;
  border: 1px solid #313244 !important;
  border-radius: 10px !important;
  overflow: hidden !important;
}
.markmap > svg { width: 100% !important; height: 100% !important; }
.markmap-foreign, .markmap-foreign div { color: #e2e8f0 !important; }
.markmap-foreign code { background: #313244 !important; color: #89b4fa !important; padding: 2px 5px !important; border-radius: 4px !important; }
</style>

<div class="markmap-wrapper">
<div class="markmap" data-depth="2">
<script type="text/template">
- IPv6 Concept Map
  - Address Types & Scopes
    - Unicast (1-to-1)
      - GUA (`2000::/3` Public)
        - Lab Prefix (`2001:DB8::/32`)
      - ULA (`FC00::/7` or `FD00::/8` Private)
      - LLA (`FE80::/10` Link-Local)
        - Mandatory on every interface; never routed off link
      - Loopback (`::1/128`)
      - Unspecified (`::/128`)
    - Multicast (`FF00::/8` 1-to-Many)
      - Multicast Scopes
        - `FF01::` Interface-Local
        - `FF02::` Link-Local
        - `FF05::` Site-Local
      - Well-Known Link-Local
        - `FF02::1` All Nodes
        - `FF02::2` All Routers
        - `FF02::5` / `FF02::6` OSPFv3
        - `FF02::1:2` DHCPv6 Relay
      - Solicited-Node Multicast
        - `FF02::1:FFxx:xxxx`
    - Anycast (1-to-Nearest)
      - GUA or ULA IP + `anycast` keyword
  - Interface Assignment & IOS Commands
    - Static Configuration
      - Full 128-Bit Static
        - `Router(config-if)# ipv6 address 2001:db8:1:1::1/64`
      - Static Prefix + EUI-64
        - `Router(config-if)# ipv6 address 2001:db8:1:1::/64 eui-64`
      - Static Link-Local
        - `Router(config-if)# ipv6 address fe80::1 link-local`
    - Dynamic Assignment
      - Pure SLAAC
        - `Router(config-if)# ipv6 address autoconfig`
      - SLAAC + Default Gateway
        - `Router(config-if)# ipv6 address autoconfig default`
      - Stateful DHCPv6
        - `Router(config-if)# ipv6 address dhcp`
    - Enablement Commands
      - Global IPv6 Routing & RAs
        - `Router(config)# ipv6 unicast-routing`
      - Link-Local Only Enablement
        - `Router(config-if)# ipv6 enable`
  - Protocols & Mechanics
    - Modified EUI-64 IID
      - Split 48-bit MAC in half
      - Insert `FFFE` in middle
      - Invert 7th bit (Universal/Local)
    - SLAAC 3-Phase Workflow
      - Phase 1 (NDP): RS (`FF02::2`) & RA (`FF02::1`) - Learns Prefix & Gateway
      - Phase 2 (IID): EUI-64 or Random Interface ID
      - Phase 3 (NDP): DAD via NS (`FF02::1:FFxx:xxxx`)
    - Solicited-Node Multicast Derivation
      - Fixed Prefix: `FF02::1:FF`
      - Appends last 24 bits (6 hex digits) of Unicast IP
      - Replaces IPv4 ARP broadcasts
    - Routing & Protocol Rules
      - LLA Next-Hop MUST specify exit interface
      - OSPFv3 and EIGRPv6 form neighbors over LLA
</script>
</div>
</div>

<script src="https://cdn.jsdelivr.net/npm/markmap-autoloader"></script>
