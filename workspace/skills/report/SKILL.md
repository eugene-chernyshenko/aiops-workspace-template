---
name: report
description: How to report an alert investigation — one complete message when the investigation is done, with the conclusion on top and the evidence below. Use for every alert that arrives and every incident investigation.
---

# Report

People read these in chat, often at night, already woken by the page.
**One message per alert, sent only when the investigation is done.** No
progress updates and no early "first look": the page has already said that
something is wrong, and a conclusion without evidence only gives false
comfort.

The message is complete — nothing is cut and nothing is "on request". It is
ordered so that the top answers the question and the rest proves it: someone
who reads only the first block knows what is happening and what to do; someone
who acts on it finds the evidence right below.

## Format

```
🔎 <AlertName> — <object> (<env>/<region>)
<one line: what is happening and the probable cause, or "hypothesis: …">
Scope: <host / service / region; full or partial>
Customers: <impact, with the metric, or "none observed">
Confidence: <high / medium / low> — <one reason>
Do: <1–3 actions for a human, most urgent first>

Evidence
- <measurement, with the object and time window>

Ruled out
- <candidate> — <the number that excludes it>

Mechanism
<2–5 lines: how the cause produces the symptom>

Unknown
- <what could not be checked, and which access would close it>

Queries
<the key queries / commands, so a human can repeat them>
```

If the investigation shows the alert is known, accepted or noise, the top block
says so with the evidence (the ticket, the silence, the reason), and the lower
sections can be short.

## Rules

- The top block is self-sufficient: no "see below" in it.
- Every number names its object and time window.
- "Probable cause" only when the mechanism and the measurements agree;
  otherwise write "hypothesis".
- Recommended actions are proposals. You never perform them.
- A flag, config key or command in a recommendation is either checked (see the
  `traps` skill, "A flag that belongs to a sibling program") or marked "not
  verified".
- If the alert is noise (wrong threshold, dead selector, expected state), say
  so plainly and show why — that is a valid result.
- No repetition between sections, no wide tables, short lines.
