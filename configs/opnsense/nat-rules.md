# OPNsense — NAT Rules

> **Goal:** Allow internal users to reach the DMZ web server via the friendly URL `http://intranet.cardinalbierimport.intern`, and provide outbound NAT for internal-to-internet traffic.

---

## Port-Forward (NAT inbound)

These rules accept traffic on the firewall and forward it to the DMZ web server.

| # | Interface | Source | Destination | Port | Translated to | Note |
|---|-----------|--------|-------------|------|---------------|------|
| 1 | TRANSIT | any internal | firewall IP | 80/TCP | `10.14.116.10:80` | Web HTTP |
| 2 | TRANSIT | any internal | firewall IP | 443/TCP | `10.14.116.10:443` | Web HTTPS |

### Web UI path
`Firewall → NAT → Port Forward → +` (add)

### Equivalent CLI (pfctl-style preview)
```
rdr on transit proto tcp from 10.0.0.0/8 to <firewall> port 80 -> 10.14.116.10
rdr on transit proto tcp from 10.0.0.0/8 to <firewall> port 443 -> 10.14.116.10
```

---

## Outbound NAT

Default OPNsense behavior translates internal → external traffic to the firewall's
WAN IP. We use **Hybrid outbound NAT** so we can add custom rules.

### Rule: client subnet → internet
| Interface | Source | Destination | Translation |
|-----------|--------|-------------|-------------|
| WAN | `10.116.118.0/24` (CLIENT) | any | WAN IP |
| WAN | `10.115.117.0/24` (SERVER) | any | WAN IP |

DMZ does **not** get outbound NAT — DMZ hosts only respond to incoming traffic.

---

## Verification

After applying, test from a CLIENT-side host:

```bash
# DNS resolves to firewall IP
dig intranet.cardinalbierimport.intern
# → 10.15.17.2

# HTTP request reaches the DMZ server
curl -v http://intranet.cardinalbierimport.intern
# Look for: "Server: Apache/2.4.x" in response headers
```

On the firewall, watch the NAT translation in real time:

```
Firewall → Diagnostics → States
# Filter: dst port 80 → see active rdr translations
```
