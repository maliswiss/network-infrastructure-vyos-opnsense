# Test Plan — Validation Procedures

> **Goal:** Prove every part of the network works as designed.

Each test below is a black-box verification: input, action, expected outcome.

---

## T1 — DHCP Relay

**Setup:** Boot a fresh client VM on the CLIENT subnet (no manual IP).

**Action:**
```bash
sudo dhclient -v eth0
```

**Expected:**
- VM receives an IP in range `10.116.118.11 – 200`
- Gateway: `10.116.118.1`
- DNS server: `10.15.17.2`
- DNS suffix: `cardinalbierimport.intern`

**Verify:**
```bash
ip a show eth0
cat /etc/resolv.conf
```

---

## T2 — Internal DNS

**Action:**
```bash
dig intranet.cardinalbierimport.intern
dig vmws1.local
dig firewall.local
```

**Expected:** Each query returns the configured static A-record IP.

---

## T3 — Internal Web Service

**Action:**
```bash
curl -I http://intranet.cardinalbierimport.intern
```

**Expected:**
```
HTTP/1.1 200 OK
Server: Apache/2.4.x
...
```

---

## T4 — DMZ Outbound Block

**Setup:** SSH to the DMZ web server.

**Action:**
```bash
nc -vz 10.115.117.20 445   # try to reach internal file server
nc -vz 10.115.117.11 53    # try to reach DNS port internally
```

**Expected:** Both fail (connection timeout or refused — depending on firewall logging mode).

---

## T5 — DMZ Outbound Allow (Internet)

**Setup:** SSH to the DMZ web server.

**Action:**
```bash
curl -I https://www.debian.org
```

**Expected:** `HTTP/2 200`

---

## T6 — Web Proxy Block (Social Media)

**Setup:** Client VM with default DHCP-assigned settings.

**Action:** In a browser, navigate to `http://facebook.com`.

**Expected:** Squid returns a `403 Forbidden` page with the IT policy message.

**Verify on firewall:**
```bash
tail /var/log/squid/access.log | grep TCP_DENIED
```

---

## T7 — Web Proxy Allow (Allowed Site)

**Action:** In a browser, navigate to `https://www.debian.org` (HTTPS, not proxied) and `http://example.com` (HTTP, proxied).

**Expected:** Both load normally.

**Verify on firewall:**
```bash
tail /var/log/squid/access.log | grep TCP_MISS
```

---

## T8 — NAT Port Forward (WAN → DMZ)

**Setup:** Test from outside the firewall (i.e. from the upstream lab network).

**Action:**
```bash
curl -I http://<firewall-wan-ip>:80
```

**Expected:** Hits the DMZ Apache server → returns 200.

**Verify on firewall:**
```
Firewall → Diagnostics → States — filter dst port 80
```
Should see active NAT translation.

---

## T9 — Routing Table Correctness

**Action (on VyOS router):**
```bash
show ip route
```

**Expected:** All four direct routes plus the static default route to the firewall.

---

## T10 — Firewall Default Deny

**Setup:** From a CLIENT host, try to reach a service that has no allow rule.

**Action:**
```bash
nc -vz 10.115.117.11 3389   # RDP not opened to clients
```

**Expected:** Connection refused / timeout.

**Verify on firewall:**
```
Firewall → Log Files → Live View — should show the block event
```

---

## Acceptance Criteria

| Test | Required? | Result |
|------|-----------|--------|
| T1 | Yes (core) | ✅ |
| T2 | Yes (core) | ✅ |
| T3 | Yes (core) | ✅ |
| T4 | Yes (security) | ✅ |
| T5 | Yes (functionality) | ✅ |
| T6 | Yes (policy) | ✅ |
| T7 | Yes (functionality) | ✅ |
| T8 | Yes (external access) | ✅ |
| T9 | Yes (operational) | ✅ |
| T10 | Yes (security) | ✅ |

All ten tests pass on the deployed lab network.
