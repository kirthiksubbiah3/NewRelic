1. Cost: Alerts in New Relic vs Amazon CloudWatch


CloudWatch

Alerts (Alarms)

~$0.10 per standard alarm / month

~$0.30 per high-resolution alarm / month

Metric cost is separate.

Metrics:

Custom metric: ~$0.30 per metric / month

High-resolution metrics cost more.


| Scenario                                | Cheaper    |
| --------------------------------------- | ---------- |
| Few metrics, simple alerts              | CloudWatch |
| AWS-only infra                          | CloudWatch |
| Cross-cloud, app-level signals          | New Relic  |
| Complex alert logic without custom glue | New Relic  |


New Relic

Alerts

No per-alert charge

Alerts are “free” within your New Relic plan

Typical pricing driver

$/GB ingested (logs, events)

$/million metric datapoints (depending on plan)


2. Check how bread crumbs getting data to new relic and  how we can interrupt and get the data before going to new relic to create the alerts using that

App -> Agent / SDK -> Collector (OTel / NR agent) -> New Relic ingest API

Before New Relic ingestion 

Intercept at:

OpenTelemetry Collector

Fluent Bit / Fluentd

Custom app middleware
