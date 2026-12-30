# Tuning story: Tor and IOC rules

> A blocked attempt is a statistic. An accepted password is an incident.

## Before

One rule joined Tor lists, IOC lists and several log tables. It alerted on every contact, including failed sign-ins and blocked connections. Analysts closed it by habit.

## What changed

| Change | Reason |
|---|---|
| Kept only sign-ins that succeeded or stopped at MFA | Those show a working password |
| Removed duplicate and retired table branches | Two branches described the same event |
| Split one rule into sign-in and endpoint questions | Different owner, different response |
| Renamed it to the observed behavior | The title now tells the analyst what to check |
| Replaced imported Tor lists with the risk detection | Exit addresses change faster than a list |
| Moved stale indicators to a watchlist for hunting | Old addresses belong to someone else now |

## What I block and what I hunt

| Signal | Block | Hunt |
|---|---|---|
| Confirmed malicious file hash | Yes | Yes |
| Fresh command and control domain | Yes | Yes |
| Single IP address from an old report | No | Yes |
| Country | Conditional Access noise filter | Yes |
| Tor and anonymous proxy | Sign-in risk policy | Yes |

If you add IP indicators to Defender for Endpoint, give every indicator an expiry date and an owner. The noise from old indicators appears months later, when nobody remembers why they were added.

## Network view and identity view are different

A network gateway can see a company device going **to** Tor. It does not see an attacker coming **from** Tor to your tenant. Use Entra ID Protection for the second, and Defender for Endpoint for Tor processes on devices.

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
