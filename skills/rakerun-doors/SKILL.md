---
name: rakerun-doors
description: |
  Put cloudraker.run agents in front of people: front doors (doors/{name}.yml with entry, handoff agents, languages, variables, input and output guards, router, session, limits, alerts and channels), channel bindings (phone numbers, email aliases, Slack workspaces and channels, Teams tenants), web chat embed keys and the hosted page, the kill switch, and conversations (start, send, stream, end). Use when the user wants a web chat, a phone line, an email address, a Slack or Teams bot, or a test chat for their agents on CloudRaker Run.
allowed-tools:
  - Bash(rakerun *)
  - Bash(npx rakerun *)
---

# Front doors and conversations

Run `rakerun docs` and read the page for your task. The pages match the installed CLI version. Read `rakerun docs doors-yml` before you write `doors/{name}.yml`, and `rakerun docs front-doors` for the model. Channel pages: `web-chat`, `phone`, `slack`, and `conversations` for the conversation API. `rakerun docs` is preferred when your rakerun has the docs command (0.4.0 or later). Else read the same page at https://docs.cloudraker.com/run/guides/<topic>.

A front door is a file `doors/{name}.yml` at the root of a Run repo. Its id is `{repo}/{name}`. A person who comes in through a door starts a conversation (`cv_...`), and the conversation starts runs for the agents of the door.

## Rules

- Channels live in doors, never in `agent.yml`. `triggers.http`, `triggers.schedule` and `triggers.inbound` stay in `agent.yml`. Their runs are not conversations.
- Check each key in `rakerun docs doors-yml`, then run `rakerun lint` after every edit.
- Every agent of a door with `channels.phone` is `mode: turns`. Phone settings go under `channels.phone`.
- On every channel but `console`, no person can approve a tool call (`approval_unavailable`).
- A public door (web, phone, email) has input guards and limits. For personal data, use `kind: pii`.
- Each agent that can take over has a `when` text, and the entry agent knows that the others exist.
- Bindings need the `admin` role. One key binds one door: unbind before you move it.
- Only the live deployment of the default branch has doors. Previews have none.

## Commands

```bash
rakerun channel list
rakerun channel bind phone +15145550100 --door support/support
rakerun channel bind email help --door support/support
rakerun channel bind slack T0123ABCD --door support/support             # workspace default
rakerun channel bind slack T0123ABCD/C0456EFGH --door support/billing   # a channel wins
rakerun channel bind teams <tenant_id> --door support/support
rakerun channel unbind email help

rakerun embed create --door support/support --label Website            # script tag and React snippet
rakerun embed create --door support/support --hosted --label "Hosted"  # also the hosted page URL
rakerun embed list --door support/support
rakerun embed revoke rek_...                                           # its open conversations end

rakerun door list                                              # doors, channels, switch, counts of today
rakerun door show support/support                              # bindings, embed keys, lint issues, YAML
rakerun conversation start --door support/support --input "My invoice is wrong" --stream   # needs channels.console
rakerun conversation send cv_... --input "It is invoice 1042" --stream
rakerun conversation send cv_... --interaction q_... --answer yes
rakerun conversation stream cv_... --after-seq 12
rakerun conversation list --scope agents --door support/support --channel web
rakerun conversation show cv_...
rakerun conversation end cv_...
rakerun door switch support/support --on --message "Back at 9 AM."   # kill switch: open conversations end
rakerun door switch support/support --off
```

Buy phone numbers on the console **Phone** screen. Install the Slack or Teams app once on the console **Slack** or **Teams** screen, then bind.

## Checklist

1. The agents of the door exist and `rakerun lint` is clean.
2. `rakerun deploy`, then bind each channel or create the embed key.
3. Test with `channels.console: {}` and `rakerun conversation start`, then on the real channel.

## See also

- [rakerun-agents](../rakerun-agents/SKILL.md) to write the agents of the door
- [rakerun-runs](../rakerun-runs/SKILL.md) to read the runs of a conversation
- [rakerun-integrations](../rakerun-integrations/SKILL.md) for the alert webhook secret
