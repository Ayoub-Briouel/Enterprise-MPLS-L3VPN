# Multi-Site Enterprise WAN over MPLS L3VPN

A redundant four-site enterprise Wide Area Network (WAN), implemented in GNS3 on a remote AWS EC2 server using Multiprotocol Label Switching (MPLS) Layer 3 VPNs.

**Project status:** Implemented and tested | **Provider AS:** 65000 | **Platform:** Cisco IOS 15.2 / GNS3

## 1. Project overview

The objective is to interconnect a headquarters and three geographically distributed branch offices through a simulated service-provider backbone. The implementation separates customer routing from provider routing, distributes VPN routes using MP-BGP, and provides redundant transport paths through two core routers.

The project covers network design, IP addressing, routing, MPLS forwarding, troubleshooting, failure simulation and packet-level verification.

## 2. Network topology

![Enterprise MPLS L3VPN topology](Topology/network-topology.png)

| Component | Quantity | Role |
|---|---:|---|
| Provider Edge (PE) routers | 4 | Customer VRFs, VPN route exchange and MPLS encapsulation |
| Provider (P) routers | 2 | Label-switched backbone transport |
| Customer Edge (CE) routers | 4 | Customer LAN routing and access to the provider |
| Ethernet switches | 4 | Local access connectivity |
| Virtual PCs (VPCS) | 4 | End-to-end connectivity tests |

Each PE connects to both P routers. The P routers also have a direct interconnection. Each customer site connects to one PE through its CE router.

## 3. Technologies and implementation

| Technology | Implementation |
|---|---|
| OSPF (Open Shortest Path First) | Single area 0, point-to-point backbone links, passive loopbacks |
| MPLS (Multiprotocol Label Switching) | Label switching on provider-facing interfaces |
| LDP (Label Distribution Protocol) | Transport label distribution using loopback router IDs |
| MP-BGP (Multiprotocol Border Gateway Protocol) | VPNv4 full mesh between four PEs, six unique iBGP sessions in AS 65000 |
| VRF (Virtual Routing and Forwarding) | `ENTERPRISE` routing instance on each PE |
| RD (Route Distinguisher) | Unique per PE: `65000:101` through `65000:104` |
| RT (Route Target) | Common import/export extended community `65000:100` |
| ECMP (Equal-Cost Multipath) | Two equal-cost backbone paths between PEs in normal operation |
| PE–CE routing | VRF static routes on PEs, redistributed into MP-BGP; default routes on CEs |

## 4. IP addressing plan

### Customer sites

| Site | LAN | Default gateway | Test host | PE–CE network |
|---|---|---|---|---|
| Headquarters | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.10 | 172.16.1.0/30 |
| Branch A | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.10 | 172.16.2.0/30 |
| Branch B | 192.168.30.0/24 | 192.168.30.1 | 192.168.30.10 | 172.16.3.0/30 |
| Branch C | 192.168.40.0/24 | 192.168.40.1 | 192.168.40.10 | 172.16.4.0/30 |

On each PE–CE subnet, the PE uses `.1` and the CE uses `.2`.

### Provider backbone

| Link | First endpoint | Second endpoint |
|---|---|---|
| PE1–P1 | PE1 Fa0/0: 10.0.0.1/30 | P1 Fa1/0: 10.0.0.2/30 |
| PE1–P2 | PE1 Fa1/0: 10.0.0.5/30 | P2 Fa1/0: 10.0.0.6/30 |
| PE2–P1 | PE2 Fa0/0: 10.0.0.9/30 | P1 Fa1/1: 10.0.0.10/30 |
| PE2–P2 | PE2 Fa1/0: 10.0.0.13/30 | P2 Fa1/1: 10.0.0.14/30 |
| PE3–P1 | PE3 Fa0/0: 10.0.0.17/30 | P1 Fa2/0: 10.0.0.18/30 |
| PE3–P2 | PE3 Fa1/0: 10.0.0.21/30 | P2 Fa2/0: 10.0.0.22/30 |
| PE4–P1 | PE4 Fa0/0: 10.0.0.25/30 | P1 Fa2/1: 10.0.0.26/30 |
| PE4–P2 | PE4 Fa1/0: 10.0.0.29/30 | P2 Fa2/1: 10.0.0.30/30 |
| P1–P2 | P1 Fa0/0: 10.0.0.33/30 | P2 Fa0/0: 10.0.0.34/30 |

Loopback0 addresses: PE1–PE4 use `10.255.0.1/32` through `10.255.0.4/32`; P1 and P2 use `10.255.0.5/32` and `10.255.0.6/32` respectively.

## 5. Remote lab infrastructure

The GNS3 server runs on an AWS EC2 `m7i-flex.large` instance with Ubuntu Server. The Windows GNS3 client connects remotely through Tailscale; SSH is used for server administration.

[Remote GNS3 deployment evidence](Topology/remote-gns3-deployment.png) · [AWS EC2 instance evidence](Topology/aws-ec2-instance.png)

## 6. Protocol and connectivity verification

| Verification | Observed result | Evidence |
|---|---|---|
| OSPF | Two FULL neighbors on PE1; equal-cost routes | [Screenshot](Verification/01-PE1-OSPF-Verification.png) |
| LDP | Two operational sessions on PE1 | [Screenshot](Verification/02-PE1-LDP-Sessions.png) |
| MPLS | Label forwarding entries through both core routers | [Screenshot](Verification/03-PE1-MPLS-Forwarding-Table.png) |
| MP-BGP | Three established VPNv4 neighbors on PE1; one remote prefix per peer | [Screenshot](Verification/04-PE1-MP-BGP-Verification.png) |
| VRF | One local static LAN route and three remote BGP LAN routes on PE1 | [Screenshot](Verification/05-PE1-VRF-Verification.png) |
| Headquarters to branches | 15/15 ICMP replies | [Screenshot](Verification/06-HQ-to-All-Branches.png) |
| Branch A to other branches | 10/10 ICMP replies | [Screenshot](Verification/07-Branch-to-Branch.png) |
| Branch B to Branch C | 5/5 ICMP replies | [Screenshot](Verification/08-Branch-B-to-Branch-C.png) |

**Result:** All six unique site-to-site pairs passed the final connectivity tests, with 30/30 ICMP replies and zero observed packet loss in those tests.

## 7. Redundancy and failure testing

| Scenario | ICMP loss | Result |
|---|---:|---|
| PE1–P1 link shutdown (PC1 → PC2) | 3/67 (4.48%) | Automatic recovery through P2 |
| P1 router stopped (PC1 → PC2) | 9/72 (12.50%) | Automatic recovery through P2 |
| P1 router stopped (PC2 → PC3) | 0/73 (0%) | Connectivity maintained in the observed flow |
| After P1 restoration (PC1 → all branches) | 0/15 (0%) | Both backbone paths restored |

OSPF and MPLS forwarding converged to the surviving path, while PE1's three MP-BGP sessions remained established. The complete router failure was detected through protocol timer expiration rather than immediate interface-down notification.

These are lab measurements over the recorded test windows, not production availability figures. Exact convergence duration was not measured. The final restoration test was performed after recovery, not during it.

## 8. Wireshark packet analysis

Packet captures were collected on customer-facing and provider-facing links to observe the difference between ordinary IP forwarding and MPLS forwarding.

```text
CE1 ---- PE1 -------- P1 -------- PE2 ---- CE2
     IP       MPLS x2     MPLS x1     IP
              transport   VPN label
              + VPN
```

The PE1–P1 capture showed a two-label ICMP Echo Request with outer transport label **19** and inner VPN label **28**. The reverse-direction reply carried a single VPN label after Penultimate Hop Popping (PHP). Label values are local allocations from this lab run, not fixed MPLS identifiers.

| Capture | Purpose |
|---|---|
| [Customer IP](wireshark/01_CE1_PE1_IP.pcapng) | Ordinary customer-facing IP traffic |
| [MPLS label stack](wireshark/02_PE1_P1_MPLS.pcapng) | MPLS encapsulation and PHP |
| [Control plane](wireshark/03_PE1_P2_Control_Plane.pcapng) | OSPF, LDP and BGP traffic |

Suggested Wireshark display filters: `mpls`, `mpls && icmp`, `ospf`, `ldp`, `bgp`.

## 9. Troubleshooting case study

During final integration, PE4 generated its local VPNv4 route but did not receive remote customer routes. OSPF, LDP and loopback reachability were operational. Inspection of the running configuration identified missing MP-BGP neighbors and VPNv4 activation. Restoring the full-mesh configuration resolved the issue; PE4 subsequently received three remote prefixes and all site connectivity tests passed. The corrected configuration was confirmed in the exported startup configuration.

## 10. Repository and reproduction

- [Router startup configurations](configurations/) — all ten Cisco IOS routers.
- [Topology and infrastructure](Topology/) — architecture and remote deployment evidence.
- [Verification](Verification/) — protocol and connectivity screenshots.
- [Wireshark captures](wireshark/) — packet-level evidence.

To reproduce the lab, build the topology using compatible, legitimately obtained Cisco IOS images in GNS3, apply the supplied router configurations with the matching interface layout, and configure the four VPCS hosts using the customer addressing table. Verify OSPF and LDP before testing MP-BGP, VRF routing and end-to-end connectivity. The original portable project, emulator disks and proprietary images are not distributed.

Useful verification commands:

```text
show ip ospf neighbor
show ip route ospf
show mpls ldp neighbor
show mpls forwarding-table
show ip bgp vpnv4 all summary
show ip bgp vpnv4 all
show ip vrf detail ENTERPRISE
show ip route vrf ENTERPRISE
```

## 11. Scope and limitations

- Backbone redundancy was tested for one PE–P link failure and one core-router failure. Customer sites are single-homed; PE or PE–CE failure can disconnect the attached site.
- One customer VRF was implemented; isolation between multiple customer VRFs was not tested.
- PE–CE routing uses static routes, not eBGP. Dynamic PE–CE routing is a possible extension.
- MPLS L3VPN provides logical routing separation, not encryption. The supplied configurations are educational lab configurations, not production security baselines.
- Latency and convergence performance are influenced by the virtualized lab environment.

## Author

**Ayoub Briouel** — Master's student in Microelectronics and Radio Frequency, with a focus on networking and telecommunications.
