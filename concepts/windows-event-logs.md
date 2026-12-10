# Windows event logs

## What they are

Windows records what happens on the system as **events**. Each event has an **Event ID** (a number for the type of event), a timestamp, the computer, and details about who did what.

The main logs, under *Windows Logs* in Event Viewer:

- **Security**: logons, account changes, permission use. This is the one that matters most for investigations.
- **System**: events from Windows components and services.
- **Application**: events from installed applications.

What ends up in the Security log depends on the **audit policy**. For example, account creation is only logged if "Audit User Account Management" is enabled.

## Event Viewer

- Open it with `eventvwr.msc`
- Windows Logs → Security
- **Filter Current Log…** → type one or several Event IDs (e.g. `4720,4624`) to keep only what matters
- Each event has a *General* tab (readable text) and a *Details* tab (XML, with the exact field names)

## Fields that help an investigation

- **Subject**: the account that *performed* the action
- **New Account / Target / New Logon**: the account the action was *done to*, or the session that was created
- **Logon ID**: an identifier for a logon session. The same Logon ID shows up in every event caused by that session, so it's the key to linking events together. For example, the Subject Logon ID in a 4720 (account created) can be matched with a 4624 (logon) to find the session that created the account.
- **Logon Type** (in 4624/4625): *how* the logon happened. For example, 2 = at the keyboard, 3 = from the network, 10 = Remote Desktop.

## Logon types (4624 / 4625)

| Type | Name | Meaning |
| --- | --- | --- |
| 2 | Interactive | Logged on at the machine itself |
| 3 | Network | Accessed from the network (e.g. a shared folder) |
| 4 | Batch | Scheduled task |
| 5 | Service | Started by a service |
| 7 | Unlock | Workstation unlocked |
| 10 | RemoteInteractive | Remote Desktop (RDP) |
| 11 | CachedInteractive | Logon with cached credentials (domain controller not contacted) |

## Sources

- Microsoft Learn – Event 4624: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624
- Microsoft Learn – Event 4720: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4720
- Microsoft Learn – Audit User Account Management: https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/audit-user-account-management
