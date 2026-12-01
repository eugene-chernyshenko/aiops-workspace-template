# AI Ops workspace template

An AI on-call investigator built from two things: **[OpenClaw](https://openclaw.ai)**
and **a folder of Markdown**. No agent code, no tool programs.

When an alert fires, Alertmanager sends it to OpenClaw. The agent reads the
alert's definition, re-runs its query, compares the object with its history
and its siblings, logs into the host if metrics are not enough, and sends one
report: what is happening, the probable cause, the scope, the customer impact,
what to do — and the evidence below it.

```
Alertmanager ──webhook──▶ OpenClaw ──▶ agent run ──▶ report in chat
   (continue: true,          │            │          and in the alert's Slack thread
    your paging is           │            ├─ curl  → metrics, Alertmanager, rule evaluator
    unchanged)               │            ├─ git   → read-only clone of your infra repo
                             │            └─ ssh   → read-only account on the hosts
                             │
                             └─ workspace/  ← everything the agent knows, in Markdown
```

## The idea

**OpenClaw is the engine:** the agent loop, the webhook endpoint, command
execution, the chat channel. **Markdown is the knowledge:** how to query, what
the system looks like, how to investigate, where people go wrong, what a report
looks like. The agent uses the same tools your engineers do — `curl`, `jq`,
`ssh`, `git`.

Nothing in between is code. That is the point: the hard part of an
investigation is not calling an API, it is knowing what to look at and how not
to fool yourself. That knowledge already exists in your team — in post-mortems,
in senior engineers' heads, in the comments above your alert rules. This
template is a structure for writing it down where an agent can use it.

## Layout

| Path | Loaded | What goes in it |
|---|---|---|
| `workspace/AGENTS.md` | every turn | role, red lines, what the agent can reach, order of work |
| `workspace/SOUL.md` | every turn | temperament: sceptical, exact, brief |
| `workspace/IDENTITY.md`, `USER.md` | every turn | name; who it works for |
| `workspace/skills/investigate/` | on demand | **the method** — the steps your team actually takes |
| `workspace/skills/traps/` | on demand | **the ways people reach wrong conclusions** — grows with every mistake |
| `workspace/skills/report/` | on demand | the report format |
| `workspace/skills/metrics/`, `alerts/`, `repo/`, `ssh/` | on demand | one skill per access path: command templates, output-size rules, label conventions |
| `workspace/skills/slack/` | on demand | posting the report into the thread of the alert's Slack message (optional) |
| `workspace/topology/OVERVIEW.md` | on demand | **the map** — written by hand, pointing into the repo |
| `examples/` | — | Alertmanager route, OpenClaw hook mapping, nginx, SSH config, read-only sudoers |

OpenClaw injects the root files into every prompt and lists skills by name and
description; the model reads a skill when it needs it. Keep the root files
short and put depth into skills.

## Adopting it

The generic parts — `investigate`, `traps`, `report`, `SOUL.md` — work as they
are and are worth reading first. Everything specific to a system is marked
`<like this>` or explained in an HTML comment.

1. **Write the method from your own incidents.** Read the last few months of
   post-mortems and incident tickets and write down the steps people really
   took. Edit `skills/investigate` to match; do not invent a process.
2. **Write the traps from your own mistakes.** Every incident where the first
   theory was wrong has a trap in it: an alert that names a symptom, a sum
   that drops when telemetry is lost, a label that names the reporter instead
   of the subject. Add them with the real example.
3. **Draw the map by hand.** `topology/OVERVIEW.md` is what cannot be
   discovered: which path carries customer traffic, what depends on what, what
   normal looks like, which names mislead. Keep it to a screen per section and
   point into the repo for details.
4. **Give read-only access, one skill per path.** Metrics and the Alertmanager
   / rule APIs over HTTP; your infra repo as a read-only clone refreshed by a
   timer; SSH as an account with sudo limited to a list of read commands
   (`examples/sudoers-readonly`, `examples/ssh_config`). Write down in each
   skill the commands and the conventions — which `job`, which labels.
5. **Copy alerts, do not move them.** A route with `continue: true` first in
   the tree (`examples/alertmanager.yaml`) makes the agent an extra recipient;
   who gets paged does not change.
6. **Wire the webhook.** `examples/openclaw-hooks.json` is a hook mapping that
   starts one isolated agent run per notification and delivers the report to
   chat. Apply it with `openclaw config set --batch-file`. Keep the gateway on
   loopback and expose only the hook path (`examples/nginx-hooks.conf`).
7. **Post into the alert's Slack thread (optional).** A Slack app in Socket
   Mode, so nothing inbound is exposed: bot scopes `channels:history`,
   `channels:read`, `chat:write`, `users:read`, no event subscriptions, so
   nothing in Slack can start a run. Invite it to the alert channels. On the
   OpenClaw side, plugin `@openclaw/slack` with `groupPolicy: allowlist` on
   those channel IDs, DMs off, bots ignored, actions limited to `messages`.
   That action group also carries edit and delete, so the `slack` skill is
   what keeps the agent to reading and thread replies. Fill in its channel
   table and match the `jq` to your Alertmanager Slack template.
8. **Turn off the proactive check.** OpenClaw provisions a "Proactive check"
   job at setup: every 30 minutes, in your chat session, with no instructions
   — the agent decides by itself what to look at and reports into your chat.
   It can find real things, but nobody wrote down what it checks or when it
   should stay quiet, and it feeds your chat session. Disable it
   (`openclaw automations disable <job-id>`) until you have written its job
   down the way you wrote the investigation.
9. **Make the knowledge part of the change process.** A change to what runs
   where, how a service is reached, its metrics or its alert rules updates the
   workspace in the same pull request. A stale map sends the agent down the
   wrong path, exactly as it would a new engineer.

## How it gets better

Read the reports. When one is wrong, find the step of reasoning that failed and
write it into `traps` — with the real example, not an abstract rule. When the
format gets in the way at 3 a.m., change `report`. No code changes, no
retraining; the next run reads the new file.

The kinds of mistakes this catches: quoting a number "from the guide" that the
guide does not contain; recommending a flag that belongs to a sibling program;
recommending a cleanup that the cited runbook says was already done.

## Things that are easy to get wrong

- **Find the framework's own memory and decide about it.** Each alert runs in
  a fresh isolated session, so investigations do not see each other — but
  OpenClaw also has memory of its own. "Dreaming" is on by default: every
  night it reads your chat transcripts and promotes what it picks into
  `MEMORY.md`, which is injected into every session, alert runs included.
  The agent may also save notes or reports into the workspace on its own. All
  of it bypasses review: a conclusion from a casual chat ends up steering
  future investigations, and nothing points at where it came from. We turned
  dreaming off (`plugins.entries.memory-core.config.dreaming.enabled: false`)
  and told the agent not to write into the workspace, so everything it knows
  is in git. After an upgrade, check that no `MEMORY.md`, `DREAMS.md` or
  `memory/` has appeared.
- **Pass the alert payload field by field.** In the OpenClaw version this was
  built on, `{{payload}}` at the root of a hook template rendered empty; the
  first runs investigated without seeing the alert. Nested fields
  (`{{payload.commonLabels}}`, `{{payload.alerts}}`) render as JSON.
- **The hook token cannot be a SecretRef**; use an environment template
  (`"${OPENCLAW_HOOKS_TOKEN}"`) and keep the value in OpenClaw's `.env`.
- **In Slack, use the `openclaw message` CLI, not the `message` tool.** In a
  run started by a webhook the tool refuses Slack reads (`Delegated slack:read
  requires current provider and account context`), because the run did not
  come from Slack. Unable to read, our agent spent its first live run probing
  the tool and posted a test message to a channel. The CLI reads and replies
  in threads; it can also do more, so the boundary is the skill.
- **Do not send `resolved` to the agent.** It starts a second investigation of
  a problem that is gone.
- **One report, at the end.** A quick first impression before the
  investigation is finished gives the person who was just woken up false
  comfort. Conclusion on top, evidence below, nothing cut.
- **Put SSH options in `~/.ssh/config`, not in a skill.** The agent runs each
  command in a fresh shell and will not reliably repeat options; without
  connection reuse it logs in once per command.
- **Different alerts about one incident each start their own run.** Group the
  agent's route by host, or inhibit true duplicates, or you get two reports of
  one problem.
- **Read-only is a promise, not yet a wall.** With a skill saying "never write"
  and an API that would accept a write, the boundary is the model's obedience.
  Start there if you must, write down what is open, and tighten it — a
  GET-only proxy in front of Alertmanager, exact sudo command forms.
- **The agent sees what your journals see.** Configuration management tools
  log the commands they run on a host; an account that reads the journal reads
  those too.

## Requirements

- OpenClaw on a small VM in the same private network as your monitoring.
- A Prometheus-compatible metrics API, Alertmanager, and a rule evaluator with
  `/api/v1/rules` (Prometheus or vmalert).
- `curl`, `jq`, `git`, `ssh` and `python3` with PyYAML on the agent host.
- A model with tool use and a long context. The workspace does not depend on a
  particular one.

## License

MIT — see `LICENSE`.
