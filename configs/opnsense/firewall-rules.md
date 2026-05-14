# OPNsense — Firewall Rules

> **Principle:** Default deny everywhere; allow only what is required, in the direction it is required.

---

## TRANSIT Interface

Traffic arriving from the VyOS router (internal users).

| # | Action | Source | Destination | Port | Note |
|---|--------|--------|-------------|------|------|
| 1 | ✅ Pass | TRANSIT net | any | 53 (UDP/TCP) | DNS to firewall Unbound |
| 2 | ✅ Pass | TRANSIT net | DMZ host | 80, 443 | Internal users → web server |
| 3 | ✅ Pass | TRANSIT net | WAN | 80, 443 | Internet via proxy |
| 4 | ❌ Block | TRANSIT net | DMZ | any other | DMZ is isolated |
| 5 | ❌ Block | any | any | any | Default deny (implicit) |

---

## DMZ Interface

Traffic originating in the DMZ (the web server).

| # | Action | Source | Destination | Port | Note |
|---|--------|--------|-------------|------|------|
| 1 | ✅ Pass | DMZ host | any | 53 (UDP) | DNS lookups |
| 2 | ✅ Pass | DMZ host | WAN | 80, 443 | Package updates |
| 3 | ❌ Block | DMZ net | TRANSIT | any | DMZ cannot initiate to internal |
| 4 | ❌ Block | DMZ net | SERVER | any | DMZ cannot initiate to server zone |
| 5 | ❌ Block | any | any | any | Default deny |

**This is the key DMZ security pattern:** the DMZ web server can be talked to,
but it can't talk back to internal segments. If it's ever compromised, it can't
pivot to internal systems.

---

## WAN Interface

Default behavior: block everything inbound except return traffic to outbound
connections (which the stateful firewall allows automatically).

| # | Action | Source | Destination | Port | Note |
|---|--------|--------|-------------|------|------|
| 1 | ✅ Pass | any | NAT-mapped to DMZ | 80, 443 | Only via port forward |
| 2 | ❌ Block | any | any | any | Default deny |

> Note: In this lab, the WAN side isn't actually exposed to the internet — it's
> the upstream `smartlearn.ch` lab network.

---

## Logging

Every block rule should have logging enabled. After deployment:

```
Firewall → Log Files → Live View
```

Watch what gets blocked. If you see legitimate traffic in the deny log, you have
a rule missing.

---

## Common pitfall

When adding a new internal service:
1. Open the port in the firewall (rules above)
2. Open the port on the host firewall (UFW / Windows Defender Firewall)
3. Add a NAT rule if the service should be reachable via a public-ish address

Forgetting any one of these makes the service appear unreachable.
