---
name: alerts
description: See which alerts are firing now, since when, how often an alert fired before, whether it is silenced, and read an alert's definition (expression, threshold, reasoning). Use at the start of every investigation and for "what is firing" questions.
---

# Alerts

Three sources, each answering a different question:

- **The metrics store** (`ALERTS`, `ALERTS_FOR_STATE`): what the rule evaluator
  computed, with history. Use for "since when" and "how often before".
- **Alertmanager API**: what happened to the alert afterwards — is it
  silenced, by which silence and why, inhibited. **Check this before
  investigating any alert.** A silence whose comment says the problem is known
  and accepted means exactly that: say so in one line, link the ticket, and do
  not run a full investigation unless asked.
- **Rule evaluator API** (Prometheus or vmalert, `/api/v1/rules`): the rules
  actually loaded, their state and the last evaluation error. Use when git and
  reality may differ.

```bash
AM=<alertmanager-url>
RULER=<ruler-url>           # Prometheus or vmalert
V=<metrics-url>/api/v1
```

**GET only.** The Alertmanager API would also accept POST and DELETE on
silences. Never send them: creating, changing or expiring a silence is a
decision for a human, and you only recommend it.

## Alertmanager: state of alerts and silences

```bash
# every alert Alertmanager holds, with state and silence
curl -s $AM/api/v2/alerts | jq -r '.[] | [.labels.alertname, (.labels.host // .labels.instance // "-"), .labels.env, .status.state, (.status.silencedBy|join(",")), (.status.inhibitedBy|join(","))] | @tsv'
# active silences: who, until when, matchers, comment
curl -s $AM/api/v2/silences | jq -r '.[] | select(.status.state=="active") | [.id[0:8], .endsAt[0:16], .createdBy, ([.matchers[] | .name+"="+.value] | join(",")), .comment] | @tsv'
# filter: Alertmanager matchers in the query string
curl -sG $AM/api/v2/alerts --data-urlencode 'filter=alertname="<Name>"'
```

## Rule evaluator: loaded rules

```bash
# a rule as loaded: expression, state, last error
curl -s $RULER/api/v1/rules | jq '.data.groups[].rules[] | select(.name=="<Name>") | {name, state, query, duration, lastError, health}'
# rules that fail to evaluate
curl -s $RULER/api/v1/rules | jq -r '.data.groups[].rules[] | select(.health!="ok") | [.name, .lastError] | @tsv'
```

## Firing now

```bash
curl -sG $V/query --data-urlencode 'query=ALERTS{alertstate="firing", alertname!="Watchdog"}' \
  | jq -r '.data.result[].metric | [.alertname, .severity, .env, (.host // .instance // "-")] | @tsv' | sort
```

`Watchdog` (if you have one) is always firing by design. Ignore it.

## How long each has been firing

`ALERTS_FOR_STATE` holds the unix time the alert became active.

```bash
curl -sG $V/query --data-urlencode 'query=(time() - ALERTS_FOR_STATE{alertname!="Watchdog"}) / 3600' \
  | jq -r '.data.result[] | [.metric.alertname, (.metric.host // .metric.instance // "-"), (.value[1]|tonumber|floor|tostring)+"h"] | @tsv' | sort -t$'\t' -k3 -rn
```

An alert firing for more than a day is a finding in itself: either a real
problem nobody acts on, or a broken rule.

## History of one alert

```bash
# how many hours in the last 30 days it was firing, per object
curl -sG $V/query --data-urlencode 'query=sum by (host) (count_over_time(ALERTS{alertname="<Name>", alertstate="firing"}[30d])) * <eval interval in s> / 3600' \
  | jq -r '.data.result[] | [.metric.host, .value[1]] | @tsv'
```

Use it to tell a new problem from a chronic one. Read 30 days per day before
calling something "chronic noise".

## Definition of an alert

Rules live in the infrastructure repo clone:

```bash
grep -rn -B40 -A25 'alert: <Name>$' ~/infra/<path to rule files>/
```

Read three things:

1. `expr` and `for` — what exactly was measured. Re-run the expression yourself
   with the `metrics` skill; that is the first query of every investigation.
2. The comment block above the rule — a good rule explains why the threshold
   is what it is and what the rule cannot see.
3. Labels: `severity` and whatever routes the alert to a team.

Routing (which alert pages whom): `~/infra/<path to alertmanager config>`.

## Payload from Alertmanager

When an alert arrives as a message, it carries `labels`, `annotations`
(`summary`, `description`), `startsAt` and `generatorURL`. Use `alertname` and
the identifying labels to find the definition and to build your first query.
