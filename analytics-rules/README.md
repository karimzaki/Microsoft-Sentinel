# Rule engineering

> How to write alert rules that the security team can trust.

## In plain words

Microsoft Sentinel collects logs and runs rules. When a rule finds something, it creates an alert for the security team. A bad rule creates hundreds of alerts, and the team stops reading them. This page has four rules, a real example of a rule that produced far too many alerts, and a checklist for writing better ones.

<img src="../visuals/05-noisy-rule.png" alt="One event can create up to 168 alerts" width="560">

## Rules

| Rule | Severity | Runs | Design record |
|---|---|---|---|
| [anonymous-network-successful-signin](anonymous-network-successful-signin.kql) | Medium | Hourly | [record](anonymous-network-successful-signin.yaml) |
| [ioc-ip-successful-signin](ioc-ip-successful-signin.kql) | High | Hourly | [record](ioc-ip-successful-signin.yaml) |
| [log-source-went-silent](log-source-went-silent.kql) | High | Hourly | [record](log-source-went-silent.yaml) |
| [case-task-assigned](case-task-assigned.kql) | Informational | 5 minutes | [record](case-task-assigned.yaml) |

Failed-logon and remote access tool detections live in [isoc](https://github.com/karimzaki/isoc) beside their runbooks.

## Case: the brute force rule that attacked the SOC

A custom rule created far more incidents than attacks. Three causes were found, and none was the attacker.

| Cause | Effect | Fix |
|---|---|---|
| The same alert already arrived through the Defender connector | Every event counted twice | Disable the custom copy, or alert only on what the connector lacks |
| Seven-day lookback with a one-hour frequency | One event could alert up to 168 times | Limit to new records with `ingestion_time()` |
| `DisplayName` mapped as the entity | Incidents did not group | Parse the entity and map a strong identifier |

## Wizard traps

| Trap | Do this |
|---|---|
| Custom details need simple types | Convert arrays with `strcat_array()` |
| A count reused under the same name fails validation | Name the number `AlertCountNum`, then create `AlertCount` as text |
| Account mapped to a friendly name | Use FullName, or Name with UPNSuffix; use Host > HostName and IP > Address |
| Alert title | Use at most three dynamic values: `{{UserPrincipalName}}` |
| `bin()` on time in the output | Splits one attack into many alerts; summarize by entity instead |
| Product name override | Leave it alone; it breaks filtering and grouping |

Limits worth knowing: 10 entity mappings per rule, 500 entities per alert, 20 custom details.

## Review checklist

1. What decision will the analyst make with this alert?
2. Does another product already raise it?
3. Do frequency, period and `ingestion_time()` agree?
4. Has it been tested with one true example and one false example?
5. Who owns it, and when is the next review?
6. If the table moves to a cheaper tier, does the rule still run?

## Framework alignment

| Framework | Mapping |
|---|---|
| Well-Architected Framework | Security SE:10; Operational Excellence; Performance Efficiency |
| Cloud Adoption Framework | Manage and Secure |
| Zero Trust | Assume breach |
| Microsoft cloud security benchmark | Logging and Threat Detection (LT), Incident Response (IR) |
| ISO/IEC 27001:2022 Annex A | A.8.15, A.8.16 |

## References

- [Scheduled rules](https://learn.microsoft.com/azure/sentinel/scheduled-rules-overview)
- [Map entities](https://learn.microsoft.com/azure/sentinel/map-data-fields-to-entities)
- [Service limits](https://learn.microsoft.com/azure/sentinel/sentinel-service-limits)
- [Handle ingestion delay](https://learn.microsoft.com/azure/sentinel/ingestion-delay)

[Repository home](../README.md)
