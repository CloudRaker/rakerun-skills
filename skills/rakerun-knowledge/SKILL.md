---
name: rakerun-knowledge
description: |
  Give cloudraker.run agents memory and reference material: Structured Memory (typed records from _schemas/ files with relation fields, the data: grant, the data.* tools, records from the rakerun CLI) and knowledge folders (Markdown under knowledge/ with knowledge: grants and the search and read tools). Use when an agent must store records, read records another agent wrote, or answer from documents in the repo.
allowed-tools:
  - Bash(rakerun *)
  - Bash(npx rakerun *)
---

# Structured Memory and knowledge

Run `rakerun docs` and read the page for your task. The pages match the installed CLI version. Read `rakerun docs data` before you write a `_schemas/` file or a `data:` grant, and `rakerun docs knowledge` before you write `knowledge/` files or a `knowledge:` grant. Who can open records is in `rakerun docs records-access` (see [rakerun-records](../rakerun-records/SKILL.md)). `rakerun docs` is preferred when your rakerun has the docs command (0.4.0 or later). Else read the same page at https://docs.cloudraker.com/run/guides/<topic>.

## Rules

- Records belong to the org, not the agent. Two agents on the same schema see the same records.
- A push can add a field. It cannot remove or retype one (`schema_breaking`): add a new field instead. `rakerun lint --repo <name>` checks this against the live tree before you deploy.
- Say in `AGENTS.md` when to write, for example: "Upsert one `lead` record per qualified email."
- Say in `AGENTS.md` when to search, for example: "Use knowledge_search for any pricing question and quote the heading."
- Prefer agent tools to write records. Use `rakerun data add` for seed and test data only.
- Write knowledge for search: one topic per file, `#` to `###` headings and a front matter `title`.

## Records from the CLI

```bash
rakerun data schemas agents                       # name, status (draft | stable | archived), records, pull request
rakerun data records agents lead --limit 50       # a table, one column per field
rakerun data records agents lead --json | jq '.records[] | select(.data.stage == "qualified")'
rakerun data add agents lead --data '{"email": "a@b.co", "score": 3}'
rakerun data update agents lead <id> --data '{"stage": "qualified"}'
rakerun data rm agents lead <id>
rakerun data merge agents lead                    # merge a draft schema now
rakerun data archive agents lead                  # close the draft; records archived
rakerun data drop agents lead                     # delete an archived schema and its records, for good
```

Writes need the admin scope. The CLI acts as an admin with no email and no teams, so the access rules apply to it too. `data add` works only on a schema whose `write` names `admins` or `members` (see [rakerun-records](../rakerun-records/SKILL.md#test-the-access)).

## Knowledge

`rakerun agent show <agent>` prints the knowledge grants. The console agent page shows the index status (`indexed`, `pending`, `failed`, `credits_exhausted`).
