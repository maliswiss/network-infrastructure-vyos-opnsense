# Case Study Report — Cardinal Bier Import AG

> **Author:** MALI GIBB Informatik HF
> **Module:** Network Basics 2 (NB2) — Fallstudie
> **Institution:** GIBB Berufsfachschule Bern
> **Date:** December 2024

---

## 1. Executive Summary

This case study documents the design and implementation of a complete corporate
network for a fictional company, **Cardinal Bier Import AG**, on virtualized
infrastructure. The network spans four isolated segments (Client, Server, Transit,
DMZ) connected via a VyOS router and an OPNsense firewall.

The implementation includes:
- VyOS router with static routing and DHCP relay
- OPNsense firewall with NAT, segmentation, transparent web proxy, and DNS
- Windows Server providing DHCP and DNS to the internal segments
- Apache web server hosted in the DMZ for internal use
- Content filtering via UT1 blocklists

All requirements from the original case study brief were met, with additional
hardening applied based on security best practices.

---

## 2. Network Topology Overview

The network is segmented into four `/24` subnets:

| Segment | Subnet | Purpose |
|---------|--------|---------|
| TRANSIT | `10.15.17.0/24` | Backbone between router and firewall |
| SERVER | `10.115.117.0/24` | Infrastructure services (DHCP, DNS, file) |
| CLIENT | `10.116.118.0/24` | End-user workstations |
| DMZ | `10.14.116.0/24` | Public-facing services (web server) |

The full topology diagram is in [`architecture/topology.md`](../architecture/topology.md).

---

## 3. Implementation Details

### 3.1 VyOS Router

Three interfaces, one per segment plus the transit link to the firewall. Routing
is purely static — the topology is small and stable enough that dynamic routing
would add complexity without benefit.

DHCP relay forwards client broadcasts to the DHCP server in the SERVER segment.

See [`configs/vyos/`](../configs/vyos/) for the full configuration.

### 3.2 OPNsense Firewall

Three roles in one box:
1. **Firewall** with explicit rules per interface
2. **NAT** for inbound (port-forward to DMZ) and outbound (masquerade)
3. **Unbound DNS** providing internal-zone resolution with split horizon
4. **Squid Web Proxy** transparently intercepting HTTP for content filtering

All rules follow default-deny posture: only explicitly allowed traffic passes.

See [`configs/opnsense/`](../configs/opnsense/) for the full configuration.

### 3.3 DMZ Web Server

A single Apache host serving an internal intranet site at
`http://intranet.cardinalbierimport.intern`. The host is firewalled at two levels:
1. UFW on the host itself (allow only 80, 443, SSH from admin zone)
2. OPNsense rules preventing it from initiating connections to internal segments

This is the standard DMZ security pattern: assume the public-facing service can
be breached, and contain the blast radius.

### 3.4 DHCP + DNS

Windows Server in the SERVER segment provides:
- DHCP scope for the CLIENT subnet (`10.116.118.11 – 200`)
- DNS for `.cardinalbierimport.intern` zone records
- Static reservations for printers and fixed devices

The DHCP scope hands out the firewall's IP (`10.15.17.2`) as the DNS server.
This routes all internal DNS through Unbound, which has split-horizon overrides
for internal names and recurses externally for public ones.

---

## 4. Results

| Acceptance Criterion | Status |
|----------------------|--------|
| Clients receive IPs via DHCP relay | ✅ Pass |
| Internal users can reach intranet via friendly URL | ✅ Pass |
| DMZ web server is firewalled (cannot reach internal) | ✅ Pass |
| Social media sites are blocked with user warning page | ✅ Pass |
| DNS resolves `*.local` and `*.intern` correctly | ✅ Pass |
| WAN access works for clients (via proxy) | ✅ Pass |
| Firewall logs all blocked traffic | ✅ Pass |

---

## 5. Lessons Learned

### Technical
- **Subnetting discipline pays off.** Designing the IP plan up front (especially
  the transit subnet) saved hours of "wait, what gateway should this device use?"
  later.
- **DHCP relay is non-obvious.** It looks like a server, but it isn't — it's a
  forwarder. Mixing up server-and-relay caused my first failed DHCP test.
- **DMZ blocking rules belong on egress, not ingress.** Limiting what the DMZ
  can *initiate* is the critical control, not what it can receive.
- **DNS split horizon is essential.** Internal hostnames must not leak to public
  DNS — Unbound's host overrides solved this cleanly.

### Process
- **Document as you go.** I started writing this report from day 1, and by the
  time the network was fully working, 80% of the documentation was already done.
- **Test each layer before the next.** I verified DHCP before adding DNS, then
  DNS before adding the proxy. Debugging is much easier when only one variable
  is new.

### Things I'd do differently next time
- Add **VLANs** (802.1Q) instead of separate physical NICs — more flexible
- Use **ACME / Let's Encrypt** for the DMZ web server (HTTPS)
- Replace static routing with **OSPF** for resilience
- Add **monitoring** (LibreNMS, Grafana with SNMP exporters)

---

## 6. References

- [VyOS User Guide](https://docs.vyos.io/en/equuleus/)
- [OPNsense Documentation](https://docs.opnsense.org/)
- [UT1 Web Blocklists](https://dsi.ut-capitole.fr/blacklists/)
- [Apache Hardening Guide](https://httpd.apache.org/docs/2.4/misc/security_tips.html)
- [DNS Best Practices (NIST SP 800-81-2)](https://csrc.nist.gov/publications/detail/sp/800-81/2/final)
