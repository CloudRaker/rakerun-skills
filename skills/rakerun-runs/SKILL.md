---
name: rakerun-runs
description: |
  Run cloudraker.run agents from the rakerun CLI: start a run with text or JSON input, stream the events, send turns and answers, list and filter the history, read a run, its trace and its messages, cancel. Explains runs against conversations, how to run, answer and debug a machine agent (mode: machine), and how to run eval cases with tool stubs (rakerun eval). Use when the user wants to test, call or debug an agent.
allowed-tools:
  - Bash(rakerun *)
  - Bash(npx rakerun *)
---

# Runs

Run `rakerun docs` and read the page for your task. The pages match the installed CLI version. Read `rakerun docs events-and-webhooks` for the event types and run states, `rakerun docs errors` for each failure code, `rakerun docs files` for file inputs, and `rakerun docs machine-agents` for machine runs. Read `rakerun docs conversations` and `rakerun docs front-doors` for runs against conversations. `rakerun docs` is preferred when your rakerun has the docs command (0.4.0 or later). Else read the same page at https://docs.cloudraker.com/run/guides/<topic>.

## Rules

- Stream, do not poll: `--stream` prints the events as they arrive and ends on the terminal event.
- Test a door with `rakerun conversation start --door <repo>/<name> ... --stream`, not with `run start` (see [rakerun-doors](../rakerun-doors/SKILL.md)).
- Read the trace first on a failed run: the failing span carries the error.
- `run_access_required` (403): the org is on the waitlist. Do not retry. `insufficient_ai_credits` (402): the AI wallet is empty. Do not retry: send the user to the console Billing page.
- An agent that is only on a branch needs `--repo` and `--branch`.

## Start and stream

```bash
rakerun run start linear-triage --input "Triage EGR-123" --stream
echo '{"ticket": "EGR-123"}' | rakerun run start linear-triage --stream     # JSON on stdin
rakerun run start linear-triage --data '{"ticket": "EGR-123"}'             # 202, prints the run id
rakerun run start triage --repo agents --branch try-it --stream            # a repo-qualified agent on a preview
rakerun run stream run_01…                                                 # follow later, replays from the first event
```

`--stream` prints `message` text as is, `· progress` on stderr, `✓ completed` with the `done` result as JSON, `✗ failed: <code>: <message>`, and a `?` question with its id, its answers and the command that answers it. A lead agent also prints its run tree on stderr: `→ delegated to <agent> (<run>)`, `← <agent>: <status> <summary>`, `✉ to <agent>: <text>` and `✉ from <agent>: <text>`. `--json` prints one raw event envelope per line.

### Files

```bash
rakerun run start ap/invoice-intake --file invoice.pdf --stream                        # a local file, max 5 MB
rakerun run start ap/invoice-intake --file a.pdf --file b.pdf --input "Compare these"  # several files
rakerun run start ap/invoice-intake --file-url https://example.com/scan.pdf            # the run fetches it, max 16 MB
rakerun run start ap/invoice-intake --file-id file_01…                                 # a file of an earlier run
rakerun run turn run_01… --file po.pdf --input "Here is the PO" --stream
```

Repeat the flags for up to 20 files. With files, `--input` is optional. The CLI sets the name from the file name and the content type from the extension. All `--file` files of one command must stay under about 11 MB together. For a bigger file, use `--file-url`.

## Turns

```bash
rakerun run turn run_01… --input "Yes, close it" --stream
rakerun run show run_01…                                    # a waiting run: its open interactions, ids and options
rakerun run answer run_01… blue                             # answer the open interaction: a number, a label or free text
rakerun run answer run_01… --data '{"amount": 120}'         # a JSON answer
rakerun run answer run_01… --interaction q_7 2              # one of several open interactions: option 2
```

`run answer` stops with an error, and sends nothing, when the run has no open interaction, or when the value is no option and the interaction takes no free text. With several open interactions it needs `--interaction`. An API key never decides an approval or a connect request: the CLI shows where a person does it (the Inbox of CloudRaker Run, or the connect link). Give that to the user. The stream of a turn ends at `turn.completed`.

## History and debug

```bash
rakerun run list --agent linear-triage --status failed --from 2026-10-01T00:00:00Z
rakerun run list --cursor <next cursor>     # printed at the end of a page
rakerun run list --root-only                 # no child runs
rakerun run children run_01…                 # the child runs of one run
rakerun run show run_01…                     # status, turn, deployment sha, usage, result, error, open question
rakerun run trace run_01…                    # spans: run, turn, model, tool
rakerun run messages run_01…                 # the transcript per turn
rakerun run show run_01… --json | jq .usage  # tokens, model steps, code calls, egress, credits
rakerun run cancel run_01…
```

Common fixes: `secret_missing` needs `rakerun secret set NAME`. `egress_denied` means that the host is not under `network:`. `connector_unavailable` means that `rakerun connector list` shows the connector missing, not granted or not `connected`.

## Evals

Read `rakerun docs evals` for the case format (`_evals/<name>.yml`), the stub rules and each assertion.

```bash
rakerun eval --list                                  # the cases, no run
rakerun eval --branch try-it                         # each case on the preview of the branch
rakerun eval _evals/refund.yml --repeat 5            # a pass rate for a case that is not stable
rakerun eval --tag smoke --junit junit.xml --json    # CI: NDJSON events and a JUnit file
```

- Stubs need a key with the `stubs` scope, and a preview also needs `preview`. Exit code 2 with `stubs_scope_required`: ask the user for that key. Do not remove the stubs.
- Exit code 1 is a gate failure. Read the failed assertions, then `rakerun run messages <run id>` of that case. A soft failure fails only with `--strict`.

## Machine agents

```bash
rakerun run start ap/invoice-intake --input "File this invoice" --stream             # input is user_message
rakerun run start ap/invoice-intake --data '{"vendor": "Acme", "po": "PO-7"}' --stream # each key is a procedure input
rakerun run answer run_01… billing                                                   # answer an ask step (mq_<seq>)
rakerun run turn run_01… --input "Here is the PO number: PO-7"                       # input for an await step
```

- The console does not list a machine agent as a chat target in this beta.
- Each tool call of the Machine is one `run.progress` work row (call id `mc_<seq>`) and one tool span.
- Check `result.outcome`: a refused claim is a completed run.
- `machine_tools_changed`: copy the new contract into `machine.tools.json` and deploy again.
- `rakerun run cancel` stops the Machine, but a done write is not undone. The trace lists the calls that ran.

## From code

An integration calls `POST https://{org}.cloudraker.run/{repo}/{agent}` with a `run`-scoped `crk_` key (`rakerun docs quickstart`). Create that key on the API keys page of Dash (`https://app.cloudraker.com/api-keys`):

- Select the Live environment, because Run refuses a test key.
- Select only the scopes `run` and `read`.
- Give the agent list as full paths, one on each line (`{repo}/{agent}`). An empty list allows every agent. You cannot change the list after you create the key.
- Dash shows the value of a live key once. Put it in the secrets manager of the integration.

`rakerun token create --name <name> --scopes run,read` is only for a CLI profile on the same computer. It saves the key as the profile `<name>` and prints only a hint, not the value.
