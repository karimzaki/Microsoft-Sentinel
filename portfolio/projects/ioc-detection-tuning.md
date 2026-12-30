# Context-aware threat-intelligence detection engineering

**Portfolio category:** SIEM, Detection Engineering & Cost  
**Type:** Project reference  
**Publishing status:** Draft — privacy and technical approval required  
**Technical reference snapshot:** 4b742ef72c03  
**Source repository:** [Microsoft-Sentinel](../../README.md)

## Project / concept description

**Problem:** An IOC hit alone can create repetitive alerts without showing the observed action or its outcome.

**Proposed approach:** Separate indicator matching, authentication results and endpoint activity; validate duplicates, thresholds and retained detection coverage.

**Demonstration and validation:** Rule design records, KQL/YAML and tuning guide; backtest only against authorized synthetic or anonymized data.

**Scope and boundaries:** Reusable Microsoft security engineering reference. No customer deployment, measured outcome or successful production validation is asserted here. Recheck applicable configuration, licensing, product behavior and evidence in a dedicated test environment before release.

## Technical artifacts — private references

- [analytics-rules/README.md](../../analytics-rules/README.md)
- [analytics-rules/tuning-tor-and-ioc-rules.md](../../analytics-rules/tuning-tor-and-ioc-rules.md)
- [analytics-rules/ioc-ip-successful-signin.kql](../../analytics-rules/ioc-ip-successful-signin.kql)

**Candidate illustration:** [visuals/05-noisy-rule.png](../../visuals/05-noisy-rule.png). Review image and metadata for disclosure, accuracy and publishing rights; export a sanitized copy only if approved.

## WordPress article brief

- **Working title:** How to tune noisy IOC rules without losing detection visibility
- **Suggested slug:** ioc-detection-tuning
- **Category:** SIEM, Detection Engineering & Cost
- **Excerpt:** An IOC hit alone can create repetitive alerts without showing the observed action or its outcome. Explore an evidence-led approach, practical validation and operational safeguards.
- **Suggested structure:**

1. Alert quality.
2. Authentication outcome.
3. Source grouping.
4. Regression checks.

Include a sanitized architecture/flow diagram if useful, one worked example, applicable limitations and official Microsoft references. Explain how to validate the evidence; do not promise measured improvements or tenant outcomes without approved proof.

## LinkedIn project draft

Context-aware threat-intelligence detection engineering

An IOC hit alone can create repetitive alerts without showing the observed action or its outcome. This reference project illustrates a structured approach: separate indicator matching, authentication results and endpoint activity; validate duplicates, thresholds and retained detection coverage. It includes a practical validation path and implementation artifacts for security engineering teams.

**Suggested skills / hashtags:** #MicrosoftSentinel #KQL #DetectionEngineering

**Project URL:** <APPROVED_PUBLIC_ARTICLE_OR_DEMO_URL> (leave blank until published).  
**Media:** approved illustration or synthetic demonstration only.

## Publication review

- [ ] Source content, diagrams, examples and Git history reviewed for sensitive data and intellectual-property restrictions.
- [ ] Technical details verified against current Microsoft documentation; versions, licensing and assumptions checked.
- [ ] Test claims supported by approved evidence; distinguish reference concept from live deployment.
- [ ] Approved public copy and media prepared. Remove internal GitHub references and placeholders from the public description.
- [ ] Owner approved wording, permitted links and publication channel.

[Back to portfolio](../README.md)
