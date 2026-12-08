# Windows Server Active Directory Home Lab

I deployed a Windows Server 2022 domain controller and a Windows 11 workstation in VirtualBox. I set up the network and Active Directory, diagnosed why the client could not find the domain, and used the joined workstation to run simulated Tier 1 support tickets.

**[Read the redacted lab walkthrough (PDF)](docs/Home_Lab_Redacted.pdf)** · Nine pages with 18 screenshots covering VirtualBox setup, Windows Server installation, Active Directory deployment, Windows 11 domain join, DNS troubleshooting, and simulated help desk tickets.

## 1. Deploy Windows Server and Active Directory

- Created the server VM and mounted the Windows Server 2022 ISO. When the installer failed to boot, I rebuilt the VM, adjusted the VirtualBox settings manually, and reattached the ISO. I then completed the Windows Server installation.
- Configured static IPv4 on the server and reviewed its subnet mask, gateway, and DNS settings.
- Installed AD DS and DNS, created a new forest and domain, and verified that the domain controller promotion completed after restarting.
- Created [organizational units](screenshots/active-directory-ou-structure.png), standard test users, and security groups. I practiced moving users between OUs and updating group membership.

## 2. Configure and join the Windows 11 workstation

I installed Windows 11 in a separate VM. I moved both VMs to a shared VirtualBox NAT Network and confirmed that the workstation could reach the server by IPv4. The domain join still failed because the workstation's DNS resolver could not find the internal domain. I used `ping`, `ipconfig`, and `nslookup` to isolate the issue, then pointed the workstation's DNS to the domain controller and kept its IPv4 address on DHCP.

I repeated the DNS lookup, joined Windows 11 to the domain, and checked a domain-user sign-in with `whoami`. [See the full DNS troubleshooting sequence](troubleshooting/domain-join-dns.md).

![Windows confirms that the workstation joined the domain](screenshots/client-domain-join.png)

## 3. Run simulated help desk tickets

| Scenario | What I changed and verified |
| --- | --- |
| Account lockout and password reset | Reproduced the lockout, checked the account in Active Directory, unlocked it, reset the password, and required a change at next sign-in. Verified that the user could sign in again. |
| Disabled account | Confirmed that disabling a test account blocked sign-in. Re-enabled it and verified successful authentication on the workstation. |
| Group membership | Added, removed, and re-added a test user to a security group. Used `whoami /groups` after a fresh sign-in to verify membership in the new session. |
| Departmental Group Policy | Linked a user-based Control Panel restriction to the Finance OU. Ran `gpupdate /force` and checked that the restriction applied to the test user. |

[See the support tickets, verification steps, and screenshots](troubleshooting/account-administration.md).
