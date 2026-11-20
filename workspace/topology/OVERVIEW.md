# Topology overview

<!-- Written by hand, not discovered. The agent can list hosts from the
     inventory and read configuration from the repo; what it cannot derive is
     what YOU know: which path carries customer traffic, what depends on what,
     what "normal" looks like, which name means something other than it says.

     Keep it short — one screen per section — and point into the repo for
     details. Update it in the same pull request as the infrastructure change
     that makes it stale: an outdated map sends the agent down the wrong path,
     exactly like a new team member. -->

The short map. Details and the reasoning behind them live in the repo; read
the linked file before going deep into a service.

## Sites and providers

- **<Provider / data centre>** — what runs there; which private network; what
  the agent host can and cannot reach from where it stands.
- Regions: <list>.

## <Main customer-facing system>

The request path, end to end:

```
client -> <edge / load balancer> -> <service A> -> <service B> -> <database>
                                         |-> <cache>
```

- Which signal shows customer impact (`<metric>`, `job="<job>"`).
- What is easy to misread: a component that does not see the traffic you
  would expect, a path that bypasses the balancer, a metric reported per
  cluster rather than per host.

Read: `~/infra/<path to the design document>`.

## <Data / messaging>

- Queues or streams, who produces, who consumes, where the lag metric is and
  which label to group it by.

## <Backend services>

- Where it runs (cluster, namespace), what it depends on, how it is checked
  from outside.

## Kubernetes

| Cluster | Role |
|---|---|
| `<cluster>` | <what runs there> |

Note anything deployed by something other than the usual tool, so the agent
does not conclude it is absent.

## Monitoring

How telemetry flows (agent on hosts → collector → stores), and the consequence
for investigations: if the collector breaks, metrics disappear — which looks
like a failure of whatever they describe.
