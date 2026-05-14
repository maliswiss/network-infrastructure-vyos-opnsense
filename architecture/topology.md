# Network Topology

## High-level Mermaid Diagram

```mermaid
graph TB
    INET[/Internet<br/>uplink/]:::wan

    subgraph "TRANSIT 10.15.17.0/24"
        FW[OPNsense Firewall<br/>10.15.17.2]
        RTR[VyOS Router<br/>10.15.17.4]
    end

    subgraph "DMZ 10.14.116.0/24"
        WEB[Apache Web Server<br/>10.14.116.10<br/>intranet.cardinalbierimport.intern]
    end

    subgraph "SERVER 10.115.117.0/24"
        DHCP[Windows Server<br/>10.115.117.11<br/>DHCP + DNS]
        FILE[File Server<br/>10.115.117.20]
    end

    subgraph "CLIENT 10.116.118.0/24"
        C1[Workstation 1<br/>DHCP-assigned]
        C2[Workstation N<br/>DHCP-assigned]
    end

    INET --- FW
    FW --- RTR
    FW --- WEB
    RTR --- DHCP
    RTR --- FILE
    RTR --- C1
    RTR --- C2

    C1 -. "DHCP request" .-> RTR
    RTR -. "DHCP relay" .-> DHCP

    classDef wan fill:#ffe5e5,stroke:#c00
    classDef dmz fill:#fff3cd,stroke:#e6a700
```

---

## Traffic Flow Examples

### Client browses an internal site

```mermaid
sequenceDiagram
    participant C as Client (CLIENT)
    participant R as VyOS Router
    participant F as OPNsense
    participant D as DNS (firewall)
    participant W as Web Server (DMZ)

    C->>D: DNS query 'intranet.cardinalbierimport.intern'
    Note over D: Unbound has host override → 10.14.116.10
    D-->>C: Answer 10.14.116.10
    C->>R: HTTP GET to 10.14.116.10:80
    R->>F: Forward to firewall (default route)
    F->>F: Match firewall rule (TRANSIT → DMZ:80 allowed)
    F->>W: HTTP GET
    W-->>F: HTTP 200 OK
    F-->>R: Response (state table tracked)
    R-->>C: Response
```

### Client browses Facebook (blocked)

```mermaid
sequenceDiagram
    participant C as Client (CLIENT)
    participant P as Squid Proxy (firewall)
    participant U as UT1 blocklist
    participant I as Internet

    C->>P: HTTP GET facebook.com (transparently intercepted)
    P->>U: Check destination against blocklist
    U-->>P: facebook.com matches 'social_networks'
    P-->>C: HTTP 403 "Blocked by IT policy"
    Note over I: Connection to Internet never happens
```

### Client boots up — DHCP

```mermaid
sequenceDiagram
    participant C as Client (boot)
    participant R as VyOS Router (DHCP relay)
    participant S as DHCP Server

    C->>R: DHCPDISCOVER (broadcast)
    R->>S: DHCPDISCOVER (unicast relay)
    S->>R: DHCPOFFER (10.116.118.50, opts...)
    R->>C: DHCPOFFER
    C->>R: DHCPREQUEST
    R->>S: DHCPREQUEST (relay)
    S->>R: DHCPACK
    R->>C: DHCPACK
    Note over C: Client now has IP, GW, DNS, suffix
```
