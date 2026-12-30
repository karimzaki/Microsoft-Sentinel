# How we repaired an alert rule that nobody trusted

> A rule alerted on every contact with a suspicious internet address, even when the contact had already been blocked. This page shows what we changed.

## In plain words

Security companies publish lists of bad internet addresses. A common idea is to compare these lists with your sign-in logs and create an alert for every match.

The problem: attackers try to sign in to every company, all day. Most attempts fail or are blocked. If each failed attempt creates an alert, the team receives alerts that need no action. After some weeks they close them without reading, and then a real one is missed.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| MFA | Multifactor authentication: a second proof besides the password |
| Tor | A network that hides where a user comes from |

</details>

## What was wrong with the rule

| Problem | Example |
|---|---|
| It alerted on **failed** sign-ins | An address from the list tried a wrong password. Nothing happened, but an alert was created. |
| The same event was counted twice | Two parts of the query read the same information |
| The name was misleading | The rule was named after a famous software weakness. The query only compared addresses with a list. |
| The address list was old | An address used by an attacker last year may belong to a normal company today |

## The question that fixed it

We asked: **"What must be true before an analyst needs to act?"**

The answer: the attacker had the **correct password**. This is true in two cases: the sign-in succeeded, or the password was right and only MFA stopped it. Everything else is background noise.

## What we changed

1. The rule now alerts only when the password was correct.
2. The duplicate parts were removed.
3. One large rule became two: one for sign-ins, one for computers. Different people handle them.
4. The new name says what the rule sees, for example *Successful sign-in from an anonymous network*.
5. For Tor and similar networks, we use Microsoft's own risk detection. Microsoft keeps that list up to date.
6. Old addresses moved to a search list. An analyst can use it in an investigation, but it creates no alerts.

The new rules are [anonymous-network-successful-signin](anonymous-network-successful-signin.kql) and [ioc-ip-successful-signin](ioc-ip-successful-signin.kql).

## Block it, or only search for it?

| What you know | Block it? | Search for it in an investigation? |
|---|---|---|
| A file that is confirmed as malware | Yes | Yes |
| A new address or domain that controls malware | Yes | Yes |
| One address from an old report | No | Yes |
| Tor or an anonymous proxy | Yes, with the sign-in risk rule | Yes |

If you block addresses in Defender for Endpoint, give each entry an **end date** and an **owner**. Otherwise, after a few months, it blocks something normal and nobody knows why it was added.

## Your firewall cannot see everything

A firewall in the office can see an office computer that connects **to** Tor. It cannot see an attacker at home who connects **from** Tor directly to Microsoft 365. For the attacker you need Entra ID Protection.

## Framework alignment

| Framework | Mapping |
|---|---|
| Well-Architected Framework | Security SE:06 and SE:10 |
| Cloud Adoption Framework | Manage and Secure |
| Zero Trust | Assume breach |
| Microsoft cloud security benchmark | Logging and Threat Detection (LT), Network Security (NS) |
| ISO/IEC 27001:2022 Annex A | A.5.7, A.8.16 |

## References

- [Risk detections](https://learn.microsoft.com/entra/id-protection/concept-identity-protection-risks)
- [Threat intelligence in Sentinel](https://learn.microsoft.com/azure/sentinel/understand-threat-intelligence)
- [Create indicators](https://learn.microsoft.com/defender-endpoint/indicators-overview)

[Repository home](../README.md)
