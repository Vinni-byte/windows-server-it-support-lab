# Windows Server & Active Directory – IT Support Lab

## Project Overview

I built this home lab to gain practical experience with Windows Server, Active Directory, networking, security and common IT support tasks.

My goal was to simulate a small enterprise environment where users, computers, permissions and resources are centrally managed through Active Directory.

Throughout the project, I worked with configuration, troubleshooting, access control and delegated administration.

## Lab Environment

| Machine | Operating System | IP Address | Role |
|---|---|---|---|
| DC01 | Windows Server 2025 | 192.168.56.10 | Domain Controller, DNS and File Server |
| CLIENT01 | Windows 11 Pro | 192.168.56.20 | User Workstation |
| ADMIN01 | Windows 11 Pro | 192.168.56.30 | Administrative Workstation |

- Virtualization: Oracle VirtualBox
- Active Directory domain: `itlab.test`
- Internal network: `IT - LAB`
- Subnet: `192.168.56.0/24`

## Network Architecture

```mermaid
flowchart TD
    Internet["Internet"] --> NAT["VirtualBox NAT"]
    NAT --> DC["DC01<br/>AD DS / DNS / File Shares<br/>192.168.56.10"]
    DC --- LAN["IT - LAB<br/>192.168.56.0/24"]
    LAN --- CLIENT["CLIENT01<br/>User Workstation<br/>192.168.56.20"]
    LAN --- ADMIN["ADMIN01<br/>RSAT / Admin Workstation<br/>192.168.56.30"]
```

## Skills and Technologies

- Windows Server administration
- Active Directory Domain Services
- DNS and IPv4 network configuration
- Domain joining and authentication
- Organizational Units and security groups
- Group Policy Objects
- SMB file sharing and NTFS permissions
- Group Policy drive mapping
- Delegation of Control
- Remote Server Administration Tools (RSAT)
- PowerShell and command-line troubleshooting
- Principle of least privilege

## Project Documentation

| Section | Description |
|---|---|
| [02 – Network Configuration](02-network-configuration.md) | Virtual networking and connectivity |
| [03 – Active Directory Domain](03-active-directory-domain.md) | Domain setup and DNS |
| [04 – Users, Groups and OUs](04-users-groups-and-ous.md) | Directory structure and identity management |
| [05 – Group Policy](05-group-policy.md) | Centralized user and computer policies |
| [06 – File Shares and Permissions](06-file-shares-and-permissions.md) | Resource access and drive mapping |
| [07 – Delegated Administration](07-delegated-administration.md) | Restricted administrative permissions |
| [08 – Administrative Workstation and RSAT](08-admin-workstation-rsat.md) | Remote administration and delegation testing |
| [09 – Network Topology](09-network-topology.md) | Final lab architecture |

## Troubleshooting Experience

During the project, I encountered several issues involving network connectivity, DNS resolution, virtual machine configuration and administrative permissions.

One important challenge was that my delegated ITAdmin account could not log directly into the Domain Controller.

Rather than granting unnecessary privileges, I created a separate administrative workstation with RSAT and verified that the account could create users and reset passwords within its delegated Organizational Unit.

This helped me understand the difference between administrative tools, account permissions and interactive logon rights.

## Key Takeaways

This project gave me a better understanding of how Windows-based enterprise environments are structured and managed.

I learned not only how to configure services, but also how to troubleshoot problems, verify configurations and understand why specific security restrictions exist.

The lab demonstrates practical IT support and system administration tasks in a controlled virtual environment.

## Project Status

Completed — core configuration and functional testing.

This is a personal learning project and a foundation for further development in IT infrastructure, system administration and cybersecurity.
