# Active Directory Lab: L1 IT Support Practice

This folder documents my practice with Active Directory (AD) user, group, and OU management, plus a basic Group Policy (GPO) and account lockout setup. I completed the work in the Server Academy AD lab (domain `ad.serveracademy.com`, domain controller `SADC01`) and in a Windows Server environment for the GPO exercises.

These are lab exercises, not live support tickets. Each screenshot shows the decision point for a task, and each section describes the steps and the result.

**Credit:** Lab completed on Server Academy (https://www.serveracademy.com). Server Academy confirmed by email that I may share lab screenshots and my own write-ups on LinkedIn and GitHub, without private details.

## Skills practised

- Resetting passwords and unlocking accounts
- Disabling, enabling, and deleting user accounts
- Creating users and setting job titles
- Creating security groups and managing membership
- Creating OUs and protecting them from accidental deletion
- Moving users and computers between OUs
- Creating, linking, and verifying a Group Policy Object
- Configuring an account lockout policy

## 1. Password reset

- Opened Emily Davis's account, used the Reset Password dialog, and ticked "User must change password at next logon".

**Screenshot:** [01-password-reset.png](01-password-reset.png) 

**Lesson:** A reset with a forced change at next logon means the user sets their own password, so the technician never needs to know it.

## 2. Account unlock

- Opened James Wilson's account. The account showed as locked out on the domain controller, so I ticked "Unlock account".

**Screenshot:** [02-account-unlock.png](02-account-unlock.png)

**Lesson:** Check the lockout status before changing anything. A locked account needs an unlock, not a password reset.

## 3. Disable an account

- Opened Kevin Martinez's account and recorded the reason in the Description field: "disabled per HR tickets 4521".

**Screenshot:** [03-disable-account.png](03-disable-account.png)

**Lesson:** The description records why the account was disabled, so the next technician has the context.

## 4. Create a user

- Created Carlos Rivera in the Sales OU with logon name `crivera`.
- Set the job title on the Organization tab to "Sales Representative".

**Screenshot:** [04-create-user.png](04-create-user.png)

**Lesson:** The OU a user is created in determines which policies apply, so choose it carefully.

## 5. Delete an old account

- Found Brian Lee's account in the Disabled Users OU. He had left the company, and the account had been disabled for months.
- Chose Delete and confirmed the prompt.

**Screenshot:** [05-delete-user.png](05-delete-user.png)

**Lesson:** Remove accounts according to the organisation's account-retention and access-management procedures. Unused accounts can be reused by an attacker, so they shouldn't stay active indefinitely.

## 6. Enable an account

- Right-clicked Sarah Thompson's disabled account in the Marketing OU and chose Enable Account.
- Confirmed that the object was enabled.

**Screenshot:** [06-enable-account.png](06-enable-account.png)

**Lesson:** Check the OU as well as the account state. The account needs to be in the right department as well as enabled.

## 7. Security group

- Created a global security group named "Marketing Team" in the Server Academy Groups OU.
- Added Asha Patel and Emily Davis as members.

**Screenshot:** [07-security-group.png](07-security-group.png)

**Lesson:** Use groups rather than individual permissions, so access can be changed for a whole team at once.

## 8. Move a computer

- Moved WS-SALES-07 from its default location into the Workstations OU.

**Screenshot:** [08-move-computer.png](08-move-computer.png)

**Lesson:** Computers belong in the OU that matches their use, so the right policies apply.

## 9. Protected OU

- Created the Interns OU under Server Academy, with "Protect container from accidental deletion" enabled.

**Screenshot:** [09-ou-protection.png](09-ou-protection.png)

**Lesson:** Protection stops the OU from being deleted by mistake. The setting has to be cleared before the OU can be removed.

## 10. Group Policy Object (GPO) link

- Created a GPO named RemoveRunMenu and set "Remove Run menu from Start Menu" to Enabled.
- Linked the GPO to the Server Academy OU. The link shows Link Enabled: Yes.

**Screenshot:** [10-gpo-link.png](10-gpo-link.png)

**Lesson:** A GPO has to be created, configured, and linked before it does anything. A GPO must be linked to an appropriate site, domain, or OU for its settings to apply.

## 11. Account lockout policy

- Opened the AccountLockoutPolicy GPO and set the account lockout threshold to 5 invalid logon attempts.
- Windows suggested values for the related settings, and I accepted them:
  - Account lockout duration: 10 minutes
  - Reset account lockout counter after: 10 minutes
  - Allow Administrator account lockout: Enabled

**Screenshot:** [11-account-lockout-policy.png](11-account-lockout-policy.png)

**Lesson:** A lockout threshold limits password guessing. Changing one setting can change the values that depend on it, so review the whole policy.

## 12. GPO verification

- Ran `gpupdate /force` on the server. It completed successfully.
- Ran `gpresult /r` to check the Group Policy results.

**Screenshot:** [12-gpo-verification.png](12-gpo-verification.png)

**Lesson:** Running a policy update and checking results is how you confirm a change has reached the system.

**Troubleshooting note:** My first attempt used `findstr`, which wasn't recognised in my PowerShell command. I corrected the command using `Select-String` and located the AccountLockoutPolicy entry.

## 13. Group membership check

- Opened the Marketing Team group's Members tab and confirmed that Asha Patel and Emily Davis are listed.

**Screenshot:** [13-group-members.png](13-group-members.png)

**Lesson:** Verify membership after a change, so you know the group contains the people you intended.

## Files

| File | Section |
|---|---|
| `01-password-reset.png` | Password reset |
| `02-account-unlock.png` | Account unlock |
| `03-disable-account.png` | Disable account |
| `04-create-user.png` | Create user |
| `05-delete-user.png` | Delete user |
| `06-enable-account.png` | Enable account |
| `07-security-group.png` | Security group |
| `08-move-computer.png` | Move computer |
| `09-ou-protection.png` | Protected OU |
| `10-gpo-link.png` | GPO link |
| `11-account-lockout-policy.png` | Lockout policy |
| `12-gpo-verification.png` | GPO verification |
| `13-group-members.png` | Group membership |

## Notes

• Screenshots are original files, shown at a fixed width.
• No MAC addresses or personal file paths appear in the images.
