# NetGuard — IP Addressing Plan

## 1. Site Address Allocation

| Location | Network |
|---|---|
| Riyadh HQ | 10.10.0.0/16 |
| Jeddah | 10.20.0.0/16 |
| Madinah | 10.30.0.0/16 |

## 2. VLAN Addressing Plan

| VLAN | Department | Network | Subnet Mask | Gateway | Broadcast | Usable Hosts |
|---|---|---|---|---|---|---:|
| 10 | HR | 10.10.10.0/26 | 255.255.255.192 | 10.10.10.1 | 10.10.10.63 | 62 |
| 20 | Finance | 10.10.20.0/26 | 255.255.255.192 | 10.10.20.1 | 10.10.20.63 | 62 |
| 30 | IT | 10.10.30.0/26 | 255.255.255.192 | 10.10.30.1 | 10.10.30.63 | 62 |
| 40 | Employees | 10.10.40.0/24 | 255.255.255.0 | 10.10.40.1 | 10.10.40.255 | 254 |
| 50 | Servers | 10.10.50.0/27 | 255.255.255.224 | 10.10.50.1 | 10.10.50.31 | 30 |
| 60 | Guest | 10.10.60.0/24 | 255.255.255.0 | 10.10.60.1 | 10.10.60.255 | 254 |
| 99 | Management | 10.10.99.0/27 | 255.255.255.224 | 10.10.99.1 | 10.10.99.31 | 30 |
| 110 | Jeddah Users | 10.20.10.0/24 | 255.255.255.0 | 10.20.10.1 | 10.20.10.255 | 254 |
| 120 | Jeddah Management | 10.20.20.0/27 | 255.255.255.224 | 10.20.20.1 | 10.20.20.31 | 30 |
| 210 | Madinah Users | 10.30.10.0/25 | 255.255.255.128 | 10.30.10.1 | 10.30.10.127 | 126 |
| 220 | Madinah Management | 10.30.20.0/27 | 255.255.255.224 | 10.30.20.1 | 10.30.20.31 | 30 |

## 3. Infrastructure Servers

| Server | IP Address | Function |
|---|---|---|
| DHCP & DNS | 10.10.50.10 | Automatic IP assignment and name resolution |
| Web Server | 10.10.50.11 | Internal corporate website |
| Monitoring Server | 10.10.50.12 | Network monitoring and logging |
| Backup Server | 10.10.50.13 | Data backup and recovery |

## 4. Addressing Policy

- Static IP addresses for servers and network infrastructure.
- Dynamic IP addresses for employee workstations through DHCP.
- The first usable IP address is reserved for the default gateway.
- Separate management subnets for each location.
- Private IPv4 addressing using RFC 1918.
