# Report 1: Failed Logins, Then a Successful One

> This was a practice attack. I ran it on purpose, inside my own isolated virtual machine.

| | |
|---|---|
| **When** | 2026-12-27, 13:34 to 13:40 (Eastern) |
| **Severity** | High |
| **Verdict** | True positive: account compromised (simulated) |
| **Affected** | One Windows 11 lab VM, one test account (`decoy`) |
| **MITRE ATT&CK** | T1110 Brute Force |

## Summary

Someone tried to guess the password for the `decoy` account and got it wrong 11 times in under 7 minutes. The tenth wrong guess locked the account. After it was unlocked, there was one more wrong guess, and then a successful login at 13:40:57. A login straight after that many failures suggests the attacker got the password, so I would treat the account as compromised.

## Timeline

| Time | Event ID | What happened |
|---|---|---|
| 13:34:12 to 13:34:41 | 4625 | 8 failed logins, about 4 seconds apart |
| 13:36:58 | 4625 | 9th failed login |
| 13:37:12 | 4625, 4740 | 10th failed login, and the account locked |
| 13:39:50 | 4724 | I reset the password (part of running the lab) |
| 13:40:15 | 4767 | I unlocked the account (part of running the lab) |
| 13:40:42 | 4625 | 11th failed login |
| 13:40:57 | 4624 | **Successful login** |

## What I found

I used the Windows Security log, which I collected in Splunk.

- **The password was wrong each time.** All 11 failures have the code `0xC000006A`, which means the account exists but the password was wrong.
- **They were all network logins.** The 11 failures and the success are all Logon Type 3.
- **They all came from the same place.** The address is `127.0.0.1`, the VM itself, because I ran the attack from inside it. A real attack would normally show a different address.
- **It looks automated.** The first 8 failures are evenly spaced, about 4 seconds apart.

## My verdict

**This is a true positive.** A person who forgot their password doesn't normally fail 8 times at such a steady pace. The successful login also used the same account and came from the same address.

**What I don't know:** I didn't check what the account did after it logged in.

## What I would do next

1. Disable the account and end its active sessions.
2. Reset the password, after checking with the account's owner.
3. Look at everything the account did after 13:40:57.
4. Find the computer the logins came from and check it.
5. Check whether the same address tried other accounts.
6. Turn on multi-factor authentication where possible, and keep the lockout policy.

## My alert

My Splunk alert runs every 5 minutes. It looks for 5 or more failed network logins on one account from one address. If a login then works, it marks it as "Possible break-in".

I tested it the next day by running the attack again. It fired about 4 minutes after the successful login.

At first it fired three times for one attack, because I had set the throttle to 60 seconds instead of 60 minutes. I fixed that.

**What it can miss:** it only covers network logins, and it won't notice slow guessing with fewer than 5 failures in 15 minutes.

## What I learned

The lockout slowed the attack down but didn't stop it, because the account was unlocked while the guessing was still going on. Before unlocking an account, find out why it was locked.
