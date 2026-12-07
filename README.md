<img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0B3D91,55:2F6FD6,100:FFC83D&text=Redundant%20Lab&fontColor=FFFFFF&fontSize=60&fontAlignY=38&animation=fadeIn&desc=One%20firewall%20is%20a%20single%20point%20of%20drama&descColor=FFFFFF&descSize=19&descAlignY=60" width="100%" alt="Gradient wave header for Redundant Enterprise Network Lab on EVE-NG"/>

<img align="right" src="./assets/readme-hero.svg" width="340" alt="Blueprint style drawing in blue and gold of a dual ISP network with paired routers, firewalls and core switches"/>

# Redundant Enterprise Network Lab on EVE-NG

### Because one firewall is a single point of drama.

A two-path company network built in EVE-NG with paired edge routers, FortiGate firewalls and multilayer core switches, plus the evidence that each layer works.

- 🏢 **Layered twins:** paired edge routers, FortiGate firewalls and multilayer core switches
- 🔁 **First-hop redundancy:** HSRP gateway, OSPF routing, LACP between the cores, centralised DHCP
- 🧱 **Three VLANs:** Sales (10), IT (20) and HR (30), plus an out-of-band management network
- 🧾 **Honest status:** what works, what broke, and what is still unproven are all written down

![EVE-NG](https://img.shields.io/badge/EVE--NG-0B3D91?style=for-the-badge)
![Cisco](https://img.shields.io/badge/Cisco_IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![FortiGate](https://img.shields.io/badge/FortiGate_7.6.x-EE3124?style=for-the-badge&logo=fortinet&logoColor=white)
![VMware](https://img.shields.io/badge/VMware_Workstation-607078?style=for-the-badge&logo=vmware&logoColor=white)
![HSRP](https://img.shields.io/badge/HSRP_%C2%B7_OSPF_%C2%B7_LACP-FFC83D?style=for-the-badge&logoColor=black)
![HA](https://img.shields.io/badge/FW_HA-CONFIGURED%2C_UNPROVEN-FFC83D?style=for-the-badge&labelColor=0B3D91)
![License](https://img.shields.io/badge/LICENSE-MIT-2F6FD6?style=for-the-badge)

<br clear="all"/>

![Topology](docs/images/01-topology.png)

<div align="center">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3000&pause=900&color=FFC83D&background=0B3D91&center=true&vCenter=true&width=760&height=56&lines=Dual+ISP.+Paired+firewalls.+Twin+core+switches;HSRP+%2B+OSPF+%2B+LACP+in+EVE-NG;Evidence+for+every+layer;What+works%2C+what+broke%2C+what+is+unproven" alt="Animated typing text for enterprise-redundant-network-lab."/>
</div>

---

## 🧭 Redundancy Topology

Almost every layer has a twin. Solid lines are what the lab proved; dashed lines are in place but untested.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0B3D91','primaryTextColor':'#FFFFFF','primaryBorderColor':'#FFC83D','lineColor':'#FFC83D','tertiaryColor':'#08306f','edgeLabelBackground':'#08306f','fontFamily':'monospace'}}}%%
flowchart TB
    ISP1(["☁️ ISP-1 · tested<br/>DHCP from VMware NAT"]) --- R1["R1 edge router"]
    ISP2(["☁️ ISP-2 · untested<br/>192.168.2.0/30"]) -.- R2["R2 edge router"]
    R1 --- FW1["🛡️ FW1 FortiGate"]
    R2 -.- FW2["🛡️ FW2 FortiGate"]
    FW1 -.- HA(["💓 HA heartbeat port4<br/>configured, unproven"])
    FW2 -.- HA

    subgraph CORE["🏛️ Core · HSRP gateway .254 · OSPF · DHCP"]
        direction LR
        DSW1["DSW1<br/>HSRP active"] <-->|LACP| DSW2["DSW2<br/>HSRP standby"]
    end

    FW1 --- DSW1
    FW1 --- DSW2
    FW2 -.-> CORE

    CORE --- SW1["SW1"]
    CORE --- SW2["SW2"]
    CORE --- SW3["SW3"]
    SW1 --- V10["VLAN 10 · Sales<br/>192.168.110.0/24"]
    SW2 --- V20["VLAN 20 · IT<br/>192.168.120.0/24"]
    SW3 --- V30["VLAN 30 · HR<br/>192.168.130.0/24"]

    classDef gold fill:#FFC83D,stroke:#0B3D91,color:#0B3D91,stroke-width:2px;
    classDef blue fill:#0B3D91,stroke:#FFC83D,color:#FFFFFF,stroke-width:2px;
    classDef light fill:#2F6FD6,stroke:#FFC83D,color:#FFFFFF,stroke-width:2px;
    classDef red fill:#EE3124,stroke:#FFFFFF,color:#FFFFFF,stroke-width:2px;
    class ISP1,ISP2 gold;
    class R1,R2,SW1,SW2,SW3 blue;
    class FW1,FW2 red;
    class DSW1,DSW2 light;
    class HA light;
    class V10,V20,V30 gold;
```

The documented packet path is VLAN → access switch → DSW1 (HSRP active) → FW1 (NAT) → R1 → ISP-1. All tests exit through R1 and FW1; the R2/FW2 path and a failover test are still on the to-do list (see **Status and honest limitations** below).

---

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

## Configuration

Configuration excerpts taken from the lab documentation are in [`configs/`](configs/):

| Path | Contents |
|---|---|
| [`configs/access/SW1.cfg`](configs/access/SW1.cfg) | VLAN 10 access switch (SW2/SW3 identical except VLAN 20/30) |
| [`configs/core/DSW1-excerpt.cfg`](configs/core/DSW1-excerpt.cfg) | HSRP, LACP, DHCP and OSPF on the core |
| [`configs/edge/R1.cfg`](configs/edge/R1.cfg) | Edge router with DHCP WAN and default-route origination |
| [`configs/firewall/FW1-excerpt.cfg`](configs/firewall/FW1-excerpt.cfg) | FortiGate static route, OSPF redistribution and NAT policy |

These are excerpts, not full running-configs. Full device configs can be added when exported from EVE-NG.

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

EVE-NG, VMware Workstation (VMnet8 NAT), Cisco IOS switching/routing images, FortiGate VM64-KVM (v7.6.x).

## Author

Muhammed Siyas K C. Feel free to open an issue or get in touch to compare notes.

---

## 📊 Repo Vibes

<div align="center">

<img src="https://github-readme-stats.vercel.app/api/pin/?username=siyaskc&repo=enterprise-redundant-network-lab.&title_color=FFC83D&text_color=FFFFFF&icon_color=FFC83D&bg_color=0B3D91&border_color=FFC83D" alt="Repository card for enterprise-redundant-network-lab."/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=siyaskc&layout=compact&langs_count=6&title_color=FFC83D&text_color=FFFFFF&bg_color=0B3D91&border_color=FFC83D" alt="Top languages card"/>

![Last commit](https://img.shields.io/github/last-commit/siyaskc/enterprise-redundant-network-lab.?style=for-the-badge&color=FFC83D&labelColor=0B3D91)
![Repo size](https://img.shields.io/github/repo-size/siyaskc/enterprise-redundant-network-lab.?style=for-the-badge&color=2F6FD6&labelColor=0B3D91)
![Top language](https://img.shields.io/github/languages/top/siyaskc/enterprise-redundant-network-lab.?style=for-the-badge&color=FFC83D&labelColor=0B3D91)

</div>

Made by [Muhammed Siyas K C](https://github.com/siyaskc) · [Portfolio](https://siyas.vercel.app/)

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=120&color=0:FFC83D,50:2F6FD6,100:0B3D91" width="100%" alt="Gradient wave footer"/>
