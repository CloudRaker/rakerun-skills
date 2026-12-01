---
name: rakerun-integrations
description: |
  Connect cloudraker.run agents to the outside with the rakerun CLI: secrets and the network allow list, MCP connectors (OAuth, header from a secret or Run identity OIDC, grants), signed OIDC identity on outbound requests, API tokens and scopes, webhook deliveries. Use when an agent needs a credential, a remote MCP server, a token for a caller, or when a webhook delivery failed.
allowed-tools:
  - Bash(rakerun *)
  - Bash(npx rakerun *)
---

# Secrets, connectors, tokens, webhooks

Run `rakerun docs` and read the page for your task. The pages match the installed CLI version. Read `rakerun docs secrets-and-network` before you write `network:` or `secrets:`, `rakerun docs connectors` before you add a connector, and `rakerun docs oidc-identity` before you write an `oidc:` block. Read `rakerun docs events-and-webhooks` to verify a webhook, and `rakerun docs protection-and-previews` for tokens. `rakerun docs` is preferred when your rakerun has the docs command (0.4.0 or later). Else read the same page at https://docs.cloudraker.com/run/guides/<topic>.

## Rules

- An agent never sees a secret value. Write `${secret:NAME}` in a `network:` header template and declare `NAME` under `secrets:`. Never write a value in a file.
- Set values with `rakerun secret set NAME`: the CLI prompts for the value, or reads it on stdin.
- Never ask for a token in chat. Never print a token or write it to the repository.
- Connector writes, logins and grants need the admin role. The OAuth login needs a browser: ask the user to run `rakerun connector connect <name>`.
- Keep only the tools that an agent needs: `--tools` on the connector, or a `tools:` list in `agent.yml`. Each tool definition costs tokens on every step.
- When a run fails with `connector_unavailable`, check `rakerun connector list` first.

## Secrets

```bash
rakerun secret list                                     # name, scope, repo, agent, last used; never a value
rakerun secret set LINEAR_TOKEN                         # value prompted, hidden
printf '%s' "$VALUE" | rakerun secret set LINEAR_TOKEN  # value on stdin
rakerun secret set LINEAR_TOKEN --repo agents           # repo scope
rakerun secret set LINEAR_TOKEN --repo agents --agent linear-triage   # agent scope
rakerun secret rm LINEAR_TOKEN --repo agents
```

## MCP connectors

```bash
rakerun connector list                      # name, url, auth, status, identity, grants
rakerun connector add linear --url https://mcp.linear.app/mcp --auth oauth
rakerun connector add linear --url https://mcp.linear.app/mcp --auth oauth --scopes read,write --client-id <id> --client-secret CLIENT_SECRET_NAME
rakerun connector add internal --url https://mcp.example.com/mcp --auth secret --secret MCP_TOKEN --header Authorization --template 'Bearer {secret}'
rakerun connector add notion --url https://mcp.notion.com/mcp --auth oauth --tools search,fetch   # allowed tools only
rakerun connector connect linear            # opens the OAuth login in the browser; a person finishes it
rakerun connector grant linear              # org-wide
rakerun connector grant linear --repo agents --agent linear-triage
rakerun connector revoke linear --repo agents
rakerun connector disconnect linear
rakerun connector tools linear              # the server tools, and which ones the connector allows
rakerun connector rm linear
```

`rakerun connector add` does not offer a Run identity (OIDC) connector yet. Create it in the console: **Add connector**, auth **Run identity (OIDC)**, optional audience.

## Tokens

```bash
rakerun token create --name ci --scopes run,read   # opens the /cli page, saves the crk_ key as the profile "ci"
rakerun token list                                 # prints the URL of the Dash page of API keys
```

- `rakerun token create` saves the key as a local profile and prints only a hint. It cannot set an agent list.
- Only an organization admin can create a key. Dash holds the other key actions: the list of keys, revocation, an agent list and an expiry (`https://app.cloudraker.com/api-keys`). `rakerun token revoke` only prints this URL and exits with code 2.
- Scopes: `run` (start and turns), `read` (runs and events), `cancel`, `git` (push and clone), `secrets` (the `/_secrets` API), `admin` (the console API as an admin: secrets, connectors, data writes), `preview` (preview hosts), `act_as` (`x-run-as`).
- The CLI needs `admin` for writes and `read` for reads. A caller of an agent needs `run` and `read`. Give a CI job only the scopes that it needs. Never paste a token into a repo file or a chat message.
- When stdout is not a terminal, or with `--non-interactive`, `token create` prints NDJSON events and exits with code 2 when it needs an answer. The last event (`needs_answer`) names the missing flag and gives the next command in `next`.

## Webhooks

```bash
rakerun webhook list --status failed --limit 50     # run, event type, url, attempt, status, http status, next try
rakerun webhook retry run_01… --event evt_01… --url https://ops.example.com/hooks
```
