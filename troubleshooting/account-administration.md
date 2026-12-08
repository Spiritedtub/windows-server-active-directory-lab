# Account administration scenarios

[Back to project overview](../README.md)

## Ticket 1 · Standard user locked out

**Symptom.** A standard domain test account could no longer sign in on the Windows 11 workstation after repeated failed sign-in attempts.

**Investigation.** I triggered the condition under my lab’s domain account lockout policy and checked the account in Active Directory Users and Computers. The [Windows sign-in screen](../screenshots/client-account-lockout.png) shows the account lockout message.

**Resolution.** I unlocked the account, reset its password, and required a password change at the next sign-in.

**Verification.** I returned to the workstation and verified the user could sign in again.

![Windows displays the account lockout message](../screenshots/client-account-lockout.png)

## Ticket 2 · Sign-in denied after account disable

**Symptom.** After I disabled a test account in Active Directory, the [Windows sign-in screen](../screenshots/client-account-disabled.png) reported that the account was disabled.

**Resolution and verification.** I re-enabled the same account and verified successful authentication at the workstation.

![Windows displays the disabled-account message](../screenshots/client-account-disabled.png)

## Ticket 3 · Verify a security group membership change

**Task.** Check whether a new Windows sign-in reflects a change to a user’s test security group membership.

**Test.** I added, removed, and re-added a test user to the test security group. To check the effect on the client, I signed out and back in and used `whoami /groups` to see the group membership in the new session’s access token.

**Takeaway.** If an access check depends on group membership, verify the group in the user’s new session after making the change in Active Directory.

## Ticket 4 · Departmental Group Policy restriction

**Task.** Restrict access to Control Panel for the Finance OU's test users.

**Change.** I created a user-based GPO, configured the Control Panel restriction under User Configuration, and linked the GPO to the Finance OU.

**Verification.** I refreshed Group Policy with `gpupdate /force` on the Windows 11 workstation and verified that the restriction applied in the targeted user's session.

[Microsoft Learn · whoami command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)
