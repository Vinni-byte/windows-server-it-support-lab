# Network Topology

The lab consists of three virtual machines connected through an internal VirtualBox network.

```mermaid
flowchart TD
    Internet["Internet"] --> NAT["VirtualBox NAT"]
    NAT --> DC["DC01<br/>Windows Server 2025<br/>AD DS / DNS / File Shares<br/>192.168.56.10"]
    DC --- LAN["IT - LAB<br/>192.168.56.0/24"]
    LAN --- CLIENT["CLIENT01<br/>Windows 11 Pro<br/>192.168.56.20"]
    LAN --- ADMIN["ADMIN01<br/>Windows 11 Pro / RSAT<br/>192.168.56.30"]
```

## Network Configuration

| Machine | IP Address | Role |
|---|---|---|
| DC01 | 192.168.56.10 | Domain Controller, DNS and File Server |
| CLIENT01 | 192.168.56.20 | User Workstation |
| ADMIN01 | 192.168.56.30 | Administrative Workstation |

## Design

- Domain: `itlab.test`
- Internal network: `IT - LAB`
- Subnet: `192.168.56.0/24`
- DNS server: `192.168.56.10`

DC01 has a separate NAT adapter for internet connectivity.

CLIENT01 and ADMIN01 operate on the internal lab network without a default gateway.

ADMIN01 uses RSAT to perform delegated Active Directory administration without requiring direct interactive access to DC01.
