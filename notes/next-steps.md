# What to tighten next

- [ ] **Prove failover.** Finish the FortiGate active-passive cluster, then shut down FW1, DSW1 and one uplink at a time while a PC runs a continuous ping.
- [ ] **Close insecure management access.** Plain HTTP is still allowed on port1, port2 and port3. Use HTTPS and SSH on the management port only.
- [ ] **Add passwords everywhere.** No enable secrets; switch VTY lines have no login. Use SSH with local users.
- [ ] **Fix duplicate DHCP ranges.** Both core switches serve identical pools, which can hand out duplicate addresses. Split ranges or use DHCP failover.
- [ ] **Harden the firewall policy.** `LAN_to_WAN` allows all services from all sources with no security profiles. Add per-VLAN rules plus web filtering or IPS.
- [ ] **Authenticate OSPF** on all links.
