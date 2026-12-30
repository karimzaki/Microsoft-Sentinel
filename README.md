# Microsoft Sentinel: fewer alerts, better questions, lower bill

> Collect the right logs, get useful alerts, and control the cost.

Microsoft Sentinel collects security logs and creates alerts. It becomes a problem when it creates too many alerts, costs too much, or stops receiving data without anybody noticing. This repository has rules, queries and guides for these three problems.

## Start here

1. Read [rule engineering](analytics-rules/README.md) before writing a rule.
2. Check [cost and coverage](cost-optimization/README.md) before changing a table tier.
3. Run the [health queries](hunting-queries/README.md) weekly.
4. Import the [ingestion workbook](workbooks/README.md).

## What is inside

| Area | What you get |
|---|---|
| [Analytics rules](analytics-rules/README.md) | Four rules with design records, plus the wizard traps |
| [Rule tuning story](analytics-rules/tuning-tor-and-ioc-rules.md) | How a Tor and IOC rule was repaired |
| [Cost optimization](cost-optimization/README.md) | Cut volume without cutting detection |
| [Health and coverage KQL](hunting-queries/README.md) | Five operational queries |
| [Workbook](workbooks/README.md) | Ingestion and silence view |

## How the content is built

1. **Problem first.** Each guide starts from a situation met in real delivery work, with every identifying detail removed.
2. **Decision, then configuration.** The reason for a control comes before the setting.
3. **Safe rollout.** Report-only or audit mode, a pilot, a success test and a way back.
4. **Framework check.** Designs are reviewed against the Well-Architected Framework (WAF), Cloud Adoption Framework (CAF), Zero Trust and the Microsoft cloud security benchmark. The method is in [Security-Architecture](https://github.com/karimzaki/Security-Architecture).

**Validation status (December 2026):** KQL passes the Kusto parser against columns published on Microsoft Learn, and PowerShell passes the PowerShell 7 parser. Nothing here has been run against your tenant. Test it before production.

**Privacy:** no customer names, users, devices, addresses, tenant IDs or evidence. Values in `<ANGLE_BRACKETS>` are placeholders.

## Related repositories

| Repository | Focus |
|---|---|
| [isoc](https://github.com/karimzaki/isoc) | SOC runbooks, hunting and anonymized cases |
| [Microsoft-Entra-ID](https://github.com/karimzaki/Microsoft-Entra-ID) | Identity, Conditional Access and privileged roles |
| [Microsoft-Intune](https://github.com/karimzaki/Microsoft-Intune) | Device hardening, remediations and BYOD |
| [Active-Directory](https://github.com/karimzaki/Active-Directory) | AD hardening and domain controller modernization |
| [Microsoft-Defender-XDR](https://github.com/karimzaki/Microsoft-Defender-XDR) | Exposure, custom detections and XDR operations |
| [Microsoft-Purview](https://github.com/karimzaki/Microsoft-Purview) | Labels, DLP and Endpoint DLP |
| [exchangeonline](https://github.com/karimzaki/exchangeonline) | Mail security and migrations |
| [Security-Automation](https://github.com/karimzaki/Security-Automation) | Safe automation patterns and scripts |
| [Security-Architecture](https://github.com/karimzaki/Security-Architecture) | Framework model, decisions and field lessons |

## Author

**Karim Zaki**, Microsoft security architect. I design and run Microsoft security for hybrid environments. These are my working notes, written so another engineer can use them.

Views are my own. Microsoft product names belong to Microsoft.
