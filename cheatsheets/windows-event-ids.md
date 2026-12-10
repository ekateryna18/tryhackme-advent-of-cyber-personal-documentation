# Windows Security event IDs

The ones I've come across so far, plus the closely related ones worth knowing. Updated as I go.

## Logons

| ID | Meaning | Why it matters |
| --- | --- | --- |
| **4624** | An account successfully logged on | Who logged in, when, how (Logon Type) and from where. Logged on the machine being accessed |
| 4625 | An account failed to log on | Many in a row = possible brute force or password guessing |

Useful 4625 status codes:

| Code | Meaning |
| --- | --- |
| `0xC0000064` | Username doesn't exist (repeated = possible user enumeration) |
| `0xC000006A` | Wrong password (repeated = possible password guessing) |
| `0xC0000072` | Account disabled |
| `0xC0000234` | Account locked out |

## Account management

| ID | Meaning |
| --- | --- |
| **4720** | A user account was created |
| 4722 | A user account was enabled |
| 4724 | An attempt was made to reset an account's password |
| 4725 | A user account was disabled |
| 4726 | A user account was deleted |
| 4738 | A user account was changed |
| 4740 | A user account was locked out |

## Group membership

| ID | Meaning |
| --- | --- |
| 4732 | A member was added to a security-enabled **local** group (e.g. Administrators) |
| 4733 | A member was removed from a security-enabled local group |
| 4728 | A member was added to a security-enabled **global** group (domain) |

## Correlation tip

The **Logon ID** links events from the same session. The Subject Logon ID of a 4720 can be matched with the 4624 that opened that session, which tells you which logon created the account.

## Sources

- Microsoft Learn – Event 4624: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624
- Microsoft Learn – Event 4625: https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4625
- Microsoft Learn – Event 4720: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4720
- Microsoft Learn – Audit User Account Management (full list): https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/audit-user-account-management
- Microsoft Learn – Audit Security Group Management: https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/audit-security-group-management
