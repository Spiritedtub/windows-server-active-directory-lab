# Windows Server Active Directory Home Lab

I built a small Windows domain in VirtualBox with two VMs: a Windows Server 2022 domain controller running Active Directory Domain Services (AD DS) and DNS, and a Windows 11 workstation.

**[Read the redacted lab walkthrough (PDF)](docs/Home_Lab_Redacted.pdf)** · Three pages covering the lab setup, DNS fix, and account support tests, with four screenshots.

## Troubleshooting a domain join

The workstation could reach the domain controller by IP, but it could not locate the domain. I used `ping`, `ipconfig`, and `nslookup` to trace the issue to the workstation’s DNS settings. I pointed the client to the domain controller for DNS, verified that the domain resolved, joined the workstation, and confirmed a domain-user sign-in with `whoami`.

[See the DNS troubleshooting walkthrough](troubleshooting/domain-join-dns.md).

![Windows confirms that the workstation joined the domain](screenshots/client-domain-join.png)

## Active Directory and Group Policy

- Created [organizational units](screenshots/active-directory-ou-structure.png), test users, and security groups in Active Directory.
- Tested a Group Policy setting that restricted Control Panel access for users in a test department. Refreshed policy and checked the result from the user’s Windows session.
- Tested account lockout and recovery, password reset, and account disable and re-enable. Verified the sign-in behavior from the workstation.
- Changed a test user’s security group membership and ran `whoami /groups` after a fresh sign-in to check the Windows session’s group membership.

[See the account administration walkthrough](troubleshooting/account-administration.md).
