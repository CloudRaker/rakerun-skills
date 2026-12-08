---
name: rakerun-agents
description: |
  Write or change a cloudraker.run agent: the folder model, AGENTS.md prompts, every agent.yml key (mode, machine, model, triggers, limits, network with oidc identity, secrets, connectors, data, knowledge, tools, events, webhooks, agents, workspace_act_as), inheritance from root to leaf, tools from the repo (skills, mcp.json, _apis, _code), team apps (apps/*.json and .yml, apps.yml, actions), the flag tool, runs on one record, machine agents (mode: machine, machine.json procedures, machine.tools.json pins, effects) and the lint rules a push enforces. Use when the user wants to author or edit an agent for CloudRaker Run. For web chat, phone, email, Slack or Teams, use rakerun-doors.
allowed-tools:
  - Bash(rakerun *)
  - Bash(npx rakerun *)
---

# Writing an agent

Run `rakerun docs` and read the page for your task. The pages match the installed CLI version. Read `rakerun docs agent-yml` before you write `agent.yml`, and `rakerun docs repo-layout` before you add folders, `_apis`, `_code` or `mcp.json`. Other pages: `oidc-identity`, `machine-agents`, `files`, `events-and-webhooks`, `records-access`. `rakerun docs` is preferred when your rakerun has the docs command (0.4.0 or later). Else read the same page at https://docs.cloudraker.com/run/guides/<topic>.

Never write a key from memory. Check each key in `rakerun docs agent-yml`, then run `rakerun lint` after every edit. `rakerun lint --explain` prints a one-line fix and the docs topic for each rule in the result.

## Rules

- A folder with `AGENTS.md` is an agent. An agent folder cannot hold another agent (`nested_agent`). `knowledge/`, `doors/` and `apps/` never hold an agent.
- `rakerun deploy` (or `rakerun push <env>` for an environment) is the only way to ship. Run `rakerun lint` before every deploy.
- Secrets are `${secret:NAME}` references in a `network:` header, declared under `secrets:`. Never write a value.
- Channels (web chat, phone, email, Slack, Teams) live in front doors (`doors/{name}.yml`), never in `agent.yml`. See [rakerun-doors](../rakerun-doors/SKILL.md).
- A root `agent.yml` cannot set a leaf-only key (`root_leaf_key`). Lists replace the parent list, maps deep-merge, scalars take the leaf.
- Pick the mode: `turns` when the agent asks questions, receives agent messages or takes calls on a phone door. `machine` when a fixed procedure must do the work. `zeroshot` otherwise.
- A host with `oidc: { identity: user }` works only in turns of a verified person. Test it from the console, not with an API token.

## AGENTS.md

The prompt: plain Markdown, concatenated root to leaf. Say what the agent does, which tools to call and how to end. Name the tool when the order matters.

```markdown
# Linear triage

You triage new Linear issues for the EGR team.

1. Read the issue with `mcp_linear_get_issue`.
2. Pick one label and one priority. Ask for a repro with `message` when it is missing.
3. End with `done` and `{ "label": ..., "priority": ... }`.
```

Every agent has `message`, `done`, `ask` (`turns` only), `list_files`, `read_file`, the file tools, `execute_code`, `save_code` and `flag`. The Paperwork file tools come with a file grant (`rakerun docs files`).

## Agents that work together (`agents`)

The keys, limits and lint rules are in `rakerun docs agent-yml`. The runtime details below are not in the docs:

- `delegate({agent, task, expected_output?, context?, data?})` returns `{child_run_id}` at once. `data` is the input of a target with `input_schema`. Put every fact in `context`: the child never sees the conversation of the lead.
- A child report holds the agent, the status and the result (the `done` result, else the last message, cut at 8,000 characters).
- A child that ends a turn with `ask` reports `question`. The lead answers with `message_agent` to that child run.
- `message_agent({to, text, expect_reply?})`: `to` is a run id of the tree, or an agent path (the newest live run of that agent in the tree). With `expect_reply: true`, the sender waits for the reply in the same join. A message to any run other than a parent or a child needs the target in `agents.message`.
- Agent text is data. A report or a message is never a person turn and cannot answer an approval.
- A child that ends because its lead ended gets `run.cancelled` with `by: parent`.
- One run sends at most 20 messages to one other run. The same text twice in a row is dropped (`duplicate_message`).
- `delegate` errors: `agent_not_allowed`, `delegate_depth`, `delegate_limit`, `delegate_cycle`, `tree_credits`, `agent_unavailable`, `start_refused`. `message_agent` errors: `agent_not_allowed`, `run_not_in_tree`, `no_live_run`, `not_turn_based`, `run_ended`, `message_limit`, `duplicate_message`.
- `rakerun run children <id>` lists the child runs. `rakerun run list --root-only` hides them.

## Act as a person (`workspace_act_as`)

Keys and lint: `rakerun docs agent-yml`. Run errors start with `act_as_`, for example `act_as_identity_required` and `act_as_scope_required`.

## Flag a person or a team

The `flag` tool and `tools.flag` are in `rakerun docs agent-yml`. Name the tool in `AGENTS.md`, for example: "When no intake matches a document, call `flag` for the `reception` team."

## Runs on one record

Read `rakerun docs records-access` (Runs on one record). No `agent.yml` key turns it on. Write `AGENTS.md` so that the agent works on the record of the conversation, for example: "Work on the intake of this conversation. Add each lab result to it."

## Apps

An app is a page in **Apps** in the console. It reads and changes Memory rows and starts agent work from buttons (actions). Git is the truth: developers write the files, and business users get the same files from **Share with team**.

New apps use validated JSON rendered by CloudRaker Agent UI, with Arc components and Arc tokens. Do not write custom app CSS.
Use project files `apps/<slug>.json` and `apps/<slug>.yml`. Keep the app id when migrating an existing app.
Never keep HTML and JSON bodies for the same slug. HTML is a legacy format with one supported release remaining.

A project app starts with this file layout:

```text
apps/claims.json   # validated UI specification
apps/claims.yml    # stable id, tables, actions and audience
_schemas/claim.yml # the records the app reads
```

A minimal body uses existing catalog components:

```json
{
  "version": 1,
  "title": "Claims",
  "home": "list",
  "pages": {
    "list": {
      "title": "Claims",
      "root": "page",
      "queries": { "claims": { "table": "claim" } },
      "elements": {
        "page": { "type": "Page", "props": { "title": "Claims" }, "children": ["table"] },
        "table": { "type": "DataTable", "props": { "rows": { "$state": "/queries/claims/rows" }, "columns": ["reference", "status"] } }
      }
    }
  }
}
```

Declare `claim` in the metadata's `tables.read` grant. Validate the app before publication.

Read `rakerun docs apps` for conventions (fallback: https://docs.cloudraker.com/run/guides/apps). In the platform source, [the Agent UI app specification](../../../../docs/specs/agent-ui-apps-spec.md) defines the catalog, expressions, queries and events.
Use one catalog action per event. A record write can have one `then` action. Review component examples before authoring a spec.

For source documents, use `DocumentViewer` with file ids, source run ids, rendered pages and Paperwork citations.
Call `file_extract` with `citations: true`. Preserve zero-based pages, normalized boxes, missing markers and uncited values.
Set `save_result: true` to retain the exact extraction as `result_file`. With `files.read_raw: true`, read that JSON through `file_read` in code.
Copy citations from the retained JSON into records. This preserves coordinates, source ids and explanations without model transcription.
Call `file_extract` directly. Long Paperwork calls can exceed the `execute_code` timeout. Use code for the later JSON copy.
The `file_render_page` tool takes one-based pages. Store its page images as zero-based viewer pages.
Keep signed file URLs in runtime memory only. The viewer resolves each file through the source run's grants and the viewer's access.

Use the existing Input, Select, Textarea, DataTable and RecordForm components for app-specific workflows.
Keep clinical rules, approval fields, message templates and simulation notices in the client project.
Give only human reviewers write access to approval records. The execution agent must independently validate the approved content and source revision.
To show the approver, write `{"$state": "/user/email"}` in the approve action. Never ask the person to type their own email. The browser sends that value, so it is for display only. The record history keeps the real writer and is the audit record.
The catalog is closed. Never invent a component or embed custom React or JavaScript in an app JSON file.

Some CLI versions scaffold HTML. Check the generated extension and replace the body with JSON for a new app.
The following HTML examples describe the legacy format. Metadata, permissions and the runtime contract also apply to JSON apps.

### Legacy HTML apps

```text
sales-assistant/
  apps/
    quote-tracker.html   # the app body, one self-contained HTML file, at most 200 KB
    quote-tracker.yml    # the app details, optional
apps.yml                 # root only, optional: categories and the Featured row
agent.yml                # root: access.publishers
```

An `.html` with no `.yml` is an app with defaults. The file name is the app name: `[a-z0-9][a-z0-9-]{0,59}`. Start an app with `rakerun app new <agent> <slug>`.

### Project apps (`apps/<slug>.*` at the root)

New project apps use `apps/<slug>.json` and `apps/<slug>.yml` at the project root. No agent owns the app. The legacy example below uses HTML.

```text
apps/
  claims-board.html
  claims-board.yml
_schemas/
  claim.yml
claims/triage/
  agent.yml
```

- Every member sees and opens a project app. `audience` (`members`, `admins`, emails or team slugs) only narrows who sees it.
- `reach` decides where Apps lists the app. `project` (default): only when its project is selected. `organization`: in every project and in All projects. It never changes access: a link or a pin still opens the app.
- `tables` names tables of the project (`_schemas`). No agent grant caps them. A table in `write` is also read. Lint `app_table_unknown` refuses a table that the project does not have.
- Each action names its `agent:`. An action with no agent is a lint error.
- The app shows only the records that the viewer can open. The `access` block of `_schemas/<name>.yml` decides (see [rakerun-records](../rakerun-records/SKILL.md)).
- A builder changes a project app in its files, on a branch or a Draft. A publisher makes the change live.

### `<agent>/apps/<slug>.yml`

```yaml
id: app_01JBF3Q8T6ZK2M4N7R9V1X3Y5A # stable id for links, pins and state; keep it on a move
title: Quote tracker # 1..60 characters; default: the file name
description: See open quotes and ask for a follow-up. # at most 200 characters
icon: file-text # a lucide name from the closed list; default layout-grid
category: Sales # from apps.yml categories or the default list; default Other
audience: members # members | admins | [emails]; default: the agent audience
listed: true # false: hidden from Apps, still opens by link and pin
reach: project # project | organization; default project
featured: false # shown in the Featured row
tables: # default: read = data.read + data.write, write = data.write
  read: [quote, lead] # within the agent data grants
  write: [quote] # within agent data.write
  delete: [] # within tables.write; default none
actions: # at most 20
  - id: follow_up # [a-z][a-z0-9_]{0,39}, one per app
    label: Ask for a follow-up # the button text, 1..40 characters
    description: Writes a follow-up email. It asks before it sends.
    agent: sales-assistant # default: the owner agent; an agent of this project
    prompt: | # the first message; {{field}} comes from the input
      Write a {{tone}} follow-up for quote {{quote_id}}.
    input_schema: # type object; string, number, integer, boolean fields
      type: object
      required: [quote_id]
      properties:
        quote_id: { type: string, title: Quote, x-run-row: quote } # a row picker
        tone: { type: string, enum: [short, warm], default: short }
    confirm: true # default true: the console asks before it starts
source: { ... } # written by Share with team; do not edit
```

App details only narrow access. For an app of an agent, the app audience is the agent audience AND `audience`. The app tables are the agent `data` grants AND `tables`. An action needs use of the app and use of the target agent. A string field takes `enum`, `format` (`date`, `date-time`, `email`) and `maxLength`. No `$ref` and no nested objects.

Set `input_mode: json` to pass the form fields to the agent as an object. Include an
`input_schema` and omit `prompt`. Declare the field names the target agent expects. A row
picker passes its record ID. Run checks the object against the agent's input schema.

Root `apps.yml`:

```yaml
categories: [Claims, Underwriting, Renewals] # replaces Sales, Operations, Finance, Support, People
featured: [app_01JBF3Q8T6ZK2M4N7R9V1X3Y5A] # order of the Featured row, at most 12
```

Root `agent.yml`: `access: { publishers: [admins, lea@acme.com] }`. A publisher makes apps live (default `[admins]`). Other people who can use the agent can only ask to share.

### The bridge (`window.run`)

| Call | Does |
| --- | --- |
| `await run.data.query(table, {filter, limit})` | Rows of a table that the app reads |
| `await run.records.query(table, {filter, limit, id})` | `{rows, partial, truncated}`. `partial`: the viewer cannot open every record of the table. Show "Showing the records you can open." `truncated`: more records than `limit` (at most 200). `id` reads one record. |
| `run.context.record` | `{table, id}` of the record page that opened the app, or `null` |
| `await run.data.create(table, data)`, `update(table, id, data)`, `delete(table, id)` | Change rows. `delete` works only in a team app, for a table in `tables.delete` |
| `await run.state.get()`, `run.state.set(json)` | Small shared state for layout and settings, 256 KB. A stale write fails with "Someone changed this. Try again." |
| `await run.actions.list()`, `run.actions.start(id, input)` | Team apps only. The person confirms, then a conversation of the target agent starts |
| `run.user()` | `{name, admin}`. No email in an HTML app. A JSON app reads `{"$state": "/user/email"}` |
| `run.ask(text)` | A message to the agent |
| `run.on('data' or 'action' or 'theme' or 'size', cb)` | `data` comes after own writes, after an action ends, on tab focus and every 30 s. Query again in the callback |

Rows go to Memory. State is not a database. Tool approvals inside an action conversation follow the agent `approvals` and land in the Inbox.

### App lint rules

| Rule | Level | Check |
| --- | --- | --- |
| `app_details_invalid` | error | The `.yml` is not valid (the message names the key) |
| `app_html_missing` | error | A `.yml` with no `.html` of the same name |
| `app_too_large` | error | The `.html` is over 200 KB |
| `app_id_missing` | warning | No `id:`. The message gives the id to paste. `rakerun lint` reads the repo from the origin remote; else pass `--repo <repo>` |
| `app_id_duplicate` | error | Two apps with one id |
| `app_audience_wider` | error | `audience` is wider than the agent audience (apps of an agent) |
| `app_table_not_granted` | error | `tables.read` or `tables.write` is outside the agent grants (apps of an agent) |
| `app_table_unknown` | error | A project app `tables` entry is not a table of the project |
| `app_delete_not_write` | error | `tables.delete` is outside `tables.write` |
| `app_action_duplicate` | error | Two actions with one `id` |
| `app_action_agent_unknown` | error | `actions[].agent` is not an agent of the project |
| `app_action_agent_not_chat` | error | The target agent has no `triggers.chat` and no `input_schema` |
| `app_action_agent_schema_missing` | warning | A JSON action targets an agent with no `input_schema` |
| `app_action_input_schema_text` | error | A text action targets an agent whose `input_schema` type leaves out `string` |
| `app_action_input_invalid` | error | `input_schema` is outside the subset, or `x-run-row` names a table the app does not read |
| `app_action_prompt_field` | warning | `{{field}}` in `prompt` is not in `input_schema` |
| `app_action_audience` | warning | Fewer people can use the target agent than the app |
| `app_category_unknown` | warning | The category is not in `apps.yml` or the default list |
| `app_slug_invalid` | warning | The file name is not a valid app name |
| `apps_yml_invalid` | error | `apps.yml` is not valid YAML, fails the schema or is not at the root |
| `app_folder_not_agent` | warning | An `apps/` file is not in an agent folder. Apps ignores it |
| `access_not_root` | error | `access` in an `agent.yml` that is not the root |

### App commands

```bash
rakerun app new sales-assistant quote-tracker --title "Quote tracker"   # .html starter + .yml with a fresh id
rakerun apps ls --agent sales-assistant                                 # the team apps you can use
rakerun app open app_01JBF3Q8T6ZK2M4N7R9V1X3Y5A                         # print and open the console URL
rakerun app run app_01JBF3Q8T6ZK2M4N7R9V1X3Y5A follow_up --input '{"quote_id":"q_1"}'   # token scope run
```

To share an app as a developer, commit and push (`rakerun deploy`). The CLI never asks to share.

## Machine agents (`mode: machine`)

Beta. Read `rakerun docs machine-agents` before you write `machine.json` or `machine.tools.json`. Start with `rakerun machine new <agent>`.

- `rakerun lint` does not compile a procedure. The push lint compiles it, and a procedure that does not compile fails the deploy of the whole tree.
- There is no `rakerun machine tools pull` yet. Copy each MCP tool contract into `machine.tools.json` by hand.
- End each `rung` list with `person`.
- A machine agent is not a console chat target in this beta. Test it with `rakerun run start` (see [rakerun-runs](../rakerun-runs/SKILL.md#machine-agents)).

## Checklist before `rakerun deploy`

1. `rakerun lint` is clean.
2. Every `${secret:NAME}` is declared under `secrets:` and set: `rakerun secret list`, `rakerun secret set NAME`.
3. Every host that the agent calls is under `network:`, or comes from `_apis`, `mcp.json` or a connector.
4. Every name in `connectors:` is `connected` and granted: `rakerun connector list`. Every name in a `tools:` list is allowed: `rakerun connector tools <name>`.
5. After the deploy, `rakerun agent show <agent>` prints the resolved config, the tools, the missing secrets and the deployments.

## See also

- [rakerun-runs](../rakerun-runs/SKILL.md) to test the agent
- [rakerun-integrations](../rakerun-integrations/SKILL.md) for secrets and connectors
- [rakerun-knowledge](../rakerun-knowledge/SKILL.md) for `_schemas/` and `knowledge/`
- [rakerun-records](../rakerun-records/SKILL.md) for who can open records
- [rakerun-doors](../rakerun-doors/SKILL.md) for front doors, channels and conversations
