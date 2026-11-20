---
name: metrics
description: Query the metrics store (PromQL over the Prometheus-compatible HTTP API) for any metric of the fleet — hosts, services, queues, databases, Kubernetes, alert history. Use for every number in an investigation.
---

# Metrics

Prometheus-compatible query API (Prometheus, VictoriaMetrics, Thanos, Mimir —
anything that speaks `/api/v1/query`):

```bash
V=<metrics-url>/api/v1      # e.g. http://prometheus:9090/api/v1
```

<!-- If you have replicas, list them here so the agent can fall back. -->

## Commands

Instant query — one value per series:

```bash
curl -sG $V/query --data-urlencode 'query=<promql>' \
  | jq -r '.data.result[] | [(.metric|tostring), .value[1]] | @tsv'
```

Query at a point in the past (`time` is unix seconds or RFC3339):

```bash
curl -sG $V/query --data-urlencode 'query=<promql>' --data-urlencode 'time=2026-01-15T15:00:00Z'
```

Range query — only when you need the shape over time:

```bash
curl -sG $V/query_range --data-urlencode 'query=<promql>' \
  --data-urlencode "start=$(date -d '-6 hours' +%s)" --data-urlencode "end=$(date +%s)" \
  --data-urlencode 'step=15m' \
  | jq -r '.data.result[] | (.metric|tostring), (.values[] | @tsv)'
```

Discovery:

```bash
# which metric names a job exposes
curl -sG $V/label/__name__/values --data-urlencode 'match[]={job="<job>"}' | jq -r '.data[]' | grep -i <word>
# which jobs carry a metric
curl -sG $V/query --data-urlencode 'query=count by (job) (last_over_time(<metric>[1d]))' | jq -c '.data.result[]|[.metric.job,.value[1]]'
# values of a label
curl -sG $V/label/<label>/values --data-urlencode 'match[]={job="<job>"}' | jq -r '.data[]'
# the full label set of one series
curl -sG $V/query --data-urlencode 'query=topk(1, <metric>)' | jq '.data.result[0].metric'
```

## Rules

1. **Find the metric and its `job` first.** The metric is often there while the
   selector is wrong. Run `count by (job)` before writing a filter on `job`.
2. **Print the full label set of one series once** before deciding which labels
   exist. Do not conclude a label is missing from a filtered printout.
3. **Keep the output small.** Aggregate in PromQL (`sum by`, `topk`,
   `max_over_time`, `quantile_over_time`), prefer instant queries, and use
   `step` of 5m–1h for ranges. Never dump a raw range of many series.
4. **Check the series count, not only `success`.** 0 where you expected several,
   or hundreds where you expected a few, means the selector is wrong.
5. **Window matches the phenomenon.** A rebuild over hours, a nightly job over
   days, a traffic pattern over a week. A counter that exists only during a bad
   event needs a 30–90 day window before you call it absent.
6. **Compare.** Every value needs a baseline: the same host last week, the same
   hour yesterday, the sibling hosts now.
7. **Look at a trend before you call it steady.** Take 5–8 points at equal
   intervals (`query` with `time=`) and read them. If there are plateaus or
   steps, give the range of rates per interval, not one number from a fit. A
   rate from one window is not a property of the system: the same disk can
   show very different daily growth depending on which window you pick.

## Label conventions

<!-- Write down YOUR conventions: what identifies a host (`host`, `instance`,
     `node`?), how environment and region are labelled, which job carries the
     host metrics, which labels are set by the collector rather than the
     exporter, and the known pitfalls (a label that names the exporter rather
     than the subject, a metric that is reported once per cluster, …). -->

- Hosts: `<host label>`; environment `<env label>`; region `<region label>`.
- Host metrics: `job="<node exporter job>"`.
- <Other conventions and pitfalls.>
