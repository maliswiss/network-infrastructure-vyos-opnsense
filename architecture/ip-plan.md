# IP Address Plan

## Subnet Allocation

| Segment | Subnet | Mask | Usable Range | Broadcast | Purpose |
|---------|--------|------|--------------|-----------|---------|
| TRANSIT | `10.15.17.0/24` | 255.255.255.0 | .1 – .254 | .255 | Router ↔ Firewall |
| SERVER | `10.115.117.0/24` | 255.255.255.0 | .1 – .254 | .255 | Infrastructure services |
| CLIENT | `10.116.118.0/24` | 255.255.255.0 | .1 – .254 | .255 | End-user devices |
| DMZ | `10.14.116.0/24` | 255.255.255.0 | .1 – .254 | .255 | Public-facing services |

> All four subnets are **RFC1918 private**. No conflict with public internet addressing.

---

## Static Address Assignments

### TRANSIT (10.15.17.0/24)
| IP | Device | Notes |
|----|--------|-------|
| 10.15.17.2 | OPNsense firewall (inside) | Default gateway for router |
| 10.15.17.4 | VyOS router (eth0) | |

### SERVER (10.115.117.0/24)
| IP | Device | Notes |
|----|--------|-------|
| 10.115.117.1 | VyOS router (eth1) | Default gateway for server zone |
| 10.115.117.11 | Windows Server | DHCP + DNS roles |
| 10.115.117.20 | File server (vmlf1) | Internal file shares |

### CLIENT (10.116.118.0/24)
| IP Range | Pool Type | Notes |
|----------|-----------|-------|
| 10.116.118.1 | Static (gateway) | VyOS eth2 |
| 10.116.118.11 – .200 | DHCP pool | End-user workstations |
| 10.116.118.201 – .254 | DHCP reservations | Network printers, fixed devices |

### DMZ (10.14.116.0/24)
| IP | Device | Notes |
|----|--------|-------|
| 10.14.116.1 | OPNsense (DMZ leg) | Gateway for DMZ |
| 10.14.116.10 | Apache web server | intranet.cardinalbierimport.intern |

---

## DHCP Scope Configuration (Windows Server)

```
Scope name:   CLIENT - 10.116.118.0/24
Start IP:     10.116.118.11
End IP:       10.116.118.200
Lease:        8 days
Options:
  003 Router:        10.116.118.1
  006 DNS Servers:   10.15.17.2 (firewall Unbound)
  015 DNS Domain:    cardinalbierimport.intern
  044 WINS Servers:  (none)
  066 Boot Server:   (none)
```

> **Note:** The DHCP option 003 (Router) **must** be the local-subnet gateway
> (10.116.118.1, the router's eth2), not the firewall.

---

## Naming Conventions

| Tier | Convention | Example |
|------|-----------|---------|
| Servers | `vm<role><num>` | `vmws1`, `vmlf1` |
| Workstations | `vmwp<num>` | `vmwp2`, `vmwp3` |
| Network devices | `<vendor><role>` | `vyos-rtr1`, `opn-fw1` |

DNS A-records follow the same scheme — what you see in DHCP is what resolves
in DNS.
