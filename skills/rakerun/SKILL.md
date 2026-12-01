---
name: rakerun
description: |
  Any task on cloudraker.run through the rakerun CLI: create a project of agents from templates, write or change an agent (AGENTS.md and agent.yml), deploy it as an HTTPS endpoint, run it and stream the answer, put it in front of people with a front door (web chat, phone, email, Slack, Teams), manage secrets, MCP connectors, tokens, webhooks, Structured Memory records, who can open them (linked records, teams, roles, filing queues) and knowledge folders. Use whenever the user wants to build, deploy, run or operate agents on CloudRaker Run.
allowed-tools:
  - Bash(rakerun *)
  - Bash(npx rakerun *)
---

# rakerun

`rakerun` is the CLI of cloudraker.run: headless agents from a git repo. Each folder with an `AGENTS.md` is an agent. A push deploys every agent of the repo at `POST https://{org}.cloudraker.run/{repo}/{agent}`. The console is at https://run.cloudraker.com.

## Read the docs first

Run `rakerun docs` and read the page for your task. The pages match the installed CLI version. `rakerun docs` prints an index ("to do this, read this page"). `rakerun docs <topic>` prints one page, for example `rakerun docs agent-yml` before you write `agent.yml`, or `rakerun docs doors-yml` before you write a front door.

`rakerun docs` is preferred when your rakerun has the docs command (0.4.0 or later). Else read the same page at https://docs.cloudraker.com/run/guides/<topic>. The skills give the rules and the commands. The docs pages give the keys and the details.

## Install and log in

```bash
npm install -g rakerun          # or prefix every command with: npx rakerun
rakerun --version
rakerun login --org acme        # existing org: browser sign-in, approve on the page, done
rakerun start                   # no org yet: sign-up, org, token, first project, deploy
rakerun whoami
```

**With an onboarding session:** the user pasted a prompt with a session link ("Copy prompt" in the console or the sign-up). Send a GET request to the link and follow its steps. The sign-in is `rakerun login --session <id>`: it waits until the user selects Connect on the page of the link, then stores the login and prints no token. The session sets up Run, Paperwork or both. The login key also works for the Paperwork commands on API v2 (`rakerun paperwork <command> --json`, `rakerun jobs <command>`). See [rakerun-onboarding](../rakerun-onboarding/SKILL.md).

`login` and `start` need a sign-in in the browser. Pick the path by where you run:

**On the user's computer** (a terminal, a local agent): run `rakerun login --org <slug> --wait` yourself, in the background. It opens the console in a tab and waits on a loopback port. Your output shows a link and a code. Tell the user: "open <link> and click Connect when the page shows <code>". Keep the command running until it ends. `rakerun start --wait --name <project> --templates <id,id>` answers the prompts, so no terminal input is needed.

**Not on the user's computer** (a cloud agent, a sandbox, a container, CI): the browser cannot reach your loopback port and nobody can type at your prompt. Never use `--wait` there: nobody can approve on your port. Do this instead, in three steps:

1. Use a protected credential input if the environment provides one. Never ask for a token in chat.
2. If no protected input exists, ask the user to run the CLI on their own computer. Do not retry or poll for credentials.
3. In CI, pass a token from the secret store to `rakerun login --base-url https://<org>.<domain> --token -` through stdin.

The `/cli` line contains a token with every scope of the org. Never print it or write it to the repository. The user can revoke it on the console **Tokens** screen. Use only the scopes that a CI job needs, such as `run,read`. `--paste` is for a person on a remote shell. Paste the line directly into the waiting terminal, never into chat.

Profiles: one per org host in `~/.config/rakerun/config.json`. `rakerun profile list`, `rakerun profile use <name>`, `--profile <name>` on any command. `--base-url https://acme.cloudraker.run` targets another host. Verify auth with `rakerun repo list`. An `unauthorized` error means: run `rakerun login` again.

## Commands that prompt (`--non-interactive`)

`login`, `start`, `new` and `token create` can prompt. With `--non-interactive`, or when stdout is not a terminal (your tool reads it), they never prompt. They print NDJSON events on stdout instead. A piped stdin without the flag still answers the prompts, one line each. A browser sign-in also prints an `open_url` event with the link and the code. Exit code 2 means "the command needs an answer". The last event, `{"type":"needs_answer",...}`, names the missing flag and gives the full next command in `next`. Read it, get the answer, and run `next`. When `next` needs a token, follow the sign-in rules above. Never ask for the token in chat.

## Early access and the waitlist

CloudRaker Run is in early access. An organization without access is waitlisted. A waitlisted org can sign up, do the onboarding, create projects, import templates and deploy agents. It cannot run them: every run and turn answers `403 run_access_required`. The CLI then prints the waitlist message, not the raw error.

```bash
rakerun access                         # granted or waitlisted, for the org of the profile
rakerun access redeem RUN-ABCD-EFGH    # redeem an access code; runs open at once
```

- Do not retry a run that answers `run_access_required`. Tell the user that the agents are saved and deployed, and that runs start when the org has access.
- Ask the user for an access code. Never guess one. A code looks like `RUN-XXXX-XXXX`.
- Redeem errors: the code is not valid, has expired, or has no uses left; too many attempts (wait one minute); or access could not be turned on (the code stays unused, try again later).
- For faster access, the user writes to support@cloudraker.com or opens the chat in the console.

## The loop

```bash
rakerun new my-agents --template linear-triage   # repo on the platform, folder here, git, remote
cd my-agents
rakerun docs agent-yml                           # the keys, for the installed CLI version
# edit linear-triage/AGENTS.md and linear-triage/agent.yml
rakerun lint                                     # the push lint, locally: rule, file, line
rakerun deploy -m "triage: ask for a repro"      # commit everything, push, deploy log
rakerun run start linear-triage --input "Triage EGR-123" --stream
```

To try changes before you ship, run `rakerun dev <agent>`: it lints and pushes each saved change to a personal preview branch, and opens a chat with the agent there (see [rakerun-projects](../rakerun-projects/SKILL.md)).

One lint error rejects the whole push. Fix the file that it names and deploy again. `rakerun lint --explain` prints a one-line fix and the docs topic for each rule in the result.

## Where each task goes

| Task | Skill |
| --- | --- |
| New project, templates, lint, deploy, repo, previews, rollback, environments | [rakerun-projects](../rakerun-projects/SKILL.md) |
| Write or change an agent: prompt, `agent.yml`, triggers, tools, apps, machine agents | [rakerun-agents](../rakerun-agents/SKILL.md) |
| Web chat, phone, email, Slack, Teams: front doors, bindings, embed keys, conversations | [rakerun-doors](../rakerun-doors/SKILL.md) |
| Start, stream, turns, history, trace, cancel, evals | [rakerun-runs](../rakerun-runs/SKILL.md) |
| Secrets, `network:`, OIDC identity, MCP connectors, tokens, webhooks | [rakerun-integrations](../rakerun-integrations/SKILL.md) |
| Structured Memory records and schemas, `knowledge/` folders | [rakerun-knowledge](../rakerun-knowledge/SKILL.md) |
| Who can open records: `access`, linked records, teams, roles, filing queues, `rakerun lint --explain` | [rakerun-records](../rakerun-records/SKILL.md) |
| Set up a new organization, the onboarding checklist | [rakerun-onboarding](../rakerun-onboarding/SKILL.md) |

## Rules that hold everywhere

- **A folder with `AGENTS.md` is an agent.**
- **Ship with `rakerun deploy`, or `rakerun push <env>` for an environment.** Run `rakerun lint` before every deploy.
- **Never write a secret value into the repo.** Write `${secret:NAME}` and `rakerun secret set NAME` (value prompted or on stdin). A push with a value fails with `secret_value`.
- **Channels live in front doors**, `doors/{name}.yml`, never in `agent.yml`.
- **Never edit a token.** `rakerun token create` saves the key as a local profile and prints only a hint. A key for another system comes from the API keys page of Dash (`https://app.cloudraker.com/api-keys`). Dash shows a live key once. Store it where the user asks, never in the repo.
- **`--json` on every command** gives the raw API answer. Use it when you need ids.
- **Exit codes:** 0 ok, 1 API or runtime error, 2 usage or "needs an answer". The message names the API error code (`not_found`, `forbidden`, `invalid_body` with details).
- The CLI never edits agent files. You do, in the repo, then `rakerun deploy`.
