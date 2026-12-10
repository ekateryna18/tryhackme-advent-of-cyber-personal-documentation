# Investigating suspicious account activity on Windows

A method for when you suspect someone created or misused an account. Based on what I practised on Day 1, with the relevant event IDs from Microsoft's documentation.

## Why it matters

Creating an account is a classic way for an attacker to keep access to a machine without installing anything (MITRE ATT&CK **T1136.001 – Create Account: Local Account**). Logging in with an existing, legitimate account is another (MITRE ATT&CK **T1078 – Valid Accounts**). Both blend in with normal activity, so the logs are often the only way to spot them.

## Steps

### 1. Know what "normal" looks like
List the users and groups on the machine (`net user`, `net localgroup Administrators`). Note who the admins are and which accounts are expected.

### 2. Look for anomalies
In Event Viewer → Security, filter on the relevant IDs:
- **4720**: accounts created
- **4732**: accounts added to a local group (especially Administrators)
- **4624**: successful logons

Things that stand out:
- accounts that are new or that nobody recognises
- activity at **unusual hours** (nights, weekends)
- an account created by someone who doesn't usually do admin work
- a new account added straight to Administrators

### 3. Check the "alibi"
Unusual doesn't mean malicious. Before concluding anything, check whether there's a legitimate explanation: a planned change, an admin working late, an onboarding. In a real SOC that means checking tickets or asking the team. This step avoids raising false positives.

### 4. Correlate events
One event shows *what* happened. Linking several shows *who* did it and *how*:
- In a 4720, the **Subject** is the account that created the new one, and it carries a **Logon ID**.
- Find the **4624** with the same Logon ID: it shows when and how that session started (Logon Type, source address).
- Then check what the new account did next: did it log on (4624)? Was it added to a group (4732)?

This builds a **timeline**: logon → account creation → group change → use of the new account.

### 5. Conclude and report
Summarise who did what, when, and the evidence (event IDs, timestamps, Logon IDs). If it's malicious, the usual next steps are to disable the account, investigate the session that created it, and check for other persistence.

## Sources

- Microsoft Learn – Event 4720: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4720
- Microsoft Learn – Event 4624: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624
- Microsoft Learn – Event 4732: https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4732
- MITRE ATT&CK – T1136.001 Create Account: Local Account: https://attack.mitre.org/techniques/T1136/001/
- MITRE ATT&CK – T1078 Valid Accounts: https://attack.mitre.org/techniques/T1078/
