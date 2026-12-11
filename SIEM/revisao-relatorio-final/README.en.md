[Português](README.md) · **English**

# Review of a data breach final report

> **Context:** Google Cybersecurity Professional Certificate (Sound the Alarm: Detection and Response course)
> **Skills:** incident lifecycle, final report review, root cause analysis, lessons learned

## Project description

In this activity, I was a newly hired level 1 analyst in the SOC of a mid-sized retail company. At this company, e-commerce accounts for 80% of sales. Before I joined, the company suffered a customer data breach. In my first week, I reviewed the final incident report to understand what happened, when, how the company responded and what it recommends.

I recorded the review as entry 4 in my [incident handler's journal](../diario-de-incidentes/README.en.md).

### Preview

![Incident handler's journal entry 4](../diario-de-incidentes/entry-4-en.png)

## Goal 1: what happened

| Item | Summary |
|---|---|
| Incident type | Data theft followed by extortion |
| Affected data | Personal (PII) and financial data from about 50,000 customers |
| Root cause | A flaw in the e-commerce web application that allowed **forced browsing** |
| How it worked | The attacker changed the order number in the URL of the purchase confirmation page and saw other customers' orders |
| Impact | About $100,000 in direct costs and potential loss of revenue |

The report explains the root cause in the **Investigation** section.

## Goal 2: when it happened

| Date (Pacific Time) | Event |
|---|---|
| 12/22/2022, 3:13 p.m. | An employee receives an email that claims to have stolen customer data and asks for $25,000 in cryptocurrency. The employee thinks it is spam and deletes it |
| 12/28/2022 | The same sender sends a sample of the stolen data and increases the demand to $50,000. The employee notifies the security team |
| 12/28/2022, 7:20 p.m. | Incident date and time recorded in the executive summary |
| 12/28 to 12/31/2022 | The team investigates how the data was stolen and how much was taken |

## Goal 3: response actions

- The security team traveled on-site to investigate.
- The team analyzed the web application access logs. A single source had a very high volume of sequential orders.
- The company worked with the public relations department to tell customers about the breach.
- The company offered free identity protection services to the affected customers.

## Goal 4: recommendations to prevent new cases

| Recommendation | Why it helps |
|---|---|
| Routine vulnerability scans and penetration testing | Find flaws like this before the attacker does |
| URL allowlisting, blocking everything else | Prevent access to unexpected pages |
| Only authenticated users can access content | Each customer only sees their own orders |

Identity protection was a response action for the affected customers, not a measure to prevent new incidents.

## What I learned

- Forced browsing is simple: changing a number in the URL was enough. Access control on every page solves this type of flaw.
- The employee deleted the first email thinking it was spam, and this delayed the response by six days. Training the team to report strange emails makes a difference.
- The logs showed many sequential orders from a single source. A SIEM alert for this pattern could have detected the attack earlier.
- The scenario mentions more than one million users, but the report says about 50,000 records. I followed the report number, which is the official source.
