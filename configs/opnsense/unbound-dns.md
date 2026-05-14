# OPNsense — Unbound DNS with Split Horizon

> **Goal:** Internal domains (`.intern`, `.local`, `.dmz`) resolve from our own DNS;
> everything else recurses to public DNS.

---

## Why Split-Horizon?

A "split horizon" means **internal names resolve differently than external ones**.
The `intranet.cardinalbierimport.intern` hostname must only work inside the network —
public users on the internet should not see it.

This protects internal topology from being enumerated.

---

## Configuration

### 1. Enable Unbound
`Services → Unbound DNS → General Settings`

- ✅ Enable Unbound
- Listen Port: `53`
- Network Interfaces: `LAN, TRANSIT, OPT1 (DMZ)`
- DNSSEC: ✅ Enable (validates upstream responses)
- Forwarding mode: ❌ Disabled (we recurse directly)

### 2. Define Internal Zones

`Services → Unbound DNS → Overrides → Host Overrides`

Add A-records for internal services:

| Host | Domain | IP | Description |
|------|--------|----|-------------|
| `intranet` | `cardinalbierimport.intern` | `10.14.116.10` | DMZ web server |
| `vmlf1` | `local` | `10.115.117.20` | File server |
| `vmws1` | `local` | `10.115.117.11` | DHCP/DNS server |
| `firewall` | `local` | `10.15.17.2` | This firewall |

### 3. Domain Overrides (Optional)

If we wanted to delegate a subzone to AD:
`Services → Unbound DNS → Overrides → Domain Overrides`

| Domain | Server |
|--------|--------|
| `ad.local` | `10.115.117.11:53` |

---

## How Clients Get DNS

The DHCP server (Windows Server in the SERVER segment) hands out:
- **Primary DNS:** `10.15.17.2` (the firewall = Unbound)
- **DNS Suffix:** `cardinalbierimport.intern`

So a client typing `intranet` in a browser will try:
1. `intranet` (no answer)
2. `intranet.cardinalbierimport.intern` ✅ resolves to `10.14.116.10`

---

## Verification

From a client VM:
```bash
# Direct query
dig @10.15.17.2 intranet.cardinalbierimport.intern
# Should return: 10.14.116.10

# Short-name lookup (via DNS suffix)
ping intranet
# Should resolve via the suffix to the same IP
```

From a network admin perspective:
```bash
# Watch DNS queries in real time
tail -f /var/log/unbound.log

# Query the cache stats
unbound-control stats | grep -E "(num.queries|cache.hits)"
```

---

## DNSSEC

Enabling DNSSEC means Unbound rejects responses with broken signatures. Without it,
a man-in-the-middle could feed clients fake IPs for public domains.

**Trade-off:** some misconfigured public domains will fail to resolve. Document
any exceptions for IT support.
