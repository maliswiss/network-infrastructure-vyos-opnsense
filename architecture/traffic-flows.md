# Traffic Flow Policy — Who Can Talk to Whom

## Allow/Block Matrix

| Source ↓ \ Destination → | TRANSIT | SERVER | CLIENT | DMZ | WAN |
|--------------------------|:-------:|:------:|:------:|:---:|:---:|
| **TRANSIT (admin)** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **SERVER** | ✅ | ✅ | ✅ | ❌ | ✅ (limited) |
| **CLIENT** | ✅ (via router only) | ✅ (specific ports) | ✅ | ✅ (80/443) | ✅ (via proxy) |
| **DMZ** | ❌ | ❌ | ❌ | ✅ (local) | ✅ (updates) |
| **WAN** | ❌ | ❌ | ❌ | ✅ (NAT 80/443) | ✅ |

---

## Specific Allowed Flows

### CLIENT → SERVER
- DNS (53/udp) → 10.115.117.11
- SMB/CIFS (445/tcp) → 10.115.117.20 (file server)
- LDAP (389/tcp) → 10.115.117.11 (AD)
- Kerberos (88/tcp+udp) → 10.115.117.11
- DHCP (relayed) → 10.115.117.11

### CLIENT → DMZ
- HTTP (80/tcp) → 10.14.116.10
- HTTPS (443/tcp) → 10.14.116.10

### CLIENT → WAN
- Only via transparent web proxy (port 80 intercepted)
- HTTPS (443) goes direct (no MITM in this lab)
- DNS resolved by firewall Unbound, never direct to public DNS

### SERVER → WAN
- Outbound only (Windows Update, package mirrors)
- No inbound — internal services are not exposed

### DMZ → WAN
- Outbound HTTP/HTTPS only (apt-get updates)
- Cannot initiate to any internal zone (key security control)

### WAN → DMZ
- Only through NAT port-forward (80, 443) → 10.14.116.10
- Stateful firewall tracks return traffic automatically

---

## Why this matrix matters

**Without this discipline:**
- A compromised workstation could attack the file server's admin ports
- A compromised DMZ host could pivot to AD
- Random outbound traffic from the SERVER zone could exfiltrate data unnoticed

**With this matrix enforced:**
- Every cross-zone flow is documented and reviewed
- Adding a new service requires explicitly opening it
- Audit logs make incident response actionable
