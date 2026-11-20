---
name: traps
description: Known ways investigations reach wrong conclusions. Read before stating a root cause.
---

# Traps

<!-- Grow this file. Every time a report is wrong, find the reasoning step
     that failed and add it here as a trap, with the real example from your
     own system. This is how the agent gets better without any code. The
     examples below are illustrative; replace them with yours as you collect
     them. -->

Each of these is a way to reach a confident, wrong answer.

## The alert names a symptom, not a cause

An alert on TCP retransmits says packets are being resent, not why. The same
counter moves when a load balancer stops accepting connections, when a
firewall drops traffic, and when a link is congested. Re-run the expression
and ask what physical event moves that counter.

## A sum over reporters drops when telemetry is lost

An alert on `sum(active_workers)` fires when a few hosts stop sending metrics,
even though the workers on them are fine. Before reporting a drop in a sum,
check how many series contributed before and after (`count(...)`), and
whether a "host stopped reporting" alert fired for the same hosts.

## Names in labels point at the wrong thing

A consumer group may be named after the service it feeds rather than the one
that reads, so the alert points at the wrong service. `host` on an exporter's
series is often the exporter, not the thing measured. Group by what the
series measures, not by who reported it.

## The window is shorter than the process

A background rebuild can look harmless in its first minutes and saturate the
disk an hour later. A queue that looks flat over 30 minutes can be growing
over three hours. A one-minute sample is not a level. Look at a span
comparable to what you judge.

## Absence looks like health

A failed disk in a mirror is invisible to latency alerts — the surviving disk
is what gets measured. A counter that exists only while something fails has
no series in quiet times. A rule over `last_over_time(...[W])` goes quiet once
the outage outlives `W`. Ask whether the signal *could* show the problem.

## Reachability depends on where you stand

A service that answers from inside the network can be unreachable for
customers. A check from the agent host proves only that path.

## The obvious suspect is not checked

The process at the top of `top` is not necessarily the one causing the
problem, and a disk whose SMART status says PASSED can still be slow. Measure
the suspect before you name it.

## A document describes the past

A runbook, a guide or an old ticket records the state when it was written. If
it says a cleanup was done, recommending the same cleanup again is wrong.
Before you rely on a document, check what has changed since, and treat
anything it says was done (removed, moved, resized, replaced) as already done.

Quote a document's numbers from the document, not from memory. Re-read the
line before you cite it.

## A flag that belongs to a sibling program

Related programs from the same vendor name their flags alike, and a setting
that exists in one may not exist in the other. A recommendation that names a
non-existent setting costs a human time during an incident.

Before you recommend a flag or a config key, check that it exists:

1. **What we run** — the repo: `grep -rn -- '<flag>' ~/infra/` shows whether it
   is used here and with which program.
2. **Whether it exists at all** — the documentation page, fetched directly
   (the agent may have no web search; it needs the URL):

   ```bash
   curl -sL <url> | grep -c -- '<flag>'     # 0 = not documented there
   ```

   <!-- Keep a table of the documentation pages that list the flags of the
        programs you run: program → URL. -->

   Documentation describes the latest release, not necessarily the version
   running here; say so when the version matters.
3. **If you could not check it**, keep the recommendation but mark it:
   "flag not verified — check against the documentation for <program> <version>".
   Never present an unchecked setting as a ready recipe.

## A recent change is not automatically the cause

A release in the same window as an incident is a lead to test, not a
conclusion — and the commit time is not the deploy time.
