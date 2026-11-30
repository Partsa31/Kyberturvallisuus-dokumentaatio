# 🌐 Networking Project Vault: Complete Hands-On Study Guide & Lab Manual

> **Build Networks. Diagnose Faults. Explain Your Decisions.**  
> *A comprehensive, self-paced engineering handbook covering 10 Core Networking Projects—from Layer 2 switching and Wireshark packet analysis to multi-provider BGP routing, WireGuard VPNs, and full-stack observability.*

---

## 📋 Table of Contents

- [Curriculum Overview (TL;DR)](#-curriculum-overview-tldr)
- [Lab Environment Prerequisites](#-lab-environment-prerequisites)
- [Project 01: Small Office LAN & Packet Investigation](#-project-01-small-office-lan--packet-investigation)
- [Project 02: VLAN Segmentation & Inter-VLAN Policy](#-project-02-vlan-segmentation--inter-vlan-policy)
- [Project 03: DHCP, DNS & Dual-Stack Services](#-project-03-dhcp-dns--dual-stack-services)
- [Project 04: Multi-Site Static Routing & Path Diagnosis](#-project-04-multi-site-static-routing--path-diagnosis)
- [Project 05: OSPF Routing & Link Recovery](#-project-05-ospf-routing--link-recovery)
- [Project 06: BGP Multi-Provider Routing & Prefix Policy](#-project-06-bgp-multi-provider-routing--prefix-policy)
- [Project 07: Stateful Firewall & NAT Gateway](#-project-07-stateful-firewall--nat-gateway)
- [Project 08: WireGuard Branch VPN & Route Troubleshooting](#-project-08-wireguard-branch-vpn--route-troubleshooting)
- [Project 09: HTTPS Reverse Proxy & Service Isolation](#-project-09-https-reverse-proxy--service-isolation)
- [Project 10: Network Monitoring & Performance Investigation](#-project-10-network-monitoring--performance-investigation)
- [Master Verification & Architectural Defense Checklist](#-master-verification--architectural-defense-checklist)

---

## 📊 Curriculum Overview (TL;DR)

| ID | Project Title | Level | Primary Learning Objective | Key Outputs & Lab Scope | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **01** | **Small Office LAN & Packet Investigation** | Beginner | Review core networking concepts and end-to-end capture in a small LAN environment. | Two-node LAN, traffic capture (Wireshark/tcpdump), encapsulation analysis. | [ ] |
| **02** | **VLAN Segmentation & Inter-VLAN Policy** | Intermediate | Practice VLAN segmentation, trunking, and inter-VLAN routing enforcement. | VLANs (VLAN 10 / VLAN 20), 802.1Q trunking, L3 gateway, inter-VLAN ACLs. | [ ] |
| **03** | **DHCP, DNS & Dual-Stack Services** | Beginner–Intermediate | Configure DHCPv4/DHCPv6 and DNS for a lab network with hostname resolution. | DHCPv4, DHCPv6 (SLAAC), DNS caching/authoritative records, dual-stack verification. | [ ] |
| **04** | **Multi-Site Static Routing & Path Diagnosis** | Intermediate | Build a multi-site network with static routing and verify end-to-end reachability. | Static routing across multiple hops, path tracing (`traceroute`/`mtr`), ICMP troubleshooting. | [ ] |
| **05** | **OSPF Routing & Link Recovery** | Intermediate | Establish an OSPF network, verify adjacency/routing, and test link failover. | Single-area OSPF (`Area 0`), LSDB/adjacency inspection, link failure & convergence tests. | [ ] |
| **06** | **BGP Multi-Provider Routing & Prefix Policy** | Advanced | Build a BGP multi-provider routing scenario and apply a prefix policy. | eBGP with two upstream ISPs (`AS65001`, `AS65002`), prefix filtering, path manipulation. | [ ] |
| **07** | **Stateful Firewall & NAT Gateway** | Intermediate | Configure a stateful firewall and NAT gateway, and verify traffic filtering. | Stateful firewall rules (`nftables`/`iptables`), SNAT/DNAT policies, session tracking. | [ ] |
| **08** | **WireGuard Branch VPN & Route Troubleshooting** | Intermediate | Set up a WireGuard VPN for a branch site and troubleshoot routing issues. | WireGuard encrypted tunnel, `AllowedIPs` cryptokey routing, MTU/MSS & route validation. | [ ] |
| **09** | **HTTPS Reverse Proxy & Service Isolation** | Intermediate | Publish a web service via a reverse proxy, apply access control, and verify TLS. | Reverse proxy (`Nginx`/`Caddy`), TLS certificates, backend network isolation. | [ ] |
| **10** | **Network Monitoring & Performance Investigation** | Intermediate | Set up network monitoring tools, establish a baseline, and analyze an incident. | Prometheus/Grafana metrics, `iperf3` baseline, packet loss/jitter incident timeline. | [ ] |

---

## 🛠️ Lab Environment Prerequisites

To execute these labs on your local machine or a cloud VM, you can use **Containerlab**, **GNS3**, **EVE-NG**, or **Linux Network Namespaces (`ip netns`)**. All CLI commands below are written to be directly executable on modern Linux distributions (Ubuntu/Debian/Alpine) or FRRouting (FRR) containers.

```bash
# Verify essential networking tools are installed on your host/containers
sudo apt-get update && sudo apt-get install -y \
  iproute2 iputils-ping traceroute mtr-tiny tcpdump tshark \
  dnsutils curl netcat-openbsd iperf3 nftables wireguard-tools
```

---

## 🔌 Project 01: Small Office LAN & Packet Investigation

### 1. Architectural Theory & Deep Dive
Before packets traverse the global internet, they must navigate a local broadcast domain. Understanding the **OSI Encapsulation Model** at Layers 1–4 is mandatory for diagnosing why two hosts on the same subnet fail to communicate:
* **Layer 2 (Data Link):** Uses 48-bit MAC addresses (`ff:ff:ff:ff:ff:ff` for broadcast). Switches build a **MAC Address Table (CAM table)** dynamically by inspecting the *Source MAC* of incoming frames and aging entries out (typically after 300 seconds).
* **ARP (Address Resolution Protocol):** Resolves a known Layer 3 IPv4 address into an unknown Layer 2 MAC address. ARP Requests are broadcast (`ff:ff:ff:ff:ff:ff`); ARP Replies are unicast.
* **Layer 3 (Network):** Uses IPv4/IPv6 logical addressing and subnet masks to determine whether a destination resides on the local link (via bitwise `AND`: $\text{IP} \land \text{Mask}$) or requires forwarding to a Default Gateway.
* **Layer 4 (Transport):** Distinguishes applications via ports and manages state (TCP 3-way handshake: `SYN` $\rightarrow$ `SYN-ACK` $\rightarrow$ `ACK` vs. stateless UDP).

### 2. Topology & Addressing
```text
[ Node-A (192.168.10.10/24) ] <---> [ L2 Switch (br0) ] <---> [ Node-B (192.168.10.20/24) ]
```

### 3. Hands-On Execution Steps
1. **Provision Two Isolated Nodes Connected via a Linux Bridge (Switch):**
   ```bash
   # Create network namespaces and virtual bridge
   sudo ip netns add node-a
   sudo ip netns add node-b
   sudo ip link add br0 type bridge && sudo ip link set br0 up

   # Create veth pairs and attach to bridge
   sudo ip link add veth-a type veth peer name br-a
   sudo ip link add veth-b type veth peer name br-b
   sudo ip link set veth-a netns node-a
   sudo ip link set veth-b netns node-b
   sudo ip link set br-a master br0 && sudo ip link set br-a up
   sudo ip link set br-b master br0 && sudo ip link set br-b up

   # Configure IP addresses and bring up loopback/interfaces
   sudo ip netns exec node-a ip addr add 192.168.10.10/24 dev veth-a
   sudo ip netns exec node-a ip link set veth-a up
   sudo ip netns exec node-b ip addr add 192.168.10.20/24 dev veth-b
   sudo ip netns exec node-b ip link set veth-b up
   ```

2. **Capture Traffic & Generate End-to-End Flows:**
   ```bash
   # Start packet capture in background on Node-A
   sudo ip netns exec node-a tcpdump -i veth-a -w /tmp/project01_lan.pcap &
   TCPDUMP_PID=$!

   # Flush ARP cache to force ARP resolution, then send ICMP and HTTP traffic
   sudo ip netns exec node-a ip neigh flush all
   sudo ip netns exec node-b python3 -m http.server 8080 &
   HTTP_PID=$!
   sleep 1

   sudo ip netns exec node-a ping -c 3 192.168.10.20
   sudo ip netns exec node-a curl -s http://192.168.10.20:8080 > /dev/null

   # Stop capture and web server
   sudo kill $TCPDUMP_PID $HTTP_PID
   ```

3. **Analyze the Capture in Wireshark / TShark:**
   ```bash
   # Inspect exact frame-by-frame encapsulation
   tshark -r /tmp/project01_lan.pcap -Y "arp || icmp || tcp.port == 8080"
   ```

### 4. Verification & Troubleshooting Checklist
* **CAM Table Inspection:** Run `bridge fdb show br br0` to confirm the switch learned both `veth-a` and `veth-b` MAC addresses on their respective bridge ports.
* **ARP Verification:** Run `sudo ip netns exec node-a ip neigh show` to verify `192.168.10.20` is in the `REACHABLE` state.
* **Packet Dissection Check:** Confirm in your `.pcap` file that Packet #1 is an `ARP Who has 192.168.10.20? Tell 192.168.10.10` broadcast, followed immediately by unicast ARP reply, ICMP Echo/Reply, and a clean TCP 3-way handshake (`SYN`, `SYN-ACK`, `ACK`) prior to the `HTTP GET`.

---

## 🏷️ Project 02: VLAN Segmentation & Inter-VLAN Policy

### 1. Architectural Theory & Deep Dive
Flat Layer 2 networks suffer from unbounded broadcast storms and zero lateral security isolation. **IEEE 802.1Q VLANs** logically partition a single physical switch into multiple isolated broadcast domains:
* **Access Ports:** Belong to a single untagged VLAN (e.g., VLAN 10 for Staff, VLAN 20 for Servers). End hosts are completely unaware of VLAN tags.
* **Trunk Ports:** Carry traffic for multiple VLANs simultaneously between switches or to a router by inserting a **4-byte 802.1Q Tag** (containing the `0x8100` TPID and a 12-bit VLAN ID supporting $2^{12} - 2 = 4094$ VLANs) between the Source MAC and EtherType fields.
* **Inter-VLAN Routing (Router-on-a-Stick / SVI):** Because VLANs are separate Layer 3 subnets, devices in VLAN 10 cannot reach VLAN 20 without passing through a Layer 3 gateway (using 802.1Q sub-interfaces like `eth0.10` and `eth0.20`), where firewall/ACL policies can inspect and filter east-west traffic.

### 2. Topology & Addressing
```text
[ Staff-PC (VLAN 10: 10.10.10.10/24) ] ---\
                                          [ VLAN-Aware Switch ] ===(802.1Q Trunk)===> [ L3 Gateway Router ]
[ App-Srv  (VLAN 20: 10.10.20.20/24) ] ---/                                             ├── eth0.10: 10.10.10.1/24
                                                                                        └── eth0.20: 10.10.20.1/24
```

### 3. Hands-On Execution Steps
1. **Configure a VLAN-Aware Linux Bridge & Trunk Link:**
   ```bash
   # Create VLAN-filtering bridge
   sudo ip link add br-vlan type bridge vlan_filtering 1
   sudo ip link set br-vlan up

   # Create namespaces for Staff (VLAN 10), Server (VLAN 20), and L3 Router
   for ns in staff-pc app-srv l3-gw; do sudo ip netns add $ns; done

   # Attach Staff-PC to Access Port VLAN 10
   sudo ip link add veth-staff type veth peer name sw-staff
   sudo ip link set veth-staff netns staff-pc
   sudo ip link set sw-staff master br-vlan && sudo ip link set sw-staff up
   sudo bridge vlan del vid 1 dev sw-staff
   sudo bridge vlan add vid 10 pvid untagged dev sw-staff

   # Attach App-Srv to Access Port VLAN 20
   sudo ip link add veth-srv type veth peer name sw-srv
   sudo ip link set veth-srv netns app-srv
   sudo ip link set sw-srv master br-vlan && sudo ip link set sw-srv up
   sudo bridge vlan del vid 1 dev sw-srv
   sudo bridge vlan add vid 20 pvid untagged dev sw-srv

   # Attach L3 Gateway via 802.1Q Tagged Trunk Port (VLANs 10 & 20)
   sudo ip link add veth-gw type veth peer name sw-gw
   sudo ip link set veth-gw netns l3-gw
   sudo ip link set sw-gw master br-vlan && sudo ip link set sw-gw up
   sudo bridge vlan del vid 1 dev sw-gw
   sudo bridge vlan add vid 10 dev sw-gw
   sudo bridge vlan add vid 20 dev sw-gw
   ```

2. **Configure Router-on-a-Stick Sub-Interfaces & Host Gateways:**
   ```bash
   # Configure L3 Gateway sub-interfaces and enable IPv4 forwarding
   sudo ip netns exec l3-gw ip link set veth-gw up
   sudo ip netns exec l3-gw ip link add link veth-gw name veth-gw.10 type vlan id 10
   sudo ip netns exec l3-gw ip link add link veth-gw name veth-gw.20 type vlan id 20
   sudo ip netns exec l3-gw ip addr add 10.10.10.1/24 dev veth-gw.10
   sudo ip netns exec l3-gw ip addr add 10.10.20.1/24 dev veth-gw.20
   sudo ip netns exec l3-gw ip link set veth-gw.10 up
   sudo ip netns exec l3-gw ip link set veth-gw.20 up
   sudo ip netns exec l3-gw sysctl -w net.ipv4.ip_forward=1

   # Configure Staff-PC & App-Srv IPs and default routes
   sudo ip netns exec staff-pc ip addr add 10.10.10.10/24 dev veth-staff
   sudo ip netns exec staff-pc ip link set veth-staff up
   sudo ip netns exec staff-pc ip route add default via 10.10.10.1

   sudo ip netns exec app-srv ip addr add 10.10.20.20/24 dev veth-srv
   sudo ip netns exec app-srv ip link set veth-srv up
   sudo ip netns exec app-srv ip route add default via 10.10.20.1
   ```

3. **Enforce Inter-VLAN Access Control Policy:**
   Allow Staff (`VLAN 10`) to access HTTP (`TCP/80`) on App-Srv (`VLAN 20`), but block ICMP/SSH and block App-Srv from initiating connections back into Staff (`VLAN 10`):
   ```bash
   sudo ip netns exec l3-gw nft add table inet inter_vlan_policy
   sudo ip netns exec l3-gw nft 'add chain inet inter_vlan_policy forward { type filter hook forward priority 0; policy drop; }'
   sudo ip netns exec l3-gw nft 'add rule inet inter_vlan_policy forward ct state established,related accept'
   sudo ip netns exec l3-gw nft 'add rule inet inter_vlan_policy forward iifname "veth-gw.10" oifname "veth-gw.20" tcp dport 80 accept'
   ```

### 4. Verification & Troubleshooting Checklist
* **VLAN Database Audit:** Run `bridge vlan show` and confirm `sw-staff` shows `10 PVID Egress Untagged`, `sw-srv` shows `20 PVID Egress Untagged`, and `sw-gw` shows `10`, `20` (tagged).
* **Policy Enforcement Test:**
  * `sudo ip netns exec staff-pc ping -c 2 10.10.20.20` $\rightarrow$ **Must Fail** (dropped by inter-VLAN policy).
  * `sudo ip netns exec staff-pc curl -I http://10.10.20.20` $\rightarrow$ **Must Succeed** (if HTTP listener is active on `app-srv`).
* **Common Pitfall:** Native VLAN mismatch or forgetting `sysctl -w net.ipv4.ip_forward=1` on the L3 gateway.

---

## 🌍 Project 03: DHCP, DNS & Dual-Stack Services

### 1. Architectural Theory & Deep Dive
Hardcoding static IP addresses does not scale, and modern enterprise networks operate in **Dual-Stack** mode (running IPv4 and IPv6 concurrently):
* **DHCPv4 (DORA Process):** Uses UDP ports `67` (server) and `68` (client). Follows a four-step exchange: **D**iscover (broadcast), **O**ffer, **R**equest, **A**cknowledge, leasing an IPv4 address, subnet mask, default gateway, and DNS server.
* **IPv6 Addressing (SLAAC vs. DHCPv6):**
  * **NDP (Neighbor Discovery Protocol):** Replaces ARP using ICMPv6 messages: Router Solicitation (`RS`, Type 133) and Router Advertisement (`RA`, Type 134).
  * **SLAAC (Stateless Address Autoconfiguration):** Hosts combine the `/64` prefix advertised in an `RA` with a 64-bit Interface Identifier (EUI-64 or privacy-randomized) to self-configure a Global Unicast Address (`2001:db8:...`).
  * **DHCPv6 (Stateless vs. Stateful):** Controlled by the `M` (Managed) and `O` (Other Configuration) flags inside Router Advertisements. Stateless DHCPv6 provides DNS server options (`RDNSS`) alongside SLAAC addressing; Stateful DHCPv6 assigns the IPv6 address itself via UDP ports `546`/`547`.
* **DNS (Domain Name System):** Translates human-readable FQDNs into `A` (IPv4) and `AAAA` (IPv6) records using recursive caching resolvers and authoritative zones.

### 2. Hands-On Execution Steps
1. **Configure Dual-Stack Gateway Interfaces (`dnsmasq` + `radvd`):**
   ```bash
   # Assign Dual-Stack IPs to Gateway interface
   sudo ip netns exec l3-gw ip addr add 10.10.30.1/24 dev veth-gw.30
   sudo ip netns exec l3-gw ip -6 addr add 2001:db8:30::1/64 dev veth-gw.30
   sudo ip netns exec l3-gw sysctl -w net.ipv6.conf.all.forwarding=1
   ```

2. **Deploy `dnsmasq` for DHCPv4, Stateless DHCPv6, and Local DNS:**
   ```bash
   cat << 'EOF' > /tmp/dnsmasq_lab.conf
   interface=veth-gw.30
   bind-interfaces
   # DHCPv4 Pool
   dhcp-range=10.10.30.100,10.10.30.200,255.255.255.0,12h
   dhcp-option=option:router,10.10.30.1
   dhcp-option=option:dns-server,10.10.30.1

   # IPv6 Router Advertisements + Stateless DHCPv6 (O-flag)
   enable-ra
   dhcp-range=2001:db8:30::100,2001:db8:30::200,ra-stateless,64,12h
   dhcp-option=option6:dns-server,[2001:db8:30::1]

   # Authoritative Local Lab DNS Records
   domain=lab.local
   local=/lab.local/
   address=/portal.lab.local/10.10.30.50
   address=/portal.lab.local/2001:db8:30::50
   EOF

   sudo ip netns exec l3-gw dnsmasq --conf-file=/tmp/dnsmasq_lab.conf
   ```

3. **Request Leases & Test Resolution from a Client Node:**
   ```bash
   sudo ip netns exec client-30 dhclient -v veth-c30
   sudo ip netns exec client-30 ip -brief addr show veth-c30
   sudo ip netns exec client-30 dig @10.10.30.1 portal.lab.local A +short
   sudo ip netns exec client-30 dig @2001:db8:30::1 portal.lab.local AAAA +short
   ```

### 4. Verification & Troubleshooting Checklist
* **Dual-Stack Address Check:** Verify the client holds an IPv4 lease (`10.10.30.x/24`), a link-local IPv6 address (`fe80::/64`), and a global IPv6 address (`2001:db8:30::/64`).
* **DNS & Default Gateway Check:** Confirm `/etc/resolv.conf` points to `10.10.30.1` / `2001:db8:30::1` and test connectivity with `ping -6 -c 3 2001:db8:30::1`.

---

## 🧭 Project 04: Multi-Site Static Routing & Path Diagnosis

### 1. Architectural Theory & Deep Dive
Routers forward IP packets hop-by-hop based on **Longest Prefix Match (LPM)** in their Routing Information Base (RIB). Every router makes an independent forwarding decision:
* **Symmetric Routing Requirement:** Having a route from Site A to Site C is useless unless every intermediate router along the path *also* has a valid return route back to Site A.
* **Blackholes & Routing Loops:** Missing return routes cause silent packet drops (blackholes), whereas mutually pointing static routes (`R1 -> R2` and `R2 -> R1` for the same destination) create a Layer 3 forwarding loop until the IP **TTL (Time-to-Live)** decrements to `0`, triggering an `ICMP Time Exceeded` message.
* **Path Diagnosis Tools:** `traceroute` and `mtr` intentionally transmit packets with incrementing TTLs (`TTL=1, 2, 3...`) to map every router hop and pinpoint exact latency spikes or packet drop boundaries.

### 2. Topology & Addressing
```text
[ LAN-A: 10.1.0.0/24 ] --- [ R1 ] <---10.0.12.0/30---> [ R2 ] <---10.0.23.0/30---> [ R3 ] --- [ LAN-C: 10.3.0.0/24 ]
```

### 3. Hands-On Execution Steps
1. **Configure Point-to-Point `/30` Transit Links & Static Routes:**
   ```bash
   # On Router R1 (needs route to transit 10.0.23.0/30 and remote LAN-C 10.3.0.0/24)
   sudo ip netns exec r1 ip route add 10.0.23.0/30 via 10.0.12.2
   sudo ip netns exec r1 ip route add 10.3.0.0/24 via 10.0.12.2

   # On Router R2 (transit router: needs routes to both LAN-A and LAN-C)
   sudo ip netns exec r2 ip route add 10.1.0.0/24 via 10.0.12.1
   sudo ip netns exec r2 ip route add 10.3.0.0/24 via 10.0.23.2

   # On Router R3 (needs route to transit 10.0.12.0/30 and remote LAN-A 10.1.0.0/24)
   sudo ip netns exec r3 ip route add 10.0.12.0/30 via 10.0.23.1
   sudo ip netns exec r3 ip route add 10.1.0.0/24 via 10.0.23.1
   ```

2. **Simulate a Fault & Diagnose with `traceroute` and `mtr`:**
   ```bash
   # Verify full path first
   sudo ip netns exec host-a traceroute -n 10.3.0.10

   # Simulate asymmetric routing fault by deleting R3's return route to LAN-A
   sudo ip netns exec r3 ip route del 10.1.0.0/24

   # Diagnose where packets disappear using tcpdump on R3's ingress and egress interfaces
   sudo ip netns exec r3 tcpdump -i any icmp -n
   ```

### 4. Verification & Troubleshooting Checklist
* **RIB Verification:** Inspect `ip route show` on `R1`, `R2`, and `R3` to confirm no default gateway loops exist and `/30` transit subnets are reachable.
* **Diagnostic Mastery:** Explain why `ping` from `host-a` fails when `R3` lacks a return route even though `tcpdump` on `host-c` proves the `ICMP Echo Request` actually arrived!

---

## 🔄 Project 05: OSPF Routing & Link Recovery

### 1. Architectural Theory & Deep Dive
Static routes do not automatically reroute around fiber cuts or router crashes. **OSPFv2 (Open Shortest Path First)** is a link-state Interior Gateway Protocol (IGP, IP Protocol `89`) that dynamically computes loop-free shortest paths using **Dijkstra's Shortest Path First (SPF)** algorithm:
* **Neighbor Adjacency State Machine:** Routers send Hello packets (`224.0.0.5`) and progress through `Down` $\rightarrow$ `Init` $\rightarrow$ `2-Way` $\rightarrow$ `ExStart` $\rightarrow$ `Exchange` $\rightarrow$ `Loading` $\rightarrow$ `Full`.
* **Adjacency Blockers:** Two routers will **never** reach `Full` adjacency if their Area ID, Subnet Mask, Hello/Dead Timers (`10s`/`40s`), MTU, or Authentication mismatch, or if their Router IDs (`RID`) collide.
* **Cost Metric:** Calculated as $\text{Cost} = \frac{\text{Reference Bandwidth}}{\text{Interface Bandwidth}}$ (default reference is $100\text{ Mbps}$, so tuning `auto-cost reference-bandwidth 10000` is critical for Gigabit/10G links).

### 2. Topology & Addressing (Redundant Triangle in `Area 0`)
```text
          [ R1 (RID 1.1.1.1) ]
           /                \
   (Primary: Cost 10)   (Backup: Cost 100)
         /                    \
[ R2 (RID 2.2.2.2) ] ---- [ R3 (RID 3.3.3.3) ]
```

### 3. Hands-On Execution Steps (FRRouting `vtysh`)
1. **Configure Single-Area OSPF (`Area 0`) with Deterministic Router IDs & Interface Costs:**
   ```bash
   # Example FRR configuration for R1
   vtysh -c "configure terminal" \
     -c "router ospf" \
     -c "ospf router-id 1.1.1.1" \
     -c "auto-cost reference-bandwidth 10000" \
     -c "network 10.1.0.0/24 area 0" \
     -c "network 10.0.12.0/30 area 0" \
     -c "network 10.0.13.0/30 area 0" \
     -c "interface eth1" \
     -c "ip ospf cost 10" \
     -c "ip ospf network point-to-point" \
     -c "interface eth2" \
     -c "ip ospf cost 100" \
     -c "ip ospf network point-to-point" \
     -c "end" -c "write memory"
   ```

2. **Verify OSPF Neighbor Adjacencies & Link-State Database (LSDB):**
   ```bash
   vtysh -c "show ip ospf neighbor"
   vtysh -c "show ip ospf database"
   vtysh -c "show ip route ospf"
   ```

3. **Execute Link Failover & Convergence Test:**
   ```bash
   # Start continuous ping (10 packets/sec) from LAN-A to LAN-C
   ping -i 0.1 10.3.0.10 > /tmp/ospf_failover.log &
   PING_PID=$!

   # Shut down the primary link (R1 <-> R2)
   ip link set eth1 down
   sleep 5

   # Verify traffic automatically shifted to the backup path (R1 -> R3 -> R2)
   vtysh -c "show ip route ospf"
   kill $PING_PID
   ```

### 4. Verification & Troubleshooting Checklist
* **Adjacency State:** Ensure `show ip ospf neighbor` lists `Full/-` (on point-to-point links, no DR/BDR election occurs, speeding up convergence).
* **Convergence Analysis:** Check `/tmp/ospf_failover.log` to measure exact packet loss during link-down detection and SPF recalculation.

---

## 🌐 Project 06: BGP Multi-Provider Routing & Prefix Policy

### 1. Architectural Theory & Deep Dive
**BGP-4 (Border Gateway Protocol)** is the path-vector Exterior Gateway Protocol (TCP Port `179`) that glues autonomous systems together across the internet. Unlike OSPF, BGP optimizes for **administrative policy** rather than raw link speed:
* **BGP Best-Path Selection Algorithm (Top Attributes):**
  1. Highest **Weight** (Cisco/FRR local to router)
  2. Highest **Local Preference (`LOCAL_PREF`)** (controls *outbound* traffic across your AS; default `100`)
  3. Locally originated routes (`network` / `aggregate`)
  4. Shortest **`AS_PATH`** length
  5. Lowest Origin Type (`IGP` < `EGP` < `Incomplete`)
  6. Lowest **MED** (Multi-Exit Discriminator; influences *inbound* traffic from a neighboring AS)
  7. eBGP paths preferred over iBGP paths
* **Transit Prevention (Route Filtering):** When multihomed to two ISPs (`ISP-A` and `ISP-B`), you must **strictly filter** inbound and outbound advertisements using `ip prefix-list` and `route-map` so your enterprise network (`AS65000`) never accidentally becomes a free transit bridge between ISP-A and ISP-B!

### 2. Topology & Addressing
```text
[ ISP-A (AS65001) ] <---198.51.100.0/30---> [ Edge-RTR (AS65000) ] <---203.0.113.0/30---> [ ISP-B (AS65002) ]
  (Primary ISP)                               Own Prefix: 192.0.2.0/24                      (Backup ISP)
```

### 3. Hands-On Execution Steps (FRRouting `vtysh`)
1. **Configure Strict Prefix-Lists & Route-Maps to Prevent Transit & Engineer Traffic:**
   ```bash
   vtysh -c "configure terminal" \
     -c "ip prefix-list OWN-PREFIX seq 10 permit 192.0.2.0/24" \
     -c "ip prefix-list DEFAULT-ONLY seq 10 permit 0.0.0.0/0" \
     \
     -c "route-map RM-ISP-A-IN permit 10" \
     -c "match ip address prefix-list DEFAULT-ONLY" \
     -c "set local-preference 200" \
     \
     -c "route-map RM-ISP-B-IN permit 10" \
     -c "match ip address prefix-list DEFAULT-ONLY" \
     -c "set local-preference 100" \
     \
     -c "route-map RM-ISP-A-OUT permit 10" \
     -c "match ip address prefix-list OWN-PREFIX" \
     \
     -c "route-map RM-ISP-B-OUT permit 10" \
     -c "match ip address prefix-list OWN-PREFIX" \
     -c "set as-path prepend 65000 65000" \
     \
     -c "router bgp 65000" \
     -c "bgp router-id 192.0.2.1" \
     -c "no bgp ebgp-requires-policy" \
     -c "network 192.0.2.0/24" \
     -c "neighbor 198.51.100.1 remote-as 65001" \
     -c "neighbor 198.51.100.1 route-map RM-ISP-A-IN in" \
     -c "neighbor 198.51.100.1 route-map RM-ISP-A-OUT out" \
     -c "neighbor 203.0.113.1 remote-as 65002" \
     -c "neighbor 203.0.113.1 route-map RM-ISP-B-IN in" \
     -c "neighbor 203.0.113.1 route-map RM-ISP-B-OUT out" \
     -c "end" -c "write memory"
   ```

2. **Inspect BGP Session State & Advertised Routes:**
   ```bash
   vtysh -c "show ip bgp summary"
   vtysh -c "show ip bgp"
   vtysh -c "show ip bgp neighbors 198.51.100.1 advertised-routes"
   vtysh -c "show ip bgp neighbors 203.0.113.1 advertised-routes"
   ```

### 4. Verification & Troubleshooting Checklist
* **Session Establishment:** Confirm `show ip bgp summary` shows an integer under `State/PfxRcd` (not `Idle`, `Connect`, or `Active`).
* **Anti-Transit Audit:** Verify `advertised-routes` to both ISP-A and ISP-B contains **only** `192.0.2.0/24` and never prefixes learned from the opposite provider.
* **Traffic Engineering Verification:** Verify outbound traffic selects `ISP-A` (`LOCAL_PREF 200`), while `ISP-B` sees `AS_PATH: 65000 65000 65000` (making `ISP-B` less preferred for inbound return traffic).

---

## 🛡️ Project 07: Stateful Firewall & NAT Gateway

### 1. Architectural Theory & Deep Dive
Border gateways protect private RFC 1918 networks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) while translating private addresses into routable public IPs:
* **Stateful Inspection (`conntrack`):** Unlike stateless ACLs that inspect every packet in isolation, a stateful firewall tracks connection states (`NEW`, `ESTABLISHED`, `RELATED`, `INVALID`) in a kernel state table. Allowing `ct state established,related accept` automatically permits return traffic for outbound requests without opening static inbound ports.
* **SNAT / Masquerade (Source NAT):** Rewrites the *Source IP* (and source port via PAT/NAPT) of outbound LAN packets to the WAN interface's public IP before egress (`postrouting` hook).
* **DNAT / Port Forwarding (Destination NAT):** Rewrites the *Destination IP/Port* of unsolicited inbound WAN packets (`prerouting` hook) to forward external client requests to an internal DMZ server.

### 2. Hands-On Execution Steps (`nftables`)
1. **Apply a Production-Grade Stateful Firewall & NAT Ruleset:**
   ```bash
   cat << 'EOF' > /tmp/gateway.nft
   flush ruleset

   table inet filter {
     chain input {
       type filter hook input priority 0; policy drop;
       iif "lo" accept
       ct state established,related accept
       ct state invalid drop
       # Allow SSH & ICMP management from trusted LAN only
       iifname "eth-lan" tcp dport 22 accept
       iifname "eth-lan" ip protocol icmp accept
     }

     chain forward {
       type filter hook forward priority 0; policy drop;
       ct state established,related accept
       ct state invalid drop
       # Allow LAN clients outbound to WAN (HTTP, HTTPS, DNS)
       iifname "eth-lan" oifname "eth-wan" tcp dport { 80, 443 } accept
       iifname "eth-lan" oifname "eth-wan" udp dport 53 accept
       iifname "eth-lan" oifname "eth-wan" tcp dport 53 accept
       # Allow inbound WAN traffic ONLY to DNAT-forwarded web server in DMZ
       iifname "eth-wan" oifname "eth-dmz" ip daddr 172.16.10.10 tcp dport 8080 accept
     }
   }

   table ip nat {
     chain prerouting {
       type nat hook prerouting priority -100;
       # Port-forward WAN TCP/80 to internal DMZ web server 172.16.10.10:8080
       iifname "eth-wan" tcp dport 80 dnat to 172.16.10.10:8080
     }

     chain postrouting {
       type nat hook postrouting priority 100;
       # Masquerade outbound LAN traffic behind WAN IP
       oifname "eth-wan" ip saddr 192.168.10.0/24 masquerade
     }
   }
   EOF

   sudo nft -f /tmp/gateway.nft
   ```

2. **Inspect Live Connection Tracking & Packet Counters:**
   ```bash
   sudo nft list ruleset
   sudo conntrack -L
   ```

### 4. Verification & Troubleshooting Checklist
* **Default-Deny Verification:** Confirm unpermitted inbound WAN scans (`nmap -Pn <WAN_IP>`) receive zero response (`filtered`) and increment the `forward`/`input` policy drop counters.
* **NAT Translation Proof:** Run `tcpdump -i eth-wan -n` while curling an external endpoint from a LAN client to verify the source IP is translated to the WAN interface IP.

---

## 🔐 Project 08: WireGuard Branch VPN & Route Troubleshooting

### 1. Architectural Theory & Deep Dive
**WireGuard** is a modern, kernel-space Layer 3 VPN operating over UDP that replaces complex IPsec/IKEv2 negotiation with **Cryptokey Routing**:
* **Cryptokey Routing (`AllowedIPs`):** Every peer is identified by a Curve25519 public key. The `AllowedIPs` list performs two simultaneous functions:
  1. **Outbound (Routing):** Acts as an ACL/route selector determining which destination subnets are permitted to enter the tunnel toward that peer.
  2. **Inbound (Source Verification):** Acts as a reverse-path filter—if a decrypted packet arrives from a peer whose inner source IP is *not* listed in that peer's `AllowedIPs`, WireGuard silently drops it.
* **MTU & MSS Clamping:** Because WireGuard adds a ~60-byte overhead (IPv4 + UDP + WireGuard header) to every packet, an inner `1500-byte` TCP packet becomes `1560 bytes` and gets dropped if the Path MTU is `1500` with the `DF` (Don't Fragment) bit set. Setting tunnel `MTU = 1420` (and clamping TCP MSS) prevents silent HTTPS stalls!

### 2. Topology & Addressing
```text
[ HQ LAN: 10.10.0.0/24 ] --- [ HQ-GW (wg0: 10.255.0.1/24) ] ===(UDP/51820)===> [ Branch-GW (wg0: 10.255.0.2/24) ] --- [ Branch LAN: 10.20.0.0/24 ]
```

### 3. Hands-On Execution Steps
1. **Generate Cryptographic Keypairs for HQ and Branch Gateways:**
   ```bash
   umask 077
   wg genkey | tee /tmp/hq_private.key | wg pubkey > /tmp/hq_public.key
   wg genkey | tee /tmp/branch_private.key | wg pubkey > /tmp/branch_public.key
   ```

2. **Configure `wg0` Tunnel Interfaces & Site-to-Site Routes:**
   ```bash
   # On HQ Gateway
   sudo ip link add dev wg0 type wireguard
   sudo ip addr add 10.255.0.1/24 dev wg0
   sudo ip link set mtu 1420 dev wg0
   sudo wg set wg0 listen-port 51820 private-key /tmp/hq_private.key \
     peer $(cat /tmp/branch_public.key) allowed-ips 10.255.0.2/32,10.20.0.0/24
   sudo ip link set up dev wg0
   sudo ip route add 10.20.0.0/24 dev wg0

   # On Branch Gateway
   sudo ip link add dev wg0 type wireguard
   sudo ip addr add 10.255.0.2/24 dev wg0
   sudo ip link set mtu 1420 dev wg0
   sudo wg set wg0 private-key /tmp/branch_private.key \
     peer $(cat /tmp/hq_public.key) endpoint 198.51.100.1:51820 \
     allowed-ips 10.255.0.1/32,10.10.0.0/24 persistent-keepalive 25
   sudo ip link set up dev wg0
   sudo ip route add 10.10.0.0/24 dev wg0
   ```

3. **Verify Handshake & Path MTU Discovery:**
   ```bash
   sudo wg show
   # Test with Don't Fragment (DF) bit set at tunnel MTU payload limit (1420 - 28 = 1392)
   ping -M do -s 1392 -c 3 10.10.0.10
   ```

### 4. Verification & Troubleshooting Checklist
* **Handshake Verification:** `sudo wg show` must display `latest handshake: X seconds ago` and non-zero `transfer: X received, Y sent`.
* **Cryptokey Routing Trap:** Demonstrate what happens if `10.20.0.0/24` is added to the Linux routing table (`ip route`) but omitted from `allowed-ips` on HQ (`Required key not available` / silent drop).

---

## 🔒 Project 09: HTTPS Reverse Proxy & Service Isolation

### 1. Architectural Theory & Deep Dive
Exposing raw application servers directly to the internet leaks internal ports, lacks centralized TLS termination, and increases attack surface. A **Reverse Proxy** (`Nginx` / `Caddy`) sits at the edge of an isolated DMZ network:
* **TLS Termination & X.509 Validation:** The reverse proxy negotiates TLS 1.3 with external clients using an X.509 certificate and private key, decrypts incoming HTTPS requests, and forwards clean HTTP traffic over an internal, non-routable backend network.
* **Service Isolation:** The backend application listens **only** on the internal private bridge (or `127.0.0.1`), making it completely unreachable from external networks except via the reverse proxy's inspected HTTP routing rules.
* **Security Headers & Forwarding Metadata:** Proxies inject `X-Forwarded-For`, `X-Forwarded-Proto`, and `Strict-Transport-Security` (HSTS) headers so backend apps know the true client IP and enforce HTTPS.

### 2. Hands-On Execution Steps
1. **Generate a Local CA & TLS Certificate for `app.lab.internal`:**
   ```bash
   openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
     -keyout /tmp/app.key -out /tmp/app.crt \
     -subj "/CN=app.lab.internal" \
     -addext "subjectAltName=DNS:app.lab.internal"
   ```

2. **Configure Nginx Reverse Proxy with Backend Isolation & Access Control:**
   ```nginx
   # /etc/nginx/conf.d/secure_proxy.conf
   upstream isolated_backend {
       server 172.20.0.10:8000;
   }

   server {
       listen 80;
       server_name app.lab.internal;
       return 301 https://$host$request_uri;
   }

   server {
       listen 443 ssl http2;
       server_name app.lab.internal;

       ssl_certificate     /tmp/app.crt;
       ssl_certificate_key /tmp/app.key;
       ssl_protocols       TLSv1.2 TLSv1.3;

       add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
       add_header X-Content-Type-Options "nosniff" always;

       location / {
           proxy_pass http://isolated_backend;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
       }

       # Restrict administrative endpoints to management subnet only
       location /admin {
           allow 10.10.10.0/24;
           deny all;
           proxy_pass http://isolated_backend;
       }
   }
   ```

3. **Validate TLS Handshake, Certificate SANs & Isolation:**
   ```bash
   # Verify TLS 1.3 handshake and certificate details
   openssl s_client -connect 127.0.0.1:443 -servername app.lab.internal < /dev/null | openssl x509 -noout -subject -dates -ext subjectAltName

   # Verify HTTP -> HTTPS redirect and /admin access control
   curl -I -k --resolve app.lab.internal:80:127.0.0.1 http://app.lab.internal
   curl -I -k --resolve app.lab.internal:443:127.0.0.1 https://app.lab.internal/admin
   ```

### 4. Verification & Troubleshooting Checklist
* **Direct Bypass Check:** Attempt to reach `172.20.0.10:8000` directly from an external client namespace—connection must be dropped/refused, proving full backend isolation.
* **Certificate SAN Check:** Confirm `curl` connects without `--insecure` (`-k`) when trusting `/tmp/app.crt` (`--cacert /tmp/app.crt`), proving Subject Alternative Name (`SAN`) matching works properly.

---

## 📈 Project 10: Network Monitoring & Performance Investigation

### 1. Architectural Theory & Deep Dive
You cannot prove a network is degraded unless you first measure what **"healthy" looks like (a Baseline)**. Effective network observability relies on three pillars:
* **Metrics (Time-Series):** Interface throughput (`bps`), packet rate (`pps`), interface drops/errors (`ifInDiscards`, `ifOutErrors`), RTT latency, and jitter collected via SNMP / Prometheus `node_exporter`.
* **Logs & Flow Records:** Syslog events (BGP state transitions, link up/down) and NetFlow/IPFIX top-talkers.
* **Active Synthetic Probing:** Using `iperf3` (throughput & TCP retransmissions) and `mtr` (continuous hop-by-hop latency/loss) to isolate bottlenecks.

### 2. Hands-On Execution Steps
1. **Establish a Healthy Network Baseline (`iperf3` + `ss`):**
   ```bash
   # Start iperf3 server on target node
   iperf3 -s -D

   # Run 10-second TCP throughput & retransmission baseline
   iperf3 -c 10.3.0.10 -t 10 -J > /tmp/baseline_tcp.json

   # Run UDP jitter & packet loss baseline at 50 Mbps
   iperf3 -c 10.3.0.10 -u -b 50M -t 10 -J > /tmp/baseline_udp.json
   ```

2. **Inject a Controlled Network Impairment (`tc netem`):**
   Simulate a degraded WAN link experiencing `80ms ± 20ms` jitter and `3%` packet loss:
   ```bash
   sudo tc qdisc add dev eth-wan root netem delay 80ms 20ms distribution normal loss 3%
   ```

3. **Investigate the Incident & Build an Incident Timeline:**
   ```bash
   # Re-run performance probes during incident
   iperf3 -c 10.3.0.10 -t 10
   ss -ti dst 10.3.0.10

   # Clear impairment once root cause is documented
   sudo tc qdisc del dev eth-wan root
   ```

### 4. Incident Post-Mortem Template (Deliverable)
When documenting your investigation in this project, structure your findings into a clear engineering timeline:
* **T+00:00 (Detection):** Alert triggered on RTT latency exceeding $50\text{ ms}$ threshold (jumped from $2.1\text{ ms}$ baseline to $84.6\text{ ms}$).
* **T+03:00 (Isolation):** `mtr` pinpointed latency/loss starting specifically at egress interface `eth-wan` (local LAN hops remained $<1\text{ ms}$ with $0\%$ loss).
* **T+06:00 (Impact Quantification):** TCP throughput dropped by $>75\%$ due to TCP congestion window collapse triggered by $3\%$ packet loss and elevated retransmissions (`retrans` counter spike in `iperf3` / `ss -ti`).
* **T+10:00 (Remediation & Verification):** Cleared queueing discipline fault on `eth-wan`; verified RTT returned to $2.1\text{ ms}$ and throughput matched `/tmp/baseline_tcp.json`.

---

## ✅ Master Verification & Architectural Defense Checklist

Before marking any project complete in your vault, ensure you can answer these three senior-level engineering questions out loud:

1. **Build:** *Can I provision this topology cleanly from scratch using declarative CLI commands without manual guesswork?*
2. **Diagnose:** *If a single link, firewall rule, DNS record, or route fails, what exact sequence of packet captures (`tcpdump`), state tables (`conntrack`, `ip route`, `wg show`), and probes (`dig`, `mtr`, `curl`) isolates the fault in under 3 minutes?*
3. **Explain Decisions:** *Why did I choose this specific subnet mask, routing protocol metric, `AllowedIPs` prefix, or firewall default policy—and what trade-offs does it introduce?*