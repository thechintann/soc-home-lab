# My Splunk alerts

Each alert runs every 5 minutes and shows up in Splunk under Triggered Alerts.

| Alert | What it looks for | Time range | Severity | Repeats blocked for |
|---|---|---|---|---|
| [Brute force](01-brute-force.spl) | 5 or more failed network logins on one account from one address, and whether a login then worked | Last 15 minutes | High | 60 minutes, for the same account and verdict |
| [Encoded PowerShell](02-encoded-powershell.spl) | PowerShell started with a Base64 command | Last 15 minutes | Medium | 60 minutes, for the same computer and command |
| [New administrator](03-new-local-admin.spl) | An account created and then made an administrator within an hour | Last 60 minutes | High | 120 minutes, for the same new account |

The searches use the index and log names from my lab, so they may need small changes to work somewhere else.
