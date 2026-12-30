# Interactive IPv6 Mindmap

<section style="max-width: 720px !important; margin: 0 0 2rem 0; padding: 1.25rem 1.5rem; background: #181825; border-left: 4px solid #89b4fa; border-radius: 6px; font-family: system-ui, -apple-system, sans-serif;">
  <p style="margin: 0 0 0.75rem 0; color: #cdd6f4; font-size: 1rem; line-height: 1.6;">
    My interactive, collapsible visual guide to all IPv6 address classifications, concrete Cisco IOS configuration commands and host address generation mechanics.
  </p>
  <p style="margin: 0 0 0.35rem 0; color: #89b4fa; font-size: 0.95rem; font-weight: 600;">
    Key Notes — Neighbor Advertisement (NA, ICMPv6 Type 136):
  </p>
  <ol style="margin: 0; padding-left: 1.25rem; color: #cdd6f4; font-size: 0.95rem; line-height: 1.6;">
    <li><strong>In DAD:</strong> Receiving an NA (Type 136) means a duplicate address conflict occurred (silence = success).</li>
    <li><strong>In ARP Replacement:</strong> Receiving an NA (Type 136) delivers the neighbor's MAC address so communication can begin.</li>
  </ol>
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
  background: #181825 !important;
  border: 1px solid #313244 !important;
  border-radius: 10px !important;
  overflow: hidden !important;
}
.markmap-wrapper:fullscreen {
  width: 100vw !important;
  height: 100vh !important;
  left: 0 !important;
  transform: none !important;
  margin: 0 !important;
  border: none !important;
  border-radius: 0 !important;
}
.markmap {
  width: 100% !important;
  height: 82vh !important;
  min-height: 750px !important;
}
.markmap-wrapper:fullscreen .markmap {
  height: 100vh !important;
}
.markmap > svg { width: 100% !important; height: 100% !important; }
.markmap-foreign, .markmap-foreign div { color: #e2e8f0 !important; }
.markmap-foreign code { background: #313244 !important; color: #89b4fa !important; padding: 2px 5px !important; border-radius: 4px !important; }
.mm-fs-btn {
  position: absolute !important;
  top: 12px !important;
  right: 12px !important;
  z-index: 20 !important;
  background: #313244 !important;
  color: #cdd6f4 !important;
  border: 1px solid #45475a !important;
  border-radius: 6px !important;
  padding: 6px 12px !important;
  font-size: 13px !important;
  font-family: system-ui, -apple-system, sans-serif !important;
  cursor: pointer !important;
  transition: background 0.15s ease, border-color 0.15s ease !important;
}
.mm-fs-btn:hover {
  background: #45475a !important;
  border-color: #89b4fa !important;
  color: #ffffff !important;
}
</style>

<div class="markmap-wrapper" id="mm-container">
<button type="button" class="mm-fs-btn" id="mm-fs-toggle" onclick="toggleMarkmapFullscreen()">⛶ Fullscreen</button>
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
        - `FF08::` Organisation-Local
        - `FF0E::` Global Routable across public Internet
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
      - Phase 1 (NDP): RS (`FF02::2`) ICMPv6 type 133 & RA (`FF02::1`) type 134 - Learns Prefix & Gateway
      - Phase 2 (IID): EUI-64 or Random Interface ID
      - Phase 3 (NDP): DAD via NS ICMPv6 type 135 (`FF02::1:FFxx:xxxx`)
    - NDP Layer 2 Resolution (Replaces IPv4 ARP)
      - NS (Type 135): Sent to target's Solicited-Node Multicast (`FF02::1:FFxx:xxxx`) asking for MAC
      - NA (Type 136): Sent unicast back to requester with target's MAC address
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
<script>
function toggleMarkmapFullscreen() {
  const el = document.getElementById('mm-container');
  if (!document.fullscreenElement) {
    el.requestFullscreen().catch(() => {});
  } else {
    document.exitFullscreen();
  }
}
document.addEventListener('fullscreenchange', () => {
  const btn = document.getElementById('mm-fs-toggle');
  if (btn) {
    btn.textContent = document.fullscreenElement ? '✕ Exit Fullscreen' : '⛶ Fullscreen';
  }
});
</script>
