# Ingestion and silence workbook

> A small dashboard for log volume and missing logs.

## In plain words

A workbook is a dashboard inside Microsoft Sentinel. This one has two views: how much data arrives each day, and which log sources have gone quiet.

[ingestion-and-silence.workbook.json](ingestion-and-silence.workbook.json) shows billable volume by day and the last data time for each table.

1. Create a workbook and open the advanced editor.
2. Paste the JSON as a gallery template and select **Apply**.
3. Choose your workspace for each query and save.

The structure is valid JSON and the queries are parser-checked. I have not imported it into a live workspace, so review it on first use.

[Repository home](../README.md)
