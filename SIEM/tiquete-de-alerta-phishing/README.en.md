[Português](README.md) · **English**

# Phishing alert ticket: investigation with a playbook

> **Context:** Google Cybersecurity Professional Certificate (Sound the Alarm: Detection and Response course)
> **Skills:** SOC alert triage, phishing incident response playbook, email analysis, ticket escalation

## Project description

In this activity, I continued as a level 1 analyst in the SOC of a financial services company. In the previous activity, I confirmed on [VirusTotal](../piramide-da-dor-virustotal/README.en.md) that an email attachment was malicious. Now, I followed the company's phishing playbook to finish the investigation and decide if ticket A-2703 should be closed or escalated.

I also recorded the investigation as entry 3 in my [incident handler's journal](../diario-de-incidentes/README.en.md).

The completed ticket is in [`alert-ticket-phishing-en.pdf`](alert-ticket-phishing-en.pdf).

### Preview

![Page 1](page-1-en.png)

![Page 2](page-2-en.png)

## The alert

| Field | Value |
|---|---|
| Ticket ID | A-2703 |
| Alert | SERVER-MAIL Phishing attempt possible download of malware |
| Severity | Medium |
| Sender | Def Communications `<76tguyhh6tgftrt7tg.su>` `<114.114.114.114>` |
| Recipient | `hr@inergy.com` `<176.157.125.93>` |
| Sent | Wednesday, July 20, 2022, 09:30:14 AM |
| Subject | Re: Infrastructure Egnieer role |
| Attachment | `bfsvc.exe` (hash already confirmed as malicious) |

## How I followed the playbook

| Playbook step | What I did | Result |
|---|---|---|
| 2. Evaluate the alert | I analyzed severity, sender, recipient, subject, body and attachment | Several phishing signs |
| 3.0. Any links or attachments? | I found the attachment `bfsvc.exe`, without opening the file | Yes, there is an attachment |
| 3.1. Is it malicious? | I used the VirusTotal result from the previous activity | Yes, 53 of 70 vendors flag the hash |
| 3.2. Update and escalate | I changed the status to **Escalated** and wrote the comments | Ticket sent to level two |

## Why I escalated the ticket

- **The attachment is malicious.** The hash of `bfsvc.exe` was already confirmed on VirusTotal, and the playbook says to escalate when the attachment is malicious. The medium severity also shows that escalation may be needed.
- **The sender is not trustworthy.** The name "Def Communications" does not match the signature "Clyde West", and the address `76tguyhh6tgftrt7tg.su` looks random. The text has errors like "Egnieer" and "Ingergy".
- **The attachment is not what it says it is.** The email talks about a resume, but the file is an executable (`.exe`). The password came in the email itself, a common trick to get the file past the filters without being scanned.

## What I learned

- The playbook makes the decision clear: with a malicious attachment, the ticket goes to level two, without depending only on my opinion.
- A phishing email can look like a normal job application. HR is an easy target because it receives attachments from strangers all the time.
- I never opened the attachment. I only analyzed the email details and the hash, as the playbook says.
