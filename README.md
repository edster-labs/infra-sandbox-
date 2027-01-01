<div class="brief-container">
<p>My centralized engineering sandbox and laboratory notebook. This workspace tracks system configurations, 
  active network deployments, and cross-layer OSI threat mitigations—built as a permanent cryptographic reference ledger for long-term engineering continuity.
  As an active lab, this site is an ongoing work in progress.
</p> 
</div>

## 📂 Repository Directory

<div style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace; line-height: 1.8; font-size: 18px;">
  <ul style="list-style-type: disc; margin: 10px 0; padding-left: 20px;">
    <li style="margin-bottom: 6px;">⚙️ <strong>System Architecture:</strong> <a href="./system-architecture/">Go to Infrastructure Blueprints</a></li>
    <li style="margin-bottom: 6px;">📑 <strong>Cheat Sheets:</strong> <a href="./cheat-sheets/">Go to Reference Guides</a></li>
    <li style="margin-bottom: 6px;">🏃 <strong>EVE-NG Guides:</strong> <a href="./eve-ng-guides/">Go to Deployment Documentation</a></li>
    <li style="margin-bottom: 6px;">💻 <strong>Network Labs:</strong> <a href="./network-labs/">Go to Lab Topologies</a></li>
    <li style="margin-bottom: 6px;">🛡️ <strong>Security Notebook:</strong> <a href="./sec-notebook/">Go to Security Matrix</a></li>
    <li style="margin-bottom: 6px;">🧭 <strong>Site Design:</strong> <a href="./system-architecture/repository-design.html">Go to System Architecture</a></li>
  </ul>
</div>

<!-- tree -->
## 🌐 Technical Site Tree

<div class="site-tree-container" style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace; line-height: 1.6; font-size: 20px; color: #e2e8f0;">
  <span style="margin: 0; font-weight: bold; font-size: 20px; display: block; color: #ffffff;">📂 Site Tree</span>

  <ul style="list-style-type: none; margin: 10px 0 0 0; padding-left: 20px; border-left: 1px dashed #CCCCCC; list-style: none;">
<li style="margin-top: 10px;">

<details style="cursor: pointer;">
<summary style="font-weight: bold; color: #f1f5f9;">📁 [cheat-sheets]</summary>
<ul style="list-style-type: none; padding-left: 20px; margin-top: 4px;">
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./cheat-sheets/dns-resolver-hierarchy.md" style="font-weight: 600; font-size: 17px;">dns-resolver-hierarchy.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (DNS Resolver Hierarchy)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./cheat-sheets/linux-dhcp-dnsmasq-setup.md" style="font-weight: 600; font-size: 17px;">linux-dhcp-dnsmasq-setup.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Linux Network Administration: Building Isolated DHCP Core Nodes)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./cheat-sheets/linux-ip-route-cheat-sheet.md" style="font-weight: 600; font-size: 17px;">linux-ip-route-cheat-sheet.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Linux Network Administration: Interface IP & Route Management)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./cheat-sheets/linux-netplan-configuration.md" style="font-weight: 600; font-size: 17px;">linux-netplan-configuration.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Linux Netplan Interface Configuration)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./cheat-sheets/vm-and-eve-ng-lab-optimization.md" style="font-weight: 600; font-size: 17px;">vm-and-eve-ng-lab-optimization.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Lenovo ThinkBook 16 G7 — VMware Workstation & EVE-NG Lab Optimization)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./cheat-sheets/win-powershell-firewall-rules.md" style="font-weight: 600; font-size: 17px;">win-powershell-firewall-rules.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Windows PowerShell Advanced NetFirewall Configurations)</span></li>
</ul>
</details>

</li>
<li style="margin-top: 10px;">

<details style="cursor: pointer;">
<summary style="font-weight: bold; color: #f1f5f9;">📁 [eve-ng-guides]</summary>
<ul style="list-style-type: none; padding-left: 20px; margin-top: 4px;">
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./eve-ng-guides/cisco-iol-installation-guide.md" style="font-weight: 600; font-size: 17px;">cisco-iol-installation-guide.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Cisco IOS-on-Linux (IOL/IOU) Images & Licensing Integration)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./eve-ng-guides/cisco-iosv-qemu-installation.md" style="font-weight: 600; font-size: 17px;">cisco-iosv-qemu-installation.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Cisco IOSvL2 (QEMU Image) Appliance Deployment Setup)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./eve-ng-guides/eve-bridge-deadlock-fix.md" style="font-weight: 600; font-size: 17px;">eve-bridge-deadlock-fix.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Resolving Linux Networking Service Deadlocks & Phantom Bridges)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./eve-ng-guides/eve-bridge-speed-optimization.md" style="font-weight: 600; font-size: 17px;">eve-bridge-speed-optimization.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Tuning EVE-NG Kernel Bridges & Fixing DHCP Blackouts)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./eve-ng-guides/eve-gui-recovery-protocol.md" style="font-weight: 600; font-size: 17px;">eve-gui-recovery-protocol.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Diagnostic & Recovery Protocol for EVE-NG GUI Login Failures)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./eve-ng-guides/eve-node-template-naming.md" style="font-weight: 600; font-size: 17px;">eve-node-template-naming.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Modifying Default EVE-NG Node Templates & Hostnames)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./eve-ng-guides/eve-qemu-directory-rules.md" style="font-weight: 600; font-size: 17px;">eve-qemu-directory-rules.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (EVE-NG QEMU Appliance Directory Strategy & Image Provisioning)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./eve-ng-guides/eve-virtual-cable-lifecycle.md" style="font-weight: 600; font-size: 17px;">eve-virtual-cable-lifecycle.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Technical Analysis: The Lifecycle of a Virtual Cable Interface)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./eve-ng-guides/eve-vmware-nic-mapping.md" style="font-weight: 600; font-size: 17px;">eve-vmware-nic-mapping.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (EVE-NG to VMware Interface Matrix & Topology Bridging)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./eve-ng-guides/how-to-add-lubuntu-qemu-to-eveng.md" style="font-weight: 600; font-size: 17px;">how-to-add-lubuntu-qemu-to-eveng.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Installing Lubuntu QEMU Nodes in EVE-NG Community Edition)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./eve-ng-guides/linux-apt-dependency-repair.md" style="font-weight: 600; font-size: 17px;">linux-apt-dependency-repair.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Linux System Administration: Repairing Corrupted APT Package Lists)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./eve-ng-guides/lubuntu-node-setup-and-template-management.md" style="font-weight: 600; font-size: 17px;">lubuntu-node-setup-and-template-management.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (EVE-NG Lubuntu Node Setup & Template Management)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./eve-ng-guides/qemu-image-baking-guide.md" style="font-weight: 600; font-size: 17px;">qemu-image-baking-guide.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (QEMU Master Image Building & Snapshot Commit Process)</span></li>
</ul>
</details>

</li>
<li style="margin-top: 10px;">

<details style="cursor: pointer;">
<summary style="font-weight: bold; color: #f1f5f9;">📁 [network-labs]</summary>
<ul style="list-style-type: none; padding-left: 20px; margin-top: 4px;">
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./network-labs/Dual-Stack-addressing-and-IPv6-Static-Routing.md" style="font-weight: 600; font-size: 17px;">Dual-Stack-addressing-and-IPv6-Static-Routing.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Lab 1: Dual-Stack Addressing & IPv6 Static Routing)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./network-labs/cisco-eigrp-routing-lab.md" style="font-weight: 600; font-size: 17px;">cisco-eigrp-routing-lab.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Lab: EIGRP Multi-Router Architecture & Path Manipulation)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./network-labs/cisco-ospfv2-multi-area.md" style="font-weight: 600; font-size: 17px;">cisco-ospfv2-multi-area.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Case Study: Multi-Area OSPFv2, HSRP Redundancy & Dual-ISP Failover)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./network-labs/cisco-ospfv2-single-area.md" style="font-weight: 600; font-size: 17px;">cisco-ospfv2-single-area.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Case Study: OSPFv2 Single-Area Core Topology & VLSM Design)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./network-labs/cisco-ripv2-routing-lab.md" style="font-weight: 600; font-size: 17px;">cisco-ripv2-routing-lab.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Lab: RIPv2 Dynamic Routing & Passive Interface Optimization)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./network-labs/dhcp-relay-concept-and-implementation.md" style="font-weight: 600; font-size: 17px;">dhcp-relay-concept-and-implementation.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Lab: Layer 3 DHCP Relay Topology)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./network-labs/dhcp-relay-concept-with-layer2-switch.md" style="font-weight: 600; font-size: 17px;">dhcp-relay-concept-with-layer2-switch.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Lab: Layer 2 DHCP Relay Topology)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./network-labs/inception-bridge-routing-project.md" style="font-weight: 600; font-size: 17px;">inception-bridge-routing-project.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Project: The Inception Bridge & Isolated Routing Matrix)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./network-labs/ipv6-mind_map.md" style="font-weight: 600; font-size: 17px;">ipv6-mind_map.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Interactive IPv6 Mindmap)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./network-labs/ipv6-to-do-list.md" style="font-weight: 600; font-size: 17px;">ipv6-to-do-list.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (🌐 IPv6 EVE-NG Lab To-Do List)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./network-labs/isolated-ad-multihomed-env.md" style="font-weight: 600; font-size: 17px;">isolated-ad-multihomed-env.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Project: Isolated Active Directory Multi-Homed Lab Environment)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./network-labs/lubuntu-internet-rdp-bake.md" style="font-weight: 600; font-size: 17px;">lubuntu-internet-rdp-bake.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Deploying High-Performance RDP Access on Isolated Linux Lab Nodes)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./network-labs/root_guard_behavior.md" style="font-weight: 600; font-size: 17px;">root_guard_behavior.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Root Guard Behavior Lab)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./network-labs/tls-cipher-negotiation-analysis.md" style="font-weight: 600; font-size: 17px;">tls-cipher-negotiation-analysis.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Project: Analyzing Cryptographic TLS Handshake Failures & Cipher Selection)</span></li>
</ul>
</details>

</li>
<li style="margin-top: 10px;">

<details style="cursor: pointer;">
<summary style="font-weight: bold; color: #f1f5f9;">📁 [sec-notebook]</summary>
<ul style="list-style-type: none; padding-left: 20px; margin-top: 4px;">
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./sec-notebook/cryptography-cipher-theory.md" style="font-weight: 600; font-size: 17px;">cryptography-cipher-theory.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Cryptographic Reference: Parsing TLS 1.2 vs. TLS 1.3 Ciphers)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./sec-notebook/wireless-security-evolution.md" style="font-weight: 600; font-size: 17px;">wireless-security-evolution.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Reference: Wireless Security Frameworks & Encryption Engines)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./sec-notebook/wpa3-sae-fourway-handshake.md" style="font-weight: 600; font-size: 17px;">wpa3-sae-fourway-handshake.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Technical Analysis: WPA3 SAE (Dragonfly) & The 4-Way Handshake)</span></li>
<li style="margin-top: 6px; margin-bottom: 4px; font-size: 17px; color: #cbd5e1;">├── 📂 <a href="./sec-notebook/ddos-attack-classifications/" style="font-weight: 700; font-size: 17px;">[ddos-attack-classifications]</a></li>
<li style="margin-top: 6px; margin-bottom: 4px; font-size: 17px; color: #cbd5e1;">├── 📂 <strong style="font-weight: 700; font-size: 17px; color: #f1f5f9;">[layer-1-physical]</strong></li>
<li style="margin-bottom: 4px; font-size: 17px;">&nbsp;&nbsp;&nbsp;&nbsp;├── <a href="./sec-notebook/ddos-attack-classifications/layer-1-physical/physical-layer-security-framework.md" style="font-weight: 600; font-size: 17px;">physical-layer-security-framework.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Physical layer)</span></li>
<li style="margin-top: 6px; margin-bottom: 4px; font-size: 17px; color: #cbd5e1;">├── 📂 <strong style="font-weight: 700; font-size: 17px; color: #f1f5f9;">[layer-2-data-link]</strong></li>
<li style="margin-bottom: 4px; font-size: 17px;">&nbsp;&nbsp;&nbsp;&nbsp;├── <a href="./sec-notebook/ddos-attack-classifications/layer-2-data-link/l2-mitigation-framework.md" style="font-weight: 600; font-size: 17px;">l2-mitigation-framework.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Data link layer)</span></li>
<li style="margin-top: 6px; margin-bottom: 4px; font-size: 17px; color: #cbd5e1;">├── 📂 <strong style="font-weight: 700; font-size: 17px; color: #f1f5f9;">[layer-3-network]</strong></li>
<li style="margin-bottom: 4px; font-size: 17px;">&nbsp;&nbsp;&nbsp;&nbsp;├── <a href="./sec-notebook/ddos-attack-classifications/layer-3-network/cloud-scrubbing-framework.md" style="font-weight: 600; font-size: 17px;">cloud-scrubbing-framework.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Network Layer (Volume & Routing Protection))</span></li>
<li style="margin-top: 6px; margin-bottom: 4px; font-size: 17px; color: #cbd5e1;">├── 📂 <strong style="font-weight: 700; font-size: 17px; color: #f1f5f9;">[layer-4-transport]</strong></li>
<li style="margin-bottom: 4px; font-size: 17px;">&nbsp;&nbsp;&nbsp;&nbsp;├── <a href="./sec-notebook/ddos-attack-classifications/layer-4-transport/tcp-syn-udp-flood-mitigation.md" style="font-weight: 600; font-size: 17px;">tcp-syn-udp-flood-mitigation.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Transport Layer & Protocol Flood Protection)</span></li>
<li style="margin-top: 6px; margin-bottom: 4px; font-size: 17px; color: #cbd5e1;">├── 📂 <strong style="font-weight: 700; font-size: 17px; color: #f1f5f9;">[layer-5-session]</strong></li>
<li style="margin-bottom: 4px; font-size: 17px;">&nbsp;&nbsp;&nbsp;&nbsp;├── <a href="./sec-notebook/ddos-attack-classifications/layer-5-session/session-exhaustion-mitigation.md" style="font-weight: 600; font-size: 17px;">session-exhaustion-mitigation.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Session Layer (Connection Control & State Protection))</span></li>
<li style="margin-top: 6px; margin-bottom: 4px; font-size: 17px; color: #cbd5e1;">├── 📂 <strong style="font-weight: 700; font-size: 17px; color: #f1f5f9;">[layer-6-presentation]</strong></li>
<li style="margin-bottom: 4px; font-size: 17px;">&nbsp;&nbsp;&nbsp;&nbsp;├── <a href="./sec-notebook/ddos-attack-classifications/layer-6-presentation/tls-ssl-handshake-defenses.md" style="font-weight: 600; font-size: 17px;">tls-ssl-handshake-defenses.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Presentation layer)</span></li>
<li style="margin-top: 6px; margin-bottom: 4px; font-size: 17px; color: #cbd5e1;">├── 📂 <strong style="font-weight: 700; font-size: 17px; color: #f1f5f9;">[layer-7-application]</strong></li>
<li style="margin-bottom: 4px; font-size: 17px;">&nbsp;&nbsp;&nbsp;&nbsp;├── <a href="./sec-notebook/ddos-attack-classifications/layer-7-application/application-layer-waf-framework.md" style="font-weight: 600; font-size: 17px;">application-layer-waf-framework.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (Application Layer & Web Application Firewall (WAF) Protections)</span></li>
</ul>
</details>

</li>
<li style="margin-top: 10px;">

<details style="cursor: pointer;">
<summary style="font-weight: bold; color: #f1f5f9;">📁 [system-architecture]</summary>
<ul style="list-style-type: none; padding-left: 20px; margin-top: 4px;">
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./system-architecture/ci-cd-ui-ux-frameworks.md" style="font-weight: 600; font-size: 17px;">ci-cd-ui-ux-frameworks.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (🔄 Real-World Case Study: Applying CI/CD and UI/UX to This Sandbox)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./system-architecture/pipeline-architecture.md" style="font-weight: 600; font-size: 17px;">pipeline-architecture.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (🛠️ Autonomous Documentation Engine & CI/CD Pipeline Architecture)</span></li>
<li style="margin-bottom: 4px; font-size: 17px;">├── <a href="./system-architecture/repository-design.md" style="font-weight: 600; font-size: 17px;">repository-design.md</a> <span style="color: #cbd5e1; font-size: 17px;">... (🧭 Architectural Blueprint)</span></li>
</ul>
</details>

</li>
</ul>
</div>

<!-- endtree -->
