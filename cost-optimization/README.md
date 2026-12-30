# Cost optimization without blind spots

Sentinel charges for the data it receives. The quick way to save money is to move large logs to cheaper storage. The danger is that alert rules cannot read some cheaper storage, so an alert can stop working without any error. This guide shows how to find the expensive data, check what depends on it, and reduce it safely.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| NTLM | Old Windows sign-in method that attackers can misuse |
| Kerberos | The newer and preferred Windows sign-in method |
| Data lake | Cheaper storage in Sentinel. Alert rules cannot use it |
| Analytics tier | The normal Sentinel storage that alert rules can use |

</details>

## Order of work

| Step | Action | Tool |
|---|---|---|
| 1 | Rank tables by billable volume | [ingestion-by-table](../hunting-queries/ingestion-by-table.kql) |
| 2 | Rank event IDs inside the largest Windows table | [windows-events-by-id](../hunting-queries/windows-events-by-id.kql) |
| 3 | List every rule, workbook, playbook and hunt that uses the table | Export of rules, text search |
| 4 | Choose: filter, change tier, shorten retention or keep | Decision table below |
| 5 | Change one table, wait a week, compare detection and volume | [windows-event-flow](../hunting-queries/windows-event-flow.kql) |

## Decision table

| Table behavior | Choice |
|---|---|
| Drives scheduled rules or custom detections | Keep in the analytics tier; filter it |
| High volume, used only in investigations | Data lake tier |
| Same data already in Defender advanced hunting | Do not ingest a second copy unless a rule or retention needs it |
| Contractual retention only | Extend total retention, not analytics retention |

**Analytics rules and custom detections cannot run on data that is only in the data lake tier.** The Basic plan does not support scheduled rules either. Moving `SecurityEvent` or non-interactive sign-ins to save money can switch off detection without an error.

## Filter Windows events at the source

Collect what your rules use. This starter set is for domain controllers, in [dcr-domain-controller-xpath.json](dcr-domain-controller-xpath.json).

| Group | Event IDs |
|---|---|
| Logon | 4624, 4625, 4648, 4672 |
| Kerberos and NTLM | 4768, 4769, 4771, 4776 |
| Account and group change | 4720, 4722, 4724, 4726, 4728, 4732, 4738, 4740, 4756 |
| Tampering and persistence | 1102, 4697, 4698, 4719 |

### Filter noisy events, do not drop them

Some events are noisy and still useful. Event 4662 (directory object access) is a good example: most of it is normal traffic, but a small part can show an attempt to copy password data from a domain controller (DCSync).

Keep that small part. Collect 4662 only when it contains the directory replication rights, and let Defender for Identity watch the same attack where its sensor is installed. The same idea works for any noisy event: find the part that a rule needs, and filter out the rest.

### Check predefined sets

In the published list (December 2026), the *Common* set has no 4698, 4769 or 4776, which this starter set needs. It does include 4662. Compare your rules with the list before you select a set.

## Framework alignment

| Framework | Mapping |
|---|---|
| Well-Architected Framework | Cost Optimization; Security SE:10; Performance Efficiency |
| Cloud Adoption Framework | Govern and Manage |
| Zero Trust | Assume breach |
| Microsoft cloud security benchmark | Logging and Threat Detection (LT) |
| ISO/IEC 27001:2022 Annex A | A.8.15 |

## References

- [Reduce Sentinel costs](https://learn.microsoft.com/azure/sentinel/billing-reduce-costs)
- [Table tiers](https://learn.microsoft.com/azure/sentinel/manage-table-tiers-retention-isoc)
- [Data lake ingestion guidance](https://learn.microsoft.com/azure/sentinel/datalake/sentinel-lake-log-ingestion-guidance)
- [Windows event sets](https://learn.microsoft.com/azure/sentinel/windows-security-event-id-reference)

[Repository home](../README.md)
