# Report 2: Hidden PowerShell Command

> This was a practice attack. I ran it on purpose, inside my own isolated virtual machine.

| | |
|---|---|
| **When** | 2026-12-28, 11:59 (Eastern) |
| **Severity** | Medium |
| **Verdict** | True positive: disguised discovery commands (simulated) |
| **Affected** | One Windows 11 lab VM |
| **MITRE ATT&CK** | T1059.001 PowerShell, T1027.010 Command Obfuscation |

## Summary

PowerShell was started with a command hidden in Base64, which is a simple way to disguise text. The PowerShell log showed me what it really ran: three commands that list the current account, the computer name and the user accounts. They didn't change anything, but attackers often look up this information soon after getting in. In a real case, it could be an early sign of a break-in.

## Timeline

| Time | Event | What happened |
|---|---|---|
| 11:59:58 | Sysmon 1 | PowerShell started with `-NOP -EP BYPASS -ENC` and a Base64 command |
| About 11:59:58 | PowerShell 4104 | The log recorded the real command: `whoami; hostname; net user` |

## What I found

I used two logs, Sysmon and PowerShell script block logging, both collected in Splunk.

- **How it was hidden:** `-ENC` tells PowerShell to run a Base64 command. Base64 isn't encryption, so anyone can decode it.
- **The other options:** `-NOP` skips the user's PowerShell profile, and `-EP BYPASS` ignores the script-blocking policy for that run. Both have normal uses, but attackers often use them too.
- **What it really ran:** `whoami` shows the current account, `hostname` shows the computer name, and `net user` lists the local accounts.
- **Both logs agree:** the times match, and decoding the Base64 text from Sysmon gives the same command that the PowerShell log recorded.

## My verdict

**This is a true positive.** These are simple commands, and there was no need to hide them. Together with `-NOP` and `-EP BYPASS`, it looks like someone was trying not to be noticed. I chose Medium because the commands only read information, and I saw no sign of damage in the events I looked at.

**What I don't know:** Sysmon didn't record which program started PowerShell. In a real case that would matter a lot, because it can show how the attacker got in.

## What I would do next

1. Ask the account's owner and IT whether they approved this. If not, isolate the computer from the network.
2. Use other logs from the same time to find out what started PowerShell.
3. Look at what the account did before and after 11:59:58.
4. Search other computers for the same command.
5. Keep script block logging on, and limit PowerShell to the people who need it.

## My alert

My Splunk alert runs every 5 minutes. It looks for PowerShell started with any short or long form of the encoded command option, followed by text that looks like Base64.

It caught the original attack. Then I tried a different version, using `-e` instead of `-ENC`, and it caught that about 2 minutes later. I also searched the last 7 days of lab logs and found no false alarms, but a small lab is much quieter than a company network.

**What it can miss:** scripts that are hidden in other ways. It could also flag real admin tools that use encoded commands, so it would need tuning in a company.

## What I learned

My first search only looked for `-enc`, but PowerShell also accepts shorter forms like `-e`. An attacker could have avoided my search by leaving out two letters. A detection needs to cover the different ways an attack can be written, not just the one I happened to see.
