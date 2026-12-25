# NetGuard — Enterprise Network Architecture

```mermaid
flowchart TD
    ISP1[ISP 1] --> R1[HQ Router]
    ISP2[ISP 2] --> R1

    R1 --> FW[Firewall]

    FW --> C1[Core Switch 1]
    FW --> C2[Core Switch 2]

    C1 <--> C2

    C1 --> S1[Access Switch 1]
    C2 --> S1

    C1 --> S2[Access Switch 2]
    C2 --> S2

    C1 --> S3[Access Switch 3]
    C2 --> S3

    C1 --> S4[Server Switch]
    C2 --> S4

    S1 --> HR[HR Department]
    S1 --> FIN[Finance]

    S2 --> IT[IT Department]
    S2 --> EMP[Employees]

    S3 --> AP[Guest Wi-Fi]

    S4 --> SRV[Server Farm]

    R1 <-->|IPsec VPN| R2[Jeddah Router]
    R1 <-->|IPsec VPN| R3[Madinah Router]

    R2 --> F2[Jeddah Firewall]
    R3 --> F3[Madinah Firewall]

    F2 --> J1[Jeddah Switch]
    F3 --> M1[Madinah Switch]

    J1 --> JU[Jeddah Users]
    M1 --> MU[Madinah Users]
```

## Network Components

- Dual Internet Service Providers
- Redundant Core Switches
- Departmental VLANs
- Guest Wireless Network
- Centralized Servers
- Site-to-Site IPsec VPN
- Branch Firewalls
- Network Monitoring
