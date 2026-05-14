# 🌐 Network Infrastructure — VyOS Router & OPNsense Firewall

> **End-to-end network design and implementation for a multi-segment corporate network: VyOS routing, OPNsense firewall, DMZ web server, transparent web proxy, DNS, and DHCP relay — built on virtualized infrastructure.**

[![VyOS](https://img.shields.io/badge/VyOS-9F6FCC?style=flat-square&logo=opnsense&logoColor=white)](https://vyos.io/)
[![OPNsense](https://img.shields.io/badge/OPNsense-D94F00?style=flat-square&logo=opnsense&logoColor=white)](https://opnsense.org/)
[![Apache](https://img.shields.io/badge/Apache-D22128?style=flat-square&logo=apache&logoColor=white)](https://httpd.apache.org/)
[![VMware](https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white)](https://www.vmware.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

---

## 📖 Engineering Notes — MALI GIBB Informatik HF

This repository documents my **Network Basics 2 (NB2) Case Study** ("Fallstudie") project at GIBB Bern. The scenario was a fictional company — *Cardinal Bier Import AG* — that needed a complete network infrastructure designed and implemented from scratch on virtual machines.

The deliverable was a **functioning multi-segment network** with proper routing, firewall segmentation, DMZ isolation, DHCP/DNS services, and a transparent web proxy with content filtering — exactly what a small-to-medium enterprise would actually deploy.

### 🎯 Project Goals

- Design a **four-segment network** with proper isolation (Client, Server, Transit, DMZ)
- Configure a **VyOS router** with static routing and DHCP relay
- Deploy an **OPNsense firewall** with NAT, security rules, and a transparent web proxy
- Set up **DHCP and DNS services** with reservations and forward/reverse zones
- Place an **Apache web server in the DMZ**, accessible from internal networks via an internal domain
- Implement **content filtering** using publicly available blocklists (UT1)

### 🛠️ What I Built

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Router** | VyOS (open-source network OS) | Inter-VLAN routing, DHCP relay |
| **Firewall** | OPNsense | NAT, traffic filtering, web proxy, DNS |
| **DHCP/DNS Server** | Windows Server 2022 | IP assignment + name resolution |
| **Web Server** | Apache HTTPD on Linux | DMZ-hosted intranet site |
| **Web Proxy** | OPNsense Squid (transparent) | Content filtering + access logging |
| **Blocklist** | Université de Toulouse UT1 | Social media + malware domain blocking |
| **Virtualization** | VMware vSphere (lab environment) | Hosts all VMs |

### 🧠 Key Technical Learnings

- **Subnetting and routing tables** — designing four /24 networks that route through a single transit subnet
- **DHCP relay vs DHCP server** — when the DHCP server isn't on the same broadcast domain as clients, the router must forward requests
- **DMZ design pattern** — why public-facing services live in a separate zone with explicit allow rules
- **Stateful firewall rules** — letting return traffic through without separate reverse rules
- **Transparent proxy** — intercepting HTTP without client-side configuration
- **Split-horizon DNS** — internal `.intern` domain that doesn't leak to public DNS

### 🧩 Problems I Solved

| Problem | Root Cause | Solution |
|---------|-----------|----------|
| Clients couldn't get an IP | DHCP server on different subnet than clients | Configured DHCP relay on the router's client-facing interface |
| Web server in DMZ unreachable | Missing NAT rule on firewall | Added port-forward rule for 80/443 from internal to DMZ |
| `ping vmlf1.local` failed | DNS suffix not pushed via DHCP | Added DNS suffix option to DHCP scope |
| Proxy blocking legitimate sites | Overly broad blocklist category enabled | Disabled `liste_bu` category, kept only `social_networks` + `malware` |
| Asymmetric routing on the router | Missing return route on default gateway | Added static route for each internal subnet |

---

## 🗂️ Repository Structure

```
network-infrastructure-vyos-opnsense/
│
├── 📁 configs/
│   ├── vyos/                          ← VyOS router configuration
│   │   ├── interfaces.conf            ← eth0/eth1/eth2 setup
│   │   ├── routing-static.conf        ← Static routes
│   │   ├── dhcp-relay.conf            ← DHCP relay configuration
│   │   └── full-config.txt            ← Complete VyOS commit
│   └── opnsense/                      ← OPNsense firewall configuration
│       ├── nat-rules.md               ← NAT/port-forward rules
│       ├── firewall-rules.md          ← Filter rules per interface
│       ├── webproxy-config.md         ← Squid proxy + UT1 blocklists
│       ├── unbound-dns.md             ← DNS server with split horizon
│       └── dmz-policy.md              ← DMZ-specific restrictions
│
├── 📁 architecture/
│   ├── topology.md                    ← Network topology diagram (Mermaid)
│   ├── ip-plan.md                     ← Subnet allocation table
│   └── traffic-flows.md               ← Who can talk to whom
│
├── 📁 docs/
│   ├── case-study-report.md           ← Full engineering report
│   ├── test-plan.md                   ← Validation procedures
│   └── lessons-learned.md             ← Retrospective
│
├── 📁 screenshots/
│   └── README.md                      ← Index of captures
│
├── 📄 .gitignore
├── 📄 LICENSE
└── 📄 README.md                       ← You are here
```

---

## 🏗️ Network Topology

```
                  ┌──────────────────────┐
                  │   Internet / Uplink  │
                  │   (10.15.17.2/24)    │
                  └──────────┬───────────┘
                             │
                             │ TRANSIT (10.15.17.0/24)
                             │
                  ┌──────────┴───────────┐
                  │   OPNsense Firewall  │
                  │   - NAT              │
                  │   - Web Proxy        │
                  │   - Unbound DNS      │
                  │   - Content Filter   │
                  └──┬───────────────┬───┘
                     │               │
        ┌────────────┘               └────────────┐
        │ DMZ                                      │ TRANSIT
        │ (10.14.116.0/24)                         │ to VyOS Router
        │                                          │
        ▼                                          ▼
┌──────────────────┐                  ┌──────────────────────┐
│  Apache Web      │                  │   VyOS Router        │
│  Server (DMZ)    │                  │   eth0: TRANSIT      │
│                  │                  │   eth1: SERVER       │
│  intranet.       │                  │   eth2: CLIENT       │
│  cardinalbier... │                  │   DHCP Relay         │
└──────────────────┘                  └──┬───────────────┬───┘
                                         │               │
                              SERVER     │               │   CLIENT
                              (10.115.117.0/24)         (10.116.118.0/24)
                                         │               │
                                         ▼               ▼
                              ┌─────────────────┐   ┌──────────────────┐
                              │  Windows Server │   │  Client Hosts    │
                              │  - DHCP Server  │   │  - Get IP via    │
                              │  - DNS Server   │   │    DHCP relay    │
                              │  - File Server  │   │  - Browse via    │
                              └─────────────────┘   │    transparent   │
                                                    │    proxy         │
                                                    └──────────────────┘
```

See [`architecture/topology.md`](./architecture/topology.md) for the full Mermaid diagram.

---

## 📋 IP Address Plan

| Segment | Subnet | Gateway | Purpose |
|---------|--------|---------|---------|
| **TRANSIT** | `10.15.17.0/24` | `10.15.17.2` | Router ↔ Firewall transit |
| **SERVER** | `10.115.117.0/24` | `10.115.117.1` | Infrastructure services (AD, DHCP, DNS) |
| **CLIENT** | `10.116.118.0/24` | `10.116.118.1` | End-user workstations |
| **DMZ** | `10.14.116.0/24` | `10.14.116.1` | Public-facing services (web server) |

> **Note:** These are RFC1918 private addresses from the GIBB lab environment. In a real deployment, the transit/internet-facing interface would use a public IP.

---

## ⚡ Quick Configuration Snippets

### VyOS — Interface setup
```bash
configure
set interfaces ethernet eth0 address '10.15.17.4/24'
set interfaces ethernet eth0 description 'TRANSIT'
set interfaces ethernet eth1 address '10.115.117.1/24'
set interfaces ethernet eth1 description 'SERVER'
set interfaces ethernet eth2 address '10.116.118.1/24'
set interfaces ethernet eth2 description 'CLIENT'
commit
save
```

### VyOS — Static routing
```bash
set protocols static route 0.0.0.0/0 next-hop 10.15.17.2
set protocols static route 10.14.116.0/24 next-hop 10.15.17.2
commit
save
```

### VyOS — DHCP Relay
```bash
set service dhcp-relay interface eth2
set service dhcp-relay server 10.115.117.11
commit
save
```

Full configurations are in [`configs/vyos/`](./configs/vyos/) and [`configs/opnsense/`](./configs/opnsense/).

---

## 🛡️ Security Posture

| Zone | Inbound | Outbound | Notes |
|------|---------|----------|-------|
| **DMZ** | 80, 443 only | Limited (no SMB, no AD) | Cannot initiate to internal zones |
| **CLIENT** | Restricted | HTTP via proxy only | Cannot reach SERVER admin ports |
| **SERVER** | From CLIENT (selected ports) | Outbound via firewall | Hosts AD/DHCP/DNS |
| **TRANSIT** | Routing only | Routing only | No hosts directly attached |

### Content Filtering (Transparent Proxy)

Categories blocked via UT1 blocklists:
- `social_networks` — Facebook, Instagram, TikTok, etc.
- `malware` — known malicious domains
- `phishing` — credential-stealing sites

Users attempting blocked sites receive an HTTP redirect to a warning page.

---

## ✅ Validation

The [test plan](./docs/test-plan.md) covers:

1. DHCP scope assigns correct IPs to client VMs
2. DNS resolution works for `*.intern` zones from all segments
3. Internal users can reach `intranet.cardinalbierimport.intern` (DMZ)
4. External / WAN users **cannot** reach internal subnets
5. Blocked sites return the warning page, not the actual content
6. Proxy access log records all browser sessions

---

## 📜 Course Context

- **Module:** Network Basics 2 (NB2) — Fallstudie
- **Institution:** GIBB Berufsfachschule Bern
- **Programme:** HF Informatik (Plattformentwicklung)
- **Term:** December 2024

---

## 👤 Author

**MALI GIBB Informatik HF**
HF Informatik (Plattformentwicklung) @ GIBB Bern

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](./LICENSE) file for details.
