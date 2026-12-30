# Sentinel cost and telemetry coverage optimization

**Portfolio category:** SIEM, Detection Engineering & Cost  
**Type:** Project reference  
**Publishing status:** Draft — privacy and technical approval required  
**Technical reference snapshot:** 4b742ef72c03  
**Source repository:** [Microsoft-Sentinel](../../README.md)

## Project / concept description

**Problem:** Reducing ingestion without identifying dependencies can undermine existing analytics and investigation coverage.

**Proposed approach:** Inventory high-volume tables, map rule dependencies, review retention and routing, and monitor health before and after approved change.

**Demonstration and validation:** Cost guide, ingestion queries and workbook; demonstrate a sample dependency and baseline table.

**Scope and boundaries:** Reusable Microsoft security engineering reference. No customer deployment, measured outcome or successful production validation is asserted here. Recheck applicable configuration, licensing, product behavior and evidence in a dedicated test environment before release.

## Technical artifacts — private references

- [cost-optimization/README.md](../../cost-optimization/README.md)
- [hunting-queries/ingestion-by-table.kql](../../hunting-queries/ingestion-by-table.kql)
- [hunting-queries/README.md](../../hunting-queries/README.md)
- [workbooks/README.md](../../workbooks/README.md)

## WordPress article brief

- **Working title:** Reducing Sentinel ingestion without creating blind spots
- **Suggested slug:** sentinel-cost-coverage
- **Category:** SIEM, Detection Engineering & Cost
- **Excerpt:** Reducing ingestion without identifying dependencies can undermine existing analytics and investigation coverage. Explore an evidence-led approach, practical validation and operational safeguards.
- **Suggested structure:**

1. Data volume versus bill.
2. Dependencies.
3. Health signals.
4. Change gates.

Include a sanitized architecture/flow diagram if useful, one worked example, applicable limitations and official Microsoft references. Explain how to validate the evidence; do not promise measured improvements or tenant outcomes without approved proof.

## LinkedIn project draft

Sentinel cost and telemetry coverage optimization

Reducing ingestion without identifying dependencies can undermine existing analytics and investigation coverage. This reference project illustrates a structured approach: inventory high-volume tables, map rule dependencies, review retention and routing, and monitor health before and after approved change. It includes a practical validation path and implementation artifacts for security engineering teams.

**Suggested skills / hashtags:** #MicrosoftSentinel #SIEM #SecurityOperations

**Project URL:** <APPROVED_PUBLIC_ARTICLE_OR_DEMO_URL> (leave blank until published).  
**Media:** approved illustration or synthetic demonstration only.

## Publication review

- [ ] Source content, diagrams, examples and Git history reviewed for sensitive data and intellectual-property restrictions.
- [ ] Technical details verified against current Microsoft documentation; versions, licensing and assumptions checked.
- [ ] Test claims supported by approved evidence; distinguish reference concept from live deployment.
- [ ] Approved public copy and media prepared. Remove internal GitHub references and placeholders from the public description.
- [ ] Owner approved wording, permitted links and publication channel.

[Back to portfolio](../README.md)
