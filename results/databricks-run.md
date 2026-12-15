# Databricks FHIR ingestion results

The completed `pipeline.py` notebook displayed 12 resource and date groups for December 12–14, 2026 (UTC). It logged **60 API pages** containing **5,264 resource records**.

| Resource | Source update date (UTC) | Pages | Resource records |
| --- | --- | ---: | ---: |
| Condition | 2026-12-12 | 1 | 80 |
| Condition | 2026-12-13 | 1 | 7 |
| Condition | 2026-12-14 | 1 | 14 |
| Encounter | 2026-12-12 | 1 | 39 |
| Encounter | 2026-12-13 | 1 | 19 |
| Encounter | 2026-12-14 | 1 | 23 |
| Observation | 2026-12-12 | 1 | 62 |
| Observation | 2026-12-13 | 25 | 2447 |
| Observation | 2026-12-14 | 9 | 880 |
| Patient | 2026-12-12 | 7 | 623 |
| Patient | 2026-12-13 | 8 | 724 |
| Patient | 2026-12-14 | 4 | 346 |
| **Total** | | **60** | **5264** |

The notebook groups `page_log` by resource and date. Repeated extractions can contribute to these totals. A resource record count measures ingestion volume and can exceed the number of distinct records in the Gold views.
