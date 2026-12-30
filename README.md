# Microsoft Sentinel

Private Microsoft security engineering knowledge repository for reusable, sanitized resources.

## Repository structure

| Directory | Purpose |
|---|---|
| [analytics-rules/](analytics-rules/) | Scheduled detection rules with metadata and entity mappings |
| [hunting-queries/](hunting-queries/) | KQL hunting queries for investigation |
| [workbooks/](workbooks/) | Sanitized workbook templates |
| [cost-optimization/](cost-optimization/) | Ingestion assessments and cost optimization queries |

## Contribution and security standards

- Never commit credentials, secrets, personal data, customer names or live tenant identifiers.
- Use sanitized samples and document prerequisites, permissions, supported versions and expected results.
- Test changes in a non-production environment; document validation, exceptions and rollback where applicable.
- Review changes and verify product guidance against [Microsoft Learn](https://learn.microsoft.com/azure/sentinel/).
- Treat examples as draft until tested and approved for deployment.
