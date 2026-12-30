# Microsoft Sentinel

Microsoft Sentinel collects security logs and creates alerts. It becomes a problem when it creates too many alerts, costs too much, or stops receiving data without anybody noticing. This repository has rules, queries and guides for these three problems.

## Portfolio and publishing

- [Project and concept showcase](portfolio/README.md) — curated project briefs, WordPress article outlines and LinkedIn descriptions.
- [Master portfolio catalog](https://github.com/karimzaki/Security-Architecture/blob/main/portfolio/catalog.md) — cross-repository project index and publication workflow.

Technical resources remain the source of truth. Portfolio entries are drafts for review, not claims of public release or production validation.

## Where to start

1. Read [rule engineering](analytics-rules/README.md) before writing a rule.
2. Check [cost and coverage](cost-optimization/README.md) before changing a table tier.
3. Run the [health queries](hunting-queries/README.md) weekly.
4. Import the [ingestion workbook](workbooks/README.md).

## Contents

| Area | What is there |
|---|---|
| [Analytics rules](analytics-rules/README.md) | Four rules with design records, plus the wizard traps |
| [Rule tuning story](analytics-rules/tuning-tor-and-ioc-rules.md) | How a Tor and IOC rule was repaired |
| [Cost optimization](cost-optimization/README.md) | Cut volume without cutting detection |
| [Health and coverage KQL](hunting-queries/README.md) | Five operational queries |
| [Workbook](workbooks/README.md) | Ingestion and silence view |

## Before you use it

Replace the values in `<ANGLE_BRACKETS>` with your own and try everything in a test environment first. The queries are checked with Microsoft's KQL parser and the scripts with the PowerShell parser (December 2026), but they have not been run in your tenant.

I write these guides from my experience with Microsoft security. The examples are general and do not describe a specific organization. I also check designs against the Well-Architected Framework, the Cloud Adoption Framework, Zero Trust and the Microsoft cloud security benchmark; [Security-Architecture](https://github.com/karimzaki/Security-Architecture) explains how.

## My other repositories

| Repository | Subject |
|---|---|
| [isoc](https://github.com/karimzaki/isoc) | SOC runbooks, hunting and practical scenarios |
| [Microsoft-Entra-ID](https://github.com/karimzaki/Microsoft-Entra-ID) | Identity, Conditional Access and privileged roles |
| [Microsoft-Intune](https://github.com/karimzaki/Microsoft-Intune) | Device hardening, remediations and BYOD |
| [Active-Directory](https://github.com/karimzaki/Active-Directory) | AD hardening and domain controller modernization |
| [Microsoft-Defender-XDR](https://github.com/karimzaki/Microsoft-Defender-XDR) | Exposure, custom detections and XDR operations |
| [Microsoft-Purview](https://github.com/karimzaki/Microsoft-Purview) | Labels, DLP and Endpoint DLP |
| [exchangeonline](https://github.com/karimzaki/exchangeonline) | Mail security and migrations |
| [Security-Automation](https://github.com/karimzaki/Security-Automation) | Safe automation patterns and scripts |
| [Security-Architecture](https://github.com/karimzaki/Security-Architecture) | Framework model, decisions and field lessons |

Karim Zaki, Microsoft security architect. These are my own views. Corrections are welcome: open an issue.
