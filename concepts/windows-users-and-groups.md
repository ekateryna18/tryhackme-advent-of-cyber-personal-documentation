# Windows users and groups

## Accounts

A user account is an identity on the system. Windows doesn't really rely on the name internally: every account has a unique **SID** (Security Identifier). Permissions and logs are tied to the SID, and the name is just what's displayed.

Two kinds of accounts:

- **Local accounts**: stored on the machine itself, and only valid on that machine.
- **Domain accounts**: stored in Active Directory, and usable on any machine in the domain.

Windows also has built-in local accounts, for example **Administrator** and **Guest** (Guest is disabled by default).

## Groups

Instead of giving permissions to each user one by one, Windows gives them to **groups**, and users inherit the rights of the groups they belong to. Some important local groups:

- **Administrators**: full control of the machine
- **Users**: standard, limited rights
- **Remote Desktop Users**: allowed to connect through RDP

Group membership is a big deal in security. Adding an account to Administrators gives it full control of the machine, which is why that change is logged (event 4732) and closely monitored.

## Account properties worth checking

When looking at an account, the useful properties are: whether it's enabled or disabled, when the password was last set, whether the password expires, and which groups the account belongs to.

## Where to look

- **GUI:** `lusrmgr.msc` (Local Users and Groups), or Computer Management → Local Users and Groups
- **Command line:**

```powershell
net user                 # list local users
net user <name>          # details of one account (groups, last logon, password info)
net localgroup           # list local groups
net localgroup Administrators   # members of a group

Get-LocalUser            # PowerShell equivalent
Get-LocalGroupMember Administrators
```

## Sources

- Microsoft Learn – Local accounts: https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/local-accounts
- Microsoft Learn – Security identifiers: https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/security-identifiers
- Microsoft Learn – `net user`: https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc771865(v=ws.11)
- Microsoft Learn – `Get-LocalUser`: https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localuser
- Microsoft Learn – Event 4732: https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4732
