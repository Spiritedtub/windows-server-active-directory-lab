# DNS troubleshooting case study

[Back to project overview](../README.md)

## Problem

The Windows 11 workstation could not locate the Active Directory domain during the join.

## Investigation

| Check | What I learned |
| --- | --- |
| VirtualBox network settings | The VMs started on separate default NAT adapters. Moving both to the same VirtualBox NAT Network let the client reach the server. |
| `ping` | The domain controller was reachable by IP, so I checked name resolution next. |
| `ipconfig` and `nslookup` | The client was using a DNS resolver that could not resolve the lab’s Active Directory domain. |

## Fix and verification

1. I configured the workstation to use the domain controller for DNS and kept DHCP for its IP address.
2. I cleared the DNS cache with `ipconfig /flushdns` and checked the domain lookup again with `nslookup`.
3. I [joined the workstation to the domain](../screenshots/client-domain-join.png), signed in as a test domain user, and ran `whoami` to verify the session.

[Microsoft Learn · Active Directory domain join troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/active-directory-domain-join-troubleshooting-guidance)
