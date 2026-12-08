# DNS troubleshooting case study

[Back to project overview](../README.md)

## Problem

The Windows 11 workstation could not locate the Active Directory domain during the join.

## Starting configuration

I configured the Windows Server 2022 domain controller with a static IPv4 address and installed DNS with AD DS. The Windows 11 client obtained its IPv4 address through DHCP. Both virtual machines initially used separate default NAT adapters.

## Investigation

| Check | What I learned |
| --- | --- |
| VirtualBox network settings | Moving both VMs to one shared NAT Network let the client reach the server. |
| `ping` by IPv4 | The domain controller replied. This confirmed IP connectivity and narrowed the remaining problem to domain discovery. |
| `ipconfig` and `nslookup` | I checked the DNS resolver on the client and tested the host and domain names. The client was using a resolver that could not resolve the internal domain. |

## Fix and verification

1. I configured the workstation to use the domain controller for DNS while keeping DHCP for IPv4 addressing.
2. During the network refresh, I used `ipconfig /flushdns` to clear cached lookups, `ipconfig /registerdns` to request DNS registration, and `ipconfig /renew` to renew the client's DHCP lease.
3. I repeated the DNS lookup, [joined Windows 11 to the domain](../screenshots/client-domain-join.png), and signed in as a standard domain user. I ran `whoami` to confirm the domain identity in the active Windows session.

[Microsoft Learn · Active Directory domain join troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/active-directory-domain-join-troubleshooting-guidance)
