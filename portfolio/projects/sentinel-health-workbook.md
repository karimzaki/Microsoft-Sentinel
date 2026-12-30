# SIEM telemetry health and operational assurance

**Portfolio category:** SIEM, Detection Engineering & Cost  
**Type:** Project reference  
**Publishing status:** Draft — privacy and technical approval required  
**Technical reference snapshot:** 4b742ef72c03  
**Source repository:** [Microsoft-Sentinel](../../README.md)

## Project / concept description

**Problem:** A data source that stops reporting silently weakens investigations and detections.

**Proposed approach:** Use coverage and latency queries, silent-source detection and a workbook to track known expected sources.

**Demonstration and validation:** Health KQL, silent-source rule and workbook JSON; validate both alert and no-data cases.

**Scope and boundaries:** Reusable Microsoft security engineering reference. No customer deployment, measured outcome or successful production validation is asserted here. Recheck applicable configuration, licensing, product behavior and evidence in a dedicated test environment before release.

## Technical artifacts — private references

- [hunting-queries/README.md](../../hunting-queries/README.md)
- [analytics-rules/log-source-went-silent.kql](../../analytics-rules/log-source-went-silent.kql)
- [workbooks/ingestion-and-silence.workbook.json](../../workbooks/ingestion-and-silence.workbook.json)

## WordPress article brief

- **Working title:** Building a Sentinel telemetry health dashboard
- **Suggested slug:** sentinel-health-workbook
- **Category:** SIEM, Detection Engineering & Cost
- **Excerpt:** A data source that stops reporting silently weakens investigations and detections. Explore an evidence-led approach, practical validation and operational safeguards.
- **Suggested structure:**

1. Expected-source inventory.
2. Freshness.
3. Incident routing.
4. Dashboard.

Include a sanitized architecture/flow diagram if useful, one worked example, applicable limitations and official Microsoft references. Explain how to validate the evidence; do not promise measured improvements or tenant outcomes without approved proof.

## LinkedIn project draft

SIEM telemetry health and operational assurance

A data source that stops reporting silently weakens investigations and detections. This reference project illustrates a structured approach: use coverage and latency queries, silent-source detection and a workbook to track known expected sources. It includes a practical validation path and implementation artifacts for security engineering teams.

**Suggested skills / hashtags:** #MicrosoftSentinel #Observability #KQL

**Project URL:** <APPROVED_PUBLIC_ARTICLE_OR_DEMO_URL> (leave blank until published).  
**Media:** approved illustration or synthetic demonstration only.

## Publication review

- [ ] Source content, diagrams, examples and Git history reviewed for sensitive data and intellectual-property restrictions.
- [ ] Technical details verified against current Microsoft documentation; versions, licensing and assumptions checked.
- [ ] Test claims supported by approved evidence; distinguish reference concept from live deployment.
- [ ] Approved public copy and media prepared. Remove internal GitHub references and placeholders from the public description.
- [ ] Owner approved wording, permitted links and publication channel.

[Back to portfolio](../README.md)
