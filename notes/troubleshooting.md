# Troubleshooting log

## 1. VMware dropped the firewall's traffic
**Symptom:** After enabling HA settings, the FortiGate stopped passing traffic.
**Cause:** HA made the FortiGate use a virtual MAC address. VMware's NAT network (VMnet8) treats an unfamiliar MAC like spoofing and silently drops the traffic.
**Fix:** Connected the firewall through an EVE-NG Cloud0 bridge, which does not filter MAC addresses as strictly.

## 2. Cisco and FortiGate nodes would not talk directly
**Symptom:** Links between Cisco nodes and FortiGate (QEMU) nodes sometimes failed to pass Layer 2 frames, so core and firewall could not see each other.
**Fix:** Inserted a small switch in each link (LINK-SW1, LINK-SW2) to force proper MAC learning.

## 3. The core had no way out
**Symptom:** R1 and the firewall had a route out, but the core switches never learned a default route.
**Cause:** FortiGate does not advertise static routes into OSPF by default.
**Fix:** Enabled `redistribute static` under the firewall's OSPF. DSW1 then showed the `O*E2` default route and PCs reached the internet.
