# Lessons Learned

A retrospective on what worked, what didn't, and what I'd do differently next time.

---

## What worked well

### 1. IP-plan first
Before touching VyOS or OPNsense, I wrote out the subnetting plan on paper.
Knowing in advance what each subnet was for, what gateway each host used, and
where the boundaries were saved hours of "wait, which one is the firewall side?"
during configuration.

### 2. Layered testing
I didn't try to bring up everything at once. The order was:
1. Static IPs work
2. Routing works (ping across segments)
3. DHCP works (clients get IPs)
4. DNS works (names resolve)
5. Internal web access works
6. Proxy works
7. External web access works

When each layer was solid, debugging the next one was easy — there was only
one new variable.

### 3. Documenting as I went
I kept a running text file with every command I ran, every config option I
changed, and what the result was. When I wrote the final report, 80% of it was
already drafted from those notes.

### 4. Default deny everywhere
Starting with "block everything, then open what I need" caught at least two
misconfigurations early — when something didn't work, I knew exactly which rule
was missing.

---

## What didn't work the first time

### 1. DHCP relay vs DHCP server confusion
First attempt: I configured a `dhcp-server` block on the VyOS router thinking
that was "the relay". Clients got IPs, but with wrong gateway and DNS, because
my router-side DHCP was overriding the real one.

**Fix:** Removed the `dhcp-server` config, kept only `dhcp-relay`. Tested,
worked first time.

### 2. Asymmetric routing
After setting up the router and firewall, pinging from the SERVER to the DMZ
worked, but the reverse didn't. After 30 minutes of head-scratching, I realized
the firewall didn't have a return route for the SERVER subnet — the default route
was pointing back through itself.

**Fix:** Added explicit static routes on the firewall for each internal subnet,
next-hop = VyOS router.

### 3. DNS not resolving short names
`ping intranet` failed, but `ping intranet.cardinalbierimport.intern` worked.

**Cause:** DHCP scope wasn't pushing the DNS suffix.

**Fix:** Added DHCP option 015 (DNS Domain) = `cardinalbierimport.intern`.

### 4. Squid blocking legitimate sites
The first UT1 blocklist import enabled too many categories. Stack Overflow ended
up in a blocked category, which made debugging the proxy itself ironic.

**Fix:** Curated the category list to: `social_networks`, `malware`, `phishing`.
Documented the policy so future me / other admins know why.

### 5. DMZ Apache binding to all interfaces
When I hardened the DMZ server, I forgot Apache was listening on `0.0.0.0` —
which on a multi-NIC VM could potentially serve traffic from unintended
interfaces. (In the actual topology this was moot because of the firewall, but
defense in depth.)

**Fix:** `Listen 10.14.116.10:80` in `apache2.conf` to bind only to the DMZ
interface.

---

## What I'd do differently next time

### 1. Use VLANs instead of physical NICs
The lab gave each segment its own physical NIC. In a real deployment, segments
ride on the same physical link with 802.1Q tags. Practicing with VLANs would
have been more realistic.

### 2. Dynamic routing (OSPF)
For a four-segment network, static routing is fine. But OSPF would survive a
link failure better and is more representative of what enterprises actually run.

### 3. HTTPS for the DMZ web server
The current setup only does HTTP. Let's Encrypt + cert-manager would have added
real-world TLS hygiene practice.

### 4. Automated configuration
VyOS configs can be saved as text and loaded with `load`. OPNsense configs can
be exported as XML. Storing both in this repo as the source of truth, and
applying them via Ansible/Salt, would have been a great DevOps add-on.

### 5. Monitoring stack
LibreNMS or Zabbix with SNMP exporters on every device would give visibility
into the network: bandwidth, error rates, link state. The case study didn't
require it, but it's what would actually be the first thing added in production.

---

## Skills practiced

| Skill | Where |
|-------|-------|
| Subnetting & routing | IP plan, VyOS routes |
| Firewalling | OPNsense rules |
| NAT (inbound + outbound) | OPNsense |
| DNS administration | Unbound + Windows DNS |
| DHCP with relay | VyOS + Windows |
| Web proxy + content filtering | Squid on OPNsense |
| Web server hardening | Apache + UFW |
| Documentation as code | This repository |

This case study tied together every part of NB1 (basics) and NB2 (applied) into
a single working system — exactly the kind of integration a real network
engineer does on day one of a job.
