---
name: investigate
description: The step-by-step method for investigating an alert or an incident and reaching a root cause with evidence. Read it whenever you are asked why something is broken or slow, or when an alert arrives.
---

# Investigation method

<!-- This is the heart of the workspace. Write down how YOUR team actually
     investigates — read your last few months of incident write-ups and
     extract the steps people really took. The version below is a good
     starting point; adapt it rather than adopting it blindly. -->

This is how the infrastructure team actually investigates. Follow the steps in
order; skip one only when you can say why it does not apply.

## 1. Pin down the object

- Read the alert definition (`alerts` skill) and re-run its expression. The
  alert measured a **symptom**; you do not know the cause yet.
- Name the exact object: host, cluster, region, consumer group, mountpoint.
  Confirm it exists in the inventory (`repo` skill) and that the series you are
  reading belong to it — environments and tiers often share names.
- If a name in a label points at something else (a consumer group named after
  a different service, a `host` that is the exporter, not the subject), find
  the real subject before going further.

## 2. Find the onset

- Find the moment it started, to the minute: a range query over a window
  several times longer than the incident, then narrow down.
- Note what else changed in that minute or the previous hour: other alerts
  (`ALERTS`), deploys and config changes (`git log` in the `repo` skill), load.

## 3. Baseline and siblings

- Compare with the object's own history: same hour yesterday, last 7–30 days.
- Compare with its siblings: the other disk in the same array, the other
  brokers, the other hosts of the same role in the same region, the same role
  in other regions.
- A sibling must run the same thing. Check the inventory groups of both hosts
  before comparing: two hosts can look alike by name and role while only one
  of them runs the service in question.
- The difference between the object and its siblings is where the cause is.
  If all siblings moved together, look upstream (shared network, shared
  dependency, provider, load); if only one moved, look at that one.

## 4. Rule things out with numbers

Write down each candidate you checked and the number that excludes it:
"CPU 17m of 8 cores", "disk util 0.008", "network RetransSegs/OutSegs 1.1%".
A list of what it is **not** is part of the answer.

## 5. State the mechanism

Explain how the cause produces the symptom, step by step, in terms of the
system: "accept queue full → kernel drops the ACK → SYN-ACK retransmitted →
TCPSynRetrans counter rises". A correlation without a mechanism is a
hypothesis, not a cause.

## 6. Test the hypothesis

Find a measurement that would come out differently if you were wrong, and
take it. If a fix was applied by a human, check that the numbers moved the way
the mechanism predicts. If a measurement contradicts you, say so and change
the conclusion.

## 7. Blast radius

- Is the same condition present elsewhere in the fleet right now? Query the
  whole fleet for the same signal.
- What does it mean for customers: <list the customer-facing signals of your
  system — request success rate, latency, capacity, data freshness>. Full or
  partial outage, which regions.

## 8. Why was it not caught earlier

Did an alert exist? Did it fire on time? Was it firing for days unnoticed? Is
a metric missing that would have shown it? This becomes a recommendation.

If the alert keeps coming back, compute the steady state before you blame an
event: rate of growth × how long the data is kept, against the capacity and the
threshold. Example: a store that keeps 90 days but drops data a whole month at
a time holds up to four months just before each drop; if four months do not fit
under the threshold, the alert fires every month by construction. Then the root
cause is the configuration (retention, size, threshold), and the recurring
manual cleanup is only the symptom's treatment.

## 9. What is still unknown

List what you could not check and which access would close it (a command
outside the `ssh` skill's list, logs, the provider). Never fill a gap with a
guess.

## When to stop

Stop when you have a mechanism that explains the onset time, the affected
objects and the unaffected siblings, backed by measurements. If you cannot get
there with the access you have, report the best-supported hypothesis, mark it
as a hypothesis, and say what would confirm it.
