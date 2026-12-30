# Administrative Workstation and RSAT

## Goal

I created a separate administrative workstation named `ADMIN01` to perform delegated Active Directory administration without logging directly into the Domain Controller.

## Why a Separate Admin Workstation?

When I initially attempted to run Active Directory Users and Computers as `ITAdmin` on `DC01`, Windows denied the requested logon type with error 1385.

Instead of granting additional permissions to ITAdmin, I decided to create a dedicated administrative workstation and manage Active Directory remotely using RSAT.

## Workstation Configuration

| Configuration | Value |
|---|---|
| Hostname | ADMIN01 |
| Operating system | Windows 11 Pro |
| IPv4 address | 192.168.56.30 |
| Subnet mask | 255.255.255.0 |
| DNS server | 192.168.56.10 |
| Domain | itlab.test |
| Internal network | IT - LAB |
| Administrative tools | RSAT |

## RSAT Installation

I temporarily connected ADMIN01 to a NAT network to download and install the Active Directory administration tools.

After encountering an initial installation issue, I used PowerShell to identify and install the correct Windows capability:

```powershell
Get-WindowsCapability -Online | Where-Object Name -like 'Rsat.ActiveDirectory*' | Add-WindowsCapability -Online
```

After verifying that the installation was successful, I switched ADMIN01 back to the internal lab network, configured its static IP address and joined it to the domain.

## Delegation Testing

I logged into ADMIN01 using the ITAdmin domain account and opened Active Directory Users and Computers using `dsa.msc`.

The permissions previously delegated to the IT-Admin security group were tested.

| Test | Result |
|---|---|
| Create a user inside Lab-Users | Successful |
| Reset a user's password | Successful |
| Create a user inside Lab-Groups | New option unavailable |
| Remote Active Directory administration | Successful |

A test account named `DelegationTest` was created and its password was successfully reset.

## What I Learned

This part of the lab helped me understand the difference between administrative tools, delegated permissions and local administrator privileges.

Installing RSAT does not automatically grant administrative permissions. The actions a user can perform depend on their permissions in Active Directory.

By using a separate administrative workstation, I was able to perform common IT support tasks without granting Domain Administrator privileges or allowing direct interactive access to the Domain Controller.

This demonstrates the principle of least privilege within the scope of my lab environment.
