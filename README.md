# My SOC Home Lab

I have my CompTIA Security+ and a network systems diploma, but I was new to Splunk. I built this lab to get hands-on practice with the work a junior SOC analyst does.

I set up a Windows virtual machine, ran three safe attacks on it, and found each one in the logs. Then I made a Splunk alert and an incident report for each attack.

![Network diagram](screenshots/network-diagram.png)

## How it works

The virtual machine is the victim. Sysmon and Windows record what happens on it, and Splunk Universal Forwarder sends those logs to Splunk on my main PC. That's where I search and investigate.

**What I used:** VirtualBox, Windows 11, Sysmon, Splunk Enterprise, Splunk Universal Forwarder

## The attacks I ran and caught

| Attack | MITRE ATT&CK | My search | My report |
|---|---|---|---|
| Failed logins, then a success | T1110 | [Search](detections/01-brute-force.spl) | [Report 1](reports/01-incident-report.md) |
| Hidden PowerShell command | T1059.001, T1027.010 | [Search](detections/02-encoded-powershell.spl) | [Report 2](reports/02-incident-report.md) |
| New account made administrator | T1136.001, T1098.007 | [Search](detections/03-new-local-admin.spl) | [Report 3](reports/03-incident-report.md) |

All three alerts fired. The settings for each one are in [detections](detections/README.md).

![Triggered alerts in Splunk](screenshots/triggered-alerts.png)

Some alerts appear more than once. The PowerShell one caught two versions of the attack. The other repeats came from alert settings that I later corrected.

This is what the brute-force alert found when I ran the attack again to test it: 8 failed logins, then a successful one.

![Brute-force alert result](screenshots/brute-force-result.png)

## Problems I ran into

**Sysmon logs weren't showing up in Splunk.** Splunk's own log said "access denied". The easy fix was to make the forwarder an administrator, but that gives it far more access than it needs. I added it to the Event Log Readers group instead.

**One attack gave me three alerts.** I had set the throttle to 60 seconds instead of 60 minutes. It was a small mistake, but it showed me how quickly repeat alerts can pile up.

**A search found nothing, even though the attack was in the logs.** Restoring a snapshot had made Windows reuse an account's security ID (SID), so the search mixed up two accounts. Using the latest creation time fixed it. Now I know that "no results" doesn't always mean nothing happened.

## Keeping it safe

I only attacked my own virtual machine, with its internet turned off. I also took snapshots, so I could always go back to a clean state.

## What this lab can't show

It's a small, quiet lab, and I already knew what I was looking for. A real company network has much more going on, so these alerts would need more tuning. The third alert has also only caught one attack so far.

## How I worked

I built the lab, ran the attacks and investigated them in Splunk myself. I used an AI assistant (Claude) as a guide. It helped me write and test the searches, and it drafted the reports and this page, which I reviewed.
