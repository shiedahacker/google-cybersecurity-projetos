[Português](README.md) · **English**

# Analysis of a malicious hash on VirusTotal with the Pyramid of Pain

> **Context:** Google Cybersecurity Professional Certificate (Sound the Alarm: Detection and Response course)
> **Skills:** VirusTotal, indicators of compromise (IoCs), Pyramid of Pain, MITRE ATT&CK, SOC alert triage

## Project description

In this activity, I was a level 1 analyst in the SOC of a financial services company. An alert showed that an employee received a password-protected spreadsheet by email, with the password in the email itself. When the employee opened the file, malware ran on the computer.

I received the SHA256 hash of the file and used VirusTotal to decide if it was malicious and to find other indicators of compromise (IoCs). Then, I organized these IoCs in the Pyramid of Pain.

The completed activity is in [`pyramid-of-pain-virustotal-en.pdf`](pyramid-of-pain-virustotal-en.pdf). I also recorded the investigation as entry 2 in my [incident handler's journal](../diario-de-incidentes/README.en.md).

## Alert timeline

| Time | Event |
|---|---|
| 1:11 p.m. | The employee receives an email with an attachment |
| 1:13 p.m. | The employee downloads and opens the file using the password from the email |
| 1:15 p.m. | Several unauthorized executable files are created on the computer |
| 1:20 p.m. | The IDS detects the executables and sends an alert to the SOC |

**SHA256 hash:** `54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b`

## Is the file malicious?

Yes. I checked VirusTotal on December 10, 2026, and the numbers can change over time.

| Sign | What I found |
|---|---|
| Vendors | 53 of 70 flagged the file as malicious |
| Community score | -295 |
| Most common label | trojan.flagpro/fragtor (trojan and backdoor) |
| Sandboxes | 4 sandboxes classified the file as malware |

The three signs the course asks to check (vendor ratio, community score and security vendors' analysis) point in the same direction.

## IoCs in the Pyramid of Pain

![Completed Pyramid of Pain](pyramid-of-pain-en.png)

| Pyramid level | IoC | Where I found it |
|---|---|---|
| Hash values | MD5 `287d612e29b71c90aa54947313810a25` | Details tab |
| IP addresses | `207.148.109.242` | Behavior tab, in the IPs resolved for org.misecure.com |
| Domain names | `org.misecure.com` (12 of 92 vendors flag it) | Relations and Behavior tabs |
| Network/host artifacts | `GET http://org.misecure.com/index.html` request | Behavior tab, in HTTP Requests |
| Tools | Internet Explorer automated via COM (`iexplore.exe -Embedding`) | Behavior tab and code summary |
| TTPs | T1071 Application Layer Protocol (C2 over HTTP) and T1056 Input Capture | Behavior tab, in the MITRE ATT&CK matrix |

**Note about the IP:** only 1 of 92 vendors flags 207.148.109.242 as malicious, and the domain resolves to many other IPs. Because of this, the domain and the hash are more reliable indicators than this IP.

## What I learned

- The bottom of the pyramid has IoCs that are easy to change, like hashes and IPs. The top has TTPs, which take more work for the attacker to change. Blocking only the hash does not help much.
- VirusTotal shows many legitimate domains and IPs, like Google and Microsoft ones. I used the detections column to separate what is suspicious.
- The password in the email itself is a trick to get the encrypted file past the email filter without being scanned.
- No single tool solves everything. VirusTotal is a good starting point, but I would confirm these IoCs with other sources before blocking everything.
