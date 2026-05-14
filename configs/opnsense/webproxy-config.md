# OPNsense — Transparent Web Proxy + Content Filter

> **Goal:** Intercept HTTP traffic from clients without requiring them to configure a proxy, and block known social media + malware domains using the **Université de Toulouse UT1** blocklists.

---

## Why Transparent?

Two reasons:
1. **Zero client configuration** — works on any device that uses DHCP
2. **Cannot be bypassed** — users can't just "uncheck the proxy" in their browser settings

The trade-off: HTTPS interception requires installing a CA certificate on every
client. For this case study we proxy HTTP (port 80) transparently and let HTTPS
go through directly.

---

## Configuration Steps (OPNsense Web UI)

### 1. Enable the Web Proxy
`Services → Web Proxy → Administration → General Forward Proxy Settings`

- ✅ Enable proxy
- Bind to: `LAN` interface (in our topology: TRANSIT)
- Allow users on interfaces: `TRANSIT, CLIENT`
- Proxy port: `3128`
- Transparent HTTP proxy: ✅ Enabled
- Logging: ✅ Enable Access Log

### 2. Add Authentication (Optional but Recommended)
For traceability — knowing **who** visited what.
- `Services → Web Proxy → Administration → Forward Proxy → Authentication Settings`
- Method: `LDAP` (against the Windows AD)

### 3. Install UT1 Blocklists
`Services → Web Proxy → Administration → Remote Access Control Lists`

| Field | Value |
|-------|-------|
| Filename | `ut1-social-networks` |
| URL | `http://dsi.ut-capitole.fr/blacklists/download/social_networks.tar.gz` |
| Categories | `domain` |
| Enabled | ✅ |

Repeat for other categories:
- `malware`
- `phishing`
- `cryptojacking`

Then **Download ACLs** (button at top) — this pulls the lists and updates Squid.

### 4. Create Access Rules
`Services → Web Proxy → Administration → Forward Proxy → Access Control Lists`

| Order | Action | Source | Destination List | Note |
|-------|--------|--------|------------------|------|
| 1 | Block | any | `ut1-malware` | Block known-bad domains |
| 2 | Block | any | `ut1-phishing` | Block phishing |
| 3 | Block | CLIENT | `ut1-social-networks` | Workplace policy |
| 4 | Allow | any | any | Default allow |

### 5. Custom Block Page

`Services → Web Proxy → Administration → Forward Proxy → General → Error language`
Set a custom error template explaining the company IT policy.

---

## How traffic flows

```
Client browser
   │
   │ HTTP GET facebook.com
   ▼
Firewall (intercepts)
   │
   ▼
Squid Proxy
   │
   │ check ACL against ut1-social-networks
   │
   ├─── match → return 403 "Blocked by IT policy"
   │
   └─── no match → forward to internet
```

---

## Verification

```bash
# Access log location
tail -f /var/log/squid/access.log

# Watch a blocked request
# (from a client, try to access facebook.com)
# You should see: TCP_DENIED/403 in the log
```

### Sample log line
```
1734000000.000   12 10.116.118.50 TCP_DENIED/403 4180 GET http://facebook.com/ - HIER_NONE/- text/html
```

---

## Maintenance

The UT1 blocklists are updated **weekly** by the maintainers. Schedule a cron job
to refresh the lists:

```
System → Settings → Cron → Add
Service: Squid Web Proxy: Download ACLs
Schedule: Weekly, Sunday 03:00
```
