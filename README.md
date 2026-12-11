<div align="center">
  <img src="./assets/banner.svg" width="100%" alt="Redundant Network Lab banner"/>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Stack-EVE--NG_·_Cisco_IOS_·_FortiGate-0F172A?style=for-the-badge&labelColor=0F172A&logo=cisco&logoColor=22D3EE" alt="Tech stack"/>
  <img src="https://img.shields.io/badge/Protocols-HSRP_·_OSPF_·_LACP-0F172A?style=for-the-badge&labelColor=0F172A" alt="Protocols"/>
  <img src="https://img.shields.io/badge/License-MIT-0F172A?style=for-the-badge&labelColor=0F172A" alt="License"/>
</div>

<img align="right" src="./assets/readme-hero.svg" width="300" alt="Minimal line drawing of a dual ISP network with paired firewalls, twin core switches and three VLANs"/>

A two-path company network built in EVE-NG with paired edge routers, FortiGate firewalls and multilayer core switches, plus the evidence that each layer works.

<br clear="all"/>

![Topology](docs/images/01-topology.png)

---

<h2 align="center">Features</h2>

- **Layered twins:** paired edge routers, FortiGate firewalls and multilayer core switches
- **First-hop redundancy:** HSRP gateway, OSPF routing, LACP between the cores, centralised DHCP
- **Three VLANs:** Sales (10), IT (20) and HR (30), plus an out-of-band management network
- **Honest status:** what works, what broke, and what is still unproven are all written down

<h2 align="center">Architecture</h2>

Two paths to the internet, one firewall behind each router, twin core switches running HSRP, and one access switch per department.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0f172a','primaryTextColor':'#e5e7eb','primaryBorderColor':'#22d3ee','secondaryColor':'#0f172a','tertiaryColor':'#0b1220','lineColor':'#64748b','edgeLabelBackground':'#0b1220','clusterBkg':'#0b1220','clusterBorder':'#1f2937','fontFamily':'monospace'}}}%%
flowchart TB
    I1["ISP-1<br/>via R1"] --> FW
    I2["ISP-2<br/>via R2"] --> FW
    FW["FortiGate FW1 / FW2<br/>HA configured, not yet proven"] --> CORE["Redundant core switches<br/>DSW1 / DSW2 · HSRP · LACP"]
    CORE --> V["VLAN 10 Sales · VLAN 20 IT · VLAN 30 HR"]
    classDef core fill:#0f172a,stroke:#22d3ee,stroke-width:2px,color:#e5e7eb;
    classDef edge fill:#0b1220,stroke:#334155,stroke-width:1.5px,color:#cbd5e1;
    class FW,CORE core;
    class I1,I2,V edge;
```

The documented packet path is VLAN → access switch → DSW1 (HSRP active) → FW1 (NAT) → R1 → ISP-1. The R2/FW2 path and a failover test are still on the to-do list (see **Status and honest limitations** below).

---

<br/>

## Objectives

- Design a layered enterprise network where almost every layer has a twin, so one device can fail without taking the layer down.
- Provide first-hop redundancy (HSRP), dynamic routing (OSPF), centralised DHCP and VLAN segmentation.
- Place a firewall with NAT between the core and the internet, and manage it over a separate management network.
- Document what works, what broke, and what is still unproven.

## Design at a glance

| Layer | Devices | Role |
|---|---|---|
| Edge | R1, R2 | Two doors to the internet. R1 gets a DHCP address from the VMware NAT network (ISP-1 stand-in); R2 uses a /30 towards a second simulated ISP. |
| Security | FW1, FW2 (FortiGate) | One firewall behind each router. port4 on each is cabled as an HA heartbeat. |
| Core | DSW1, DSW2 | Multilayer switches: inter-VLAN routing, DHCP, HSRP virtual gateway, LACP port-channel between them. |
| Access | SW1, SW2, SW3 | One switch per department: Sales (VLAN 10), IT (VLAN 20), HR (VLAN 30), two PCs each. |
| Management | MGMT switch, IT-Admin PC | Out-of-band 192.168.200.0/24 network for firewall administration. |

## Addressing plan

| Segment | Network | Notes |
|---|---|---|
| Router to firewall (main path) | 192.168.10.0/24 | R1 Gi0/0 = .1, FW1 port1 = .2 |
| Router to firewall (second path) | 192.168.20.0/24 | R2 Gi0/0 = .1 |
| R1 WAN (ISP-1) | DHCP from VMware NAT | R1 Gi0/1 |
| R2 WAN (ISP-2) | 192.168.2.0/30 | R2 Gi0/1 = .2 |
| Firewall to core | 192.168.100.0/24 | FW1 port3 = .1, DSW1 = .2, DSW2 = .3 |
| VLAN 10 Sales | 192.168.110.0/24 | DSW1 .252, DSW2 .253, HSRP gateway .254 |
| VLAN 20 IT | 192.168.120.0/24 | DSW1 .252, DSW2 .253, HSRP gateway .254 |
| VLAN 30 HR | 192.168.130.0/24 | DSW1 .252, DSW2 .253, HSRP gateway .254 |
| Management | 192.168.200.0/24 | FW1 port2 = .1, IT-Admin PC = .10 |
| Firewall heartbeat | 169.254.1.0/30 | FW1 port4 = .2 |

## Following one packet out

SALES-2 pings 8.8.8.8:

1. DHCP gives it 192.168.110.3 with gateway 192.168.110.254, the HSRP virtual IP shared by DSW1 and DSW2.
2. SW1 tags the frame VLAN 10 and sends it up a trunk to the core.
3. DSW1 (HSRP active) routes it using the OSPF-learned default route.
4. FW1 (192.168.100.1) matches the `LAN_to_WAN` policy, applies NAT and sends it out port1.
5. R1 receives it on 192.168.10.1 and forwards it out its WAN port.
6. The reply returns the same way; OSPF tells every device where 192.168.110.0/24 lives.

If DSW1 fails, DSW2 takes over at step 3 and PCs keep the same gateway address.

<br/>

<h2 align="center">Setup & Usage</h2>

## Configuration

Configuration excerpts taken from the lab documentation are in [`configs/`](configs/):

| Path | Contents |
|---|---|
| [`configs/access/SW1.cfg`](configs/access/SW1.cfg) | VLAN 10 access switch (SW2/SW3 identical except VLAN 20/30) |
| [`configs/core/DSW1-excerpt.cfg`](configs/core/DSW1-excerpt.cfg) | HSRP, LACP, DHCP and OSPF on the core |
| [`configs/edge/R1.cfg`](configs/edge/R1.cfg) | Edge router with DHCP WAN and default-route origination |
| [`configs/firewall/FW1-excerpt.cfg`](configs/firewall/FW1-excerpt.cfg) | FortiGate static route, OSPF redistribution and NAT policy |

These are excerpts, not full running-configs.

> **Lab values only.** All addresses are private lab ranges used to document this topology. Change them to match your own environment, and do not reuse this setup in production without the hardening in [`notes/next-steps.md`](notes/next-steps.md).

Before adding full device configs, remove or replace password and secret hashes (`<ADMIN_PASSWORD_HASH>`), pre-shared keys (`<HA_PASSWORD>`, `<VPN_PSK>`), SNMP community strings (`<SNMP_COMMUNITY>`), certificates and private keys, serial numbers, and any public IP (`<PUBLIC_IP>`).

<br/>

<h2 align="center">Results / Specs</h2>

## Verification

| Evidence | What it shows |
|---|---|
| [FortiGate interfaces](docs/images/02-fortigate-interfaces.png) | port1 to R1, port2 management, port3 to core, port4 heartbeat, with the planned addresses |
| [FortiGate policies](docs/images/03-fortigate-policies.png) | `Allow-MGMT-GUI` on port2, `LAN_to_WAN` with NAT on port3 to port1, then implicit deny |
| [HSRP and OSPF](docs/images/04-hsrp-ospf-verification.png) | DSW1 HSRP active for VLANs 10/20/30, FULL OSPF neighbours, default route `O*E2` via 192.168.100.1 |

Client results:

- DHCP worked in all three VLANs (SALES-2 192.168.110.3, IT-1 192.168.120.1, HR PC 192.168.130.1).
- Each reached 8.8.8.8 with replies in roughly 30 to 40 ms.
- IT-Admin (192.168.200.10) reached the firewall at 192.168.200.1: five pings, five replies.

## Status and honest limitations

- **FortiGate HA is configured but not proven.** Group `ENT-HA`, port4 heartbeat and config sync are set, but `get system ha status` on FW1 still reported standalone mode.
- **The second internet path (R2/FW2) is in place but untested.** All tests exit via R1 and FW1.
- **No failover test yet.** See [`notes/next-steps.md`](notes/next-steps.md).

## Problems solved

See [`notes/troubleshooting.md`](notes/troubleshooting.md): VMware dropping traffic after the firewall switched to a virtual MAC, Cisco-to-FortiGate Layer 2 links not passing frames, and the core lacking a default route.

## Key takeaways

1. Redundancy is a chain, only as strong as the layer you forgot to double.
2. Some of the worst time sinks were EVE-NG and VMware behaviour, not networking theory; budget time for the platform.
3. Save configurations as you go. Pulling running configs from every device made the write-up far easier.

## Repository structure

```
.
├── README.md
├── LICENSE
├── .gitignore
├── configs/
│   ├── access/SW1.cfg
│   ├── core/DSW1-excerpt.cfg
│   ├── edge/R1.cfg
│   └── firewall/FW1-excerpt.cfg
├── docs/
│   ├── Enterprise-Network-Lab-Documentation.pdf
│   └── images/
└── notes/
    ├── troubleshooting.md
    └── next-steps.md
```

## Tools

EVE-NG, VMware Workstation (VMnet8 NAT), Cisco IOS switching/routing images, FortiGate VM64-KVM (v7.0.4).

## Author

Muhammed Siyas K C. Feel free to open an issue or get in touch to compare notes.
