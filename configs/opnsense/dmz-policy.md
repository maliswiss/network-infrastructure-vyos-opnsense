# OPNsense — DMZ Security Policy

> **Principle:** The DMZ exists to expose services to less-trusted networks. We assume the DMZ host can be compromised and design the policy so a breach there cannot reach internal systems.

---

## What's in the DMZ?

| Host | Role | IP | Open Ports |
|------|------|----|-----------|
| Apache web server | Internal intranet site | `10.14.116.10` | `80/tcp`, `443/tcp` |

That's it. Single-purpose hosts in the DMZ.

---

## Allowed Traffic Matrix

| From | To | Protocol/Port | Allow? |
|------|----|---------------| ------ |
| TRANSIT (internal) | DMZ web server | TCP/80, 443 | ✅ |
| TRANSIT | DMZ web server | anything else | ❌ |
| DMZ web server | Internet (WAN) | TCP/80, 443 (updates) | ✅ |
| DMZ web server | DMZ-internal DNS (firewall) | UDP/53 | ✅ |
| DMZ web server | TRANSIT, SERVER, CLIENT | anything | ❌ **block** |
| Internet (WAN) | DMZ web server | TCP/80, 443 (via NAT) | ✅ |
| Internet (WAN) | DMZ web server | anything else | ❌ |

---

## The Critical Rule

```
block from DMZ-net to internal-nets (TRANSIT, SERVER, CLIENT)
```

This is non-negotiable. Without it, an attacker who pops the web server can pivot
into the file server, the AD, the workstation network. **With it**, the blast
radius is contained to the DMZ.

---

## Implementation in OPNsense

`Firewall → Rules → DMZ`

| # | Action | Source | Destination | Port | Log |
|---|--------|--------|-------------|------|-----|
| 1 | ✅ Pass | DMZ host | this firewall | 53 (UDP) | No |
| 2 | ✅ Pass | DMZ host | `!RFC1918` (WAN only) | 80, 443 | No |
| 3 | ❌ Block | DMZ net | RFC1918 nets | any | Yes |
| 4 | ❌ Block (default) | any | any | any | Yes |

The `!RFC1918` is "anywhere except private addresses" — i.e. only the public internet.

---

## Apache Hardening (on the DMZ host)

Beyond the firewall, the web server itself is hardened:

```apache
# /etc/apache2/conf-enabled/security.conf
ServerTokens Prod
ServerSignature Off
Header set X-Frame-Options "SAMEORIGIN"
Header set X-Content-Type-Options "nosniff"
Header set Referrer-Policy "strict-origin-when-cross-origin"
```

```bash
# UFW on the DMZ host
sudo ufw default deny incoming
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow from 10.115.117.0/24 to any port 22 proto tcp  # SSH from admin VLAN only
sudo ufw enable
```

---

## Testing the Policy

From inside the DMZ host:
```bash
# Try to reach an internal server — should fail
nc -vz 10.115.117.11 445
# Expected: Connection refused / timeout

# Try to reach the internet — should succeed
curl -I https://www.debian.org
# Expected: HTTP/2 200
```

From a client VM:
```bash
# Reach the DMZ web server — should succeed
curl -I http://intranet.cardinalbierimport.intern
# Expected: HTTP 200 with Server: Apache header
```
