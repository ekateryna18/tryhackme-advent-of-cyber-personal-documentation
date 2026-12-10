# Day 1 – Windows accounts and Security logs

**Topic:** Windows users and groups, Event Viewer, Security event IDs
**Tools:** Local Users and Groups, Event Viewer

## What it was about

Getting comfortable with how Windows manages accounts (users, groups, account properties) and how account activity shows up in the Security log. The exercise was a small investigation: something suspicious happened with accounts on a machine, and the goal was to figure out who was behind it using only the logs.

## What I learned

- How to look at users, groups and account properties on a Windows machine
- How to navigate Event Viewer and filter the Security log by event ID
- Two event IDs that matter a lot for account investigations:
  - **4720** – a user account was created
  - **4624** – an account successfully logged on
- An event alone rarely tells the whole story. The interesting part is **correlating** events with each other.

## How I approached it

1. Listed the accounts and groups to know what "normal" looks like on the machine.
2. Looked for anything unusual: recently created accounts, activity at odd hours.
3. Checked whether there was a legitimate reason for each action (the "alibi" step). Not everything unusual is malicious.
4. Correlated account creation events (4720) with successful logon events (4624) to link the creation of an account back to the person who was logged in and performed it.

The full method is in [methodology/investigating-suspicious-accounts.md](../methodology/investigating-suspicious-accounts.md).

## SOC perspective

- Account creation is a known persistence technique (MITRE ATT&CK **T1136.001 – Create Account: Local Account**). Attackers create an account so they can come back later without needing malware.
- Every 4720 event is worth a look, especially outside working hours, or when the account is created by someone who doesn't normally do admin tasks.
- A good next check after a 4720 is whether the new account was added to a privileged group (event **4732**, e.g. local Administrators).
- Each event has a **Logon ID** field. It's what lets you connect an action (like creating an account) to the logon session that performed it.

## Related notes

- [concepts/windows-users-and-groups.md](../concepts/windows-users-and-groups.md)
- [concepts/windows-event-logs.md](../concepts/windows-event-logs.md)
- [cheatsheets/windows-event-ids.md](../cheatsheets/windows-event-ids.md)
- [methodology/investigating-suspicious-accounts.md](../methodology/investigating-suspicious-accounts.md)
