---
name: rakerun-projects
description: |
  Create and ship a cloudraker.run project with the rakerun CLI: new project, template catalog and import, local lint, try changes on a preview with rakerun dev (watch, lint, push, chat), deploy (commit and push with the deploy log), environments (one project each for development, staging and production, env add, env list, push and the GitHub Action), repos, base paths, branch previews and rollbacks. Use when the user wants to start a project, add a template agent, deploy changes, or push one tree to several environments.
allowed-tools:
  - Bash(rakerun *)
  - Bash(npx rakerun *)
  - Bash(git *)
---

# Projects: new, template, lint, deploy, environments

Run `rakerun docs` and read the page for your task. The pages match the installed CLI version. Read `rakerun docs environments` before you set up development, staging and production, a GitHub Action or a trust. Read `rakerun docs repo-layout` for the push lint and deployments, and `rakerun docs protection-and-previews` for previews. `rakerun docs` is preferred when your rakerun has the docs command (0.4.0 or later). Else read the same page at https://docs.cloudraker.com/run/guides/<topic>.

## Rules

- `rakerun deploy` (or `rakerun push <env>` for an environment) is the only way to ship. Run `rakerun lint` before every deploy.
- The push is the deploy: every agent of the repo, or none. One lint error rejects the whole push. Fix the file and the line that it names.
- The first branch that a project gets becomes its live branch. So deploy the starter of `rakerun new` on `main` first, then make a branch. `deploy` and `push` refuse the first push of another branch ("<project> has no branch yet", exit 2).
- `rakerun new` makes no commit. If the folder has no `main`, `git switch -c main` copies the current branch, and its deploy makes all of it live, `_schemas` too. Do that only when the user agrees.
- Push to a production environment only when the user asks.
- Never add `--force` unless the user asks. A refused push with "has commits that your branch does not have" usually means a Draft was made live in the console: run `git pull <env> <branch>`, then push again.
- Tell the user before you push a `_schemas/` change to one environment only. Table definitions are shared by every project of the org.
- Test on the dev project, never on a branch of production.
- Prefer a template over a blank agent: edit the prompt and the `agent.yml` of a working agent.

## New project and templates

```bash
rakerun new my-agents                          # starter agent in hello/
rakerun new my-agents --template linear-triage # one template agent instead
rakerun new my-agents ./agents-dir             # another folder name
rakerun repo clone <name> [dir]                # an existing repo
rakerun repo list                              # name, base path, agent count, URL
rakerun template list --category finance
rakerun template show invoice-extractor        # files, what it does, connectors it needs
rakerun template import invoice-extractor      # writes invoice-extractor/ into the current project
rakerun template import invoice-extractor --folder invoices --dir ./my-agents
```

`new` creates the repo on the platform, the folder, `git init -b main`, the `origin` remote at `https://{org}.cloudraker.run/_git/{name}` and the git credential helper. Nothing deploys until `rakerun deploy`. A repo name matches `[A-Za-z0-9][A-Za-z0-9._-]{0,99}`.

Import refuses an existing folder. A template with a phone, email or Slack channel also writes a front door to `doors/<id>.yml` and refuses an existing door file. The door names the agent by the template id: with `--folder`, change `entry` in the door file. After an import, read the `AGENTS.md`, set the secrets and connectors that `rakerun template show` lists, then deploy.

## Lint and deploy

```bash
rakerun lint                         # the current folder
rakerun lint --repo my-agents        # also checks _schemas changes against the live tree
rakerun lint --explain               # who can open each record type, and a fix and a docs topic per rule
rakerun deploy -m "refund reviewer"  # lint, git add -A, commit, push, deploy log
rakerun repo redeploy <name> --sha <40 hex>   # rollback: deploy an older commit, branch head unchanged
```

Lint prints `error|warning  path:line  rule  message`, then `N agent(s), N door(s), N error(s), N warning(s)`. Exit 1 on an error. `deploy` prints `deployed N agent(s) at <sha>`, or a preview host `https://<branch>--<org>.cloudraker.run` on another branch. Nothing new prints `main is up to date.`

`deploy` needs an `origin` at `https://{org}.cloudraker.run/_git/{name}`. When `origin` is GitHub or another git host, use environments and `rakerun push`.

## Try changes on a preview: rakerun dev

Read the `dev` entry of `rakerun --help` and `rakerun docs quickstart`.

```bash
rakerun dev hello                          # watch, lint, push to dev/<user>, chat with hello
rakerun dev hello --branch dev/refunds     # another preview branch
printf 'Triage EGR-123\n' | rakerun dev hello --no-ui --non-interactive   # a coding agent: NDJSON
```

- `dev` is not a deploy. It pushes to a preview branch only. It never changes the working branch, the index or HEAD, so commit and `rakerun deploy` as usual to ship.
- A lint error pushes nothing. Fix the file and save again.
- `--no-ui`: wait for the `ready` event (or the `ready:` line), then send one prompt per stdin line. Read `run_event` events for the reply. The end of stdin stops the command.
- A run uses the deployment that was live at its start. After a redeploy, send `/new` for a new run.
- Exit code 2 with "no preview scope": ask the user for a key with the scopes `git,run,read,cancel,preview`. Do not remove the scope check.
- A preview has no schedules, no front doors and no schema sync, and it reads the live knowledge index and the live vault.

## Environments

```bash
rakerun repo create acme-agents-dev           # once per environment (admin scope)
rakerun env add dev acme-agents-dev           # git remote "dev" with the rakerun credential helper
git commit -am "triage: ask for a repro"      # push sends the last commit only
rakerun push dev --branch main                # the first push of a project: main, and it goes live
rakerun push dev                              # lint HEAD, push it, print the deploy log
rakerun env list                              # each environment with its live SHA
```

`env add` needs `rakerun` on `PATH`. With `npx rakerun` only, ask the user to run `npm install -g rakerun`. Name the project in run commands: `rakerun run start triage --repo acme-agents-dev`.

## Base paths

`rakerun repo create <name> --base-path <path>` sets the base path at creation. The console repo settings change it later.
