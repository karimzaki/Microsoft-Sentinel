# Health and coverage queries

> Five queries that check whether your monitoring is still working.

## In plain words

Five queries that check Sentinel itself: which logs cost the most, which servers stopped sending data, and how late data arrives. Run them every week.

| Query | Use it |
|---|---|
| [ingestion-by-table](ingestion-by-table.kql) | Weekly cost review |
| [windows-events-by-id](windows-events-by-id.kql) | Before writing a collection filter |
| [windows-event-flow](windows-event-flow.kql) | After every collection rule change |
| [ingestion-delay](ingestion-delay.kql) | Before setting rule frequency and period |
| [indicator-quality](indicator-quality.kql) | Monthly threat intelligence cleanup |

Threat hunting queries are in [isoc](https://github.com/karimzaki/isoc). Endpoint exposure queries are in [Microsoft-Defender-XDR](https://github.com/karimzaki/Microsoft-Defender-XDR).

[Repository home](../README.md)
