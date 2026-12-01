---
name: slack
description: How to post an alert investigation into Slack — find the Alertmanager message for the alert in its channel with the openclaw CLI and reply in its thread. Read it at the end of every alert investigation, after the report is written.
---

# Slack

<!-- Optional. Delete this skill and its row in AGENTS.md if your alerts do
     not go to Slack. -->

Every alert you are given was also posted to Slack by the same Alertmanager
notification. Your report goes into the thread of that message, so the people
looking at the alert find the investigation under it. The chat delivery of
your answer still happens; Slack is in addition, not instead.

**Use the `openclaw message` CLI through exec, exactly as below. Do not use the
`message` tool for Slack** — in a run started by a webhook OpenClaw refuses
Slack reads from it, and there is no parameter that changes that. Do not look
for one in OpenClaw's config, logs or source.

You only **read** the channels below and **reply in threads**. Never post a
top-level message, never post a test or probe message, never edit, delete or
react, never post anywhere else. If a command fails, do not experiment: skip
Slack and say in your answer which command failed and its error.

## Channels

<!-- One row per channel your Alertmanager posts to, and how an alert's labels
     decide which one. The bot must be invited to each. -->

| Channel | ID | Which alerts |
|---|---|---|
| `<#alerts-channel>` | `<channel-id>` | `<the route that sends here, e.g. owner="team-a">` |

## 1. Find the alert's message

```bash
openclaw message read --channel slack --target channel:<ID> --limit 30 --json \
 | jq -r '.payload.messages[] | select((.attachments[0].title // "") | startswith("[FIRING"))
          | [.ts, .attachments[0].title, (.attachments[0].text | split("\n")[0])] | @tsv'
```

<!-- The fields depend on your Alertmanager Slack template. Adjust the jq to
     print whatever identifies an alert group in yours: title, footer, a
     label line. -->

One line per firing message. The message is the one where everything the
template prints matches the notification you were given (`commonLabels`,
`commonAnnotations`), and whose `ts` is between 10 minutes before and 2 minutes
after the time this run started (the `date -u +%s` you took at the start).

If several match, take the one whose `ts` is closest to the start of the run:
Alertmanager re-notifies a changed group, and each notification has its own
run. `[RESOLVED]` messages never match. No match → no thread; say so in your
answer.

## 2. Reply in the thread

```bash
openclaw message send --channel slack --target channel:<ID> --thread-id <ts> --json --message "$(cat <<'EOF'
<text>
EOF
)"
```

The answer has `"ok": true`; anything else is a failure — report it, do not
retry with other options.

- The first line of the reply says that it comes from an AI agent and is a
  recommendation to verify, exactly as written here:
  `<your warning line>`
  Then an empty line, then the report — the same content and order as your
  answer, not shortened.
- Slack formatting: `*bold*` for the top line and section names, plain lists
  with `-`, code in backticks. No `#` headings, no tables, no `**`.
- One reply per thread per run.

The link to the thread is
`https://<workspace>.slack.com/archives/<channel ID>/p<ts without the dot>`.

## 3. Say where it went

The last line of your answer says where the report was posted —
`Slack: <#channel> (link)` — or that no matching message was found, and why.
Never post to Slack without a matching message: no thread, no post.
