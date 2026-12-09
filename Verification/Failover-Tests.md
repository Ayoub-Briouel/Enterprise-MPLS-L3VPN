# Redundancy and Failover Testing

## 1. Objective

Validate the resilience of the MPLS L3VPN backbone under link and core router failures, using OSPF, LDP, ECMP and MP-BGP.

## 2. Test Environment

- Four Provider Edge routers (PE1–PE4)
- Two Provider Core routers (P1 and P2)
- Redundant backbone links
- OSPF Area 0
- MPLS with LDP
- MP-BGP VPNv4 full mesh
- GNS3 hosted remotely on AWS EC2

## 3. Test Results

| Test scenario | Packets sent | Packets lost | Packet loss | Result |
|---|---:|---:|---:|---|
| PE1–P1 link failure: PC1–PC2 | 67 | 3 | 4.48% | PASS |
| Complete P1 failure: PC1–PC2 | 72 | 9 | 12.50% | PASS |
| Complete P1 failure: PC2–PC3 | 73 | 0 | 0% | PASS |
| Post-recovery connectivity: HQ to all branches | 15 | 0 | 0% | PASS |

PASS indicates successful connectivity after convergence, not uninterrupted service. Packet-loss percentages refer to the entire recorded test sequence.

## 4. Protocol Behavior

| Protocol | Observed behavior |
|---|---|
| OSPF | Recalculated routes through the surviving backbone path |
| LDP | Removed the failed adjacency; label forwarding was updated |
| MPLS | Automatically rerouted traffic through P2 |
| MP-BGP | All three PE1 sessions remained established |
| ECMP | Both equal-cost paths were restored after recovery |

### Failure detection

The single-link failure was induced by shutting down PE1 FastEthernet0/0. The complete core-router failure was induced by stopping P1 in GNS3. In the latter test, LDP discovery hold timer and OSPF dead timer expiration were observed. P1 was subsequently restarted, and PE1 recovered both OSPF adjacencies, both LDP sessions and both equal-cost forwarding paths.

## 5. Verification Commands

```text
show ip ospf neighbor
show ip route 10.255.0.2
show mpls ldp neighbor
show mpls forwarding-table
show ip bgp vpnv4 all summary
show ip route vrf ENTERPRISE
```

## 6. Limitations

- Exact convergence duration was not measured.
- Packet loss occurred during network convergence.
- The 15 post-recovery probes were sent after restoration, not during it.
- Each customer site has a single PE–CE connection.
- Complete PE router failure is not protected by the current architecture.
- Measurements were obtained in a virtualized laboratory environment and are not production performance benchmarks.

## 7. Conclusion

Both backbone failure scenarios demonstrated successful automatic traffic recovery. Customer connectivity was restored without manual routing intervention, while PE1's MP-BGP sessions remained established.

The results validate the redundancy of the implemented MPLS backbone under the tested failure scenarios.
