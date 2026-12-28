# Report 3: New Account Made Administrator

> This was a practice attack. I ran it on purpose, inside my own isolated virtual machine.

| | |
|---|---|
| **When** | 2026-12-28, 13:37 to 13:38 (Eastern) |
| **Severity** | High |
| **Verdict** | True positive: unauthorized administrator account (simulated) |
| **Affected** | One Windows 11 lab VM |
| **MITRE ATT&CK** | T1136.001 Create Account: Local Account, T1098.007 Additional Local or Domain Groups |

## Summary

A new account called `svcbackup` was created on the lab VM, and about 50 seconds later it was made an administrator. Attackers do this so they can get back in, even if the password they first stole is changed. The name looks like a normal backup account, so it's easy to overlook. In a real case, I would treat the computer as compromised until someone confirms that the account was approved.

## Timeline

| Time | Event ID | What happened |
|---|---|---|
| 13:37:21 | 4720 | Account `svcbackup` created |
| 13:37:21 | 4722, 4724, 4738 | Account enabled, password set and details changed, as part of creating it |
| 13:37:21 | 4728, 4732 | Account added to the default groups, as part of creating it |
| 13:38:11 | 4732 | **Account added to Administrators** |

## What I found

I used the Windows Security log, which I collected in Splunk.

- **A new account was created.** Event 4720 shows its name and its security ID (SID), a number Windows uses to identify an account.
- **An account was made an administrator.** Event 4732 shows a member being added to the Administrators group.
- **It was the same account.** Event 4732 didn't show the name, only the SID. That SID matches the one in event 4720, so both events are about `svcbackup`.
- **One account did both.** The same existing administrator account made both changes, in the same login session.

## My verdict

**This is a true positive.** Creating an account can be normal IT work. This one became an administrator within a minute, had a name that blends in, and had no approved request behind it. I chose High because an administrator can control the whole computer.

**What I don't know:** I didn't check whether anyone logged in with the new account.

## What I would do next

1. Ask IT whether the account was approved. If not, disable it straight away, but don't delete it yet, because it's evidence.
2. Isolate the computer from the network.
3. Reset the password of the administrator account that created it, because that account may be compromised too.
4. Look for any logins or activity by the new account.
5. Check other computers for the same account name and for other new administrators.
6. Limit who can create administrators, and review the Administrators group regularly.

## My alert

My Splunk alert runs every 5 minutes. It looks for an account that is created and then added to Administrators within an hour. It uses the SID to link the two events.

I saved the alert a few minutes after the attack, and it caught the attack on its first check. I haven't tested it with a second attack yet. I also searched the last 7 days of lab logs and found no false alarms.

My first version could only alert once for everything, so one alert would have hidden any other new administrator for 2 hours. I changed it to alert for each account. After that, it alerted once and stayed quiet on the next two checks.

**What it can miss:** an older account that is made an administrator, or a new account that is made one more than an hour later. IT staff also create administrators, so each alert has to be checked against approved work.

## What I learned

The first version of this search found nothing, even though the attack was in the logs. Restoring a VM snapshot had made Windows reuse a SID, so the search mixed up two different accounts. Using the latest creation time fixed it. A search that finds nothing doesn't prove that nothing happened, so it's important to test it against an attack you know is there.
