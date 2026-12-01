---
name: rakerun-records
description: |
  Decide who can open, change and delete the records of a cloudraker.run project: the access block of _schemas files (table rules, row rules, shares), relation fields that link records and pass access in one direction (takes, gives, access.links, one link and no further), people teams, the three roles (admin, builder, member), filing queues with data.file, and rakerun lint --explain. Use when the user wants records that link to each other, wants to control who sees or changes records, or receives documents that an agent must file into cases.
allowed-tools:
  - Bash(rakerun *)
  - Bash(npx rakerun *)
---

# Records: who can open what

Run `rakerun docs` and read the page for your task. The pages match the installed CLI version. Read `rakerun docs records-access` before you write an `access` block, a relation field or a filing queue. Read `rakerun docs data` for field types and `data:` grants, and `rakerun docs environments` before a `_schemas/` change in a project with environments. `rakerun docs` is preferred when your rakerun has the docs command (0.4.0 or later). Else read the same page at https://docs.cloudraker.com/run/guides/<topic>.

## Rules

- A rule change goes live with a push to the default branch, or with **Make it live** in the console. A Draft or another branch never changes live access.
- An access entry is `members`, `admins` or a team slug. Never an email: to add one person, share one record.
- Access through a link stops after one link. Tell the user: "Access through a link stops there. It does not continue to other links."
- Never put `gives` on a shared record that points back to its cases. One patient would then open every intake of that patient.
- Do not use `$creator` on a record type when people who can only read it must add its records through a link.
- Never invent a team or a person. Never add `admins` to a rule only for a test.
- Before each deploy that changes `_schemas/`, read the sentences of `rakerun lint --explain` to the user, word for word. Ask whether they are right. Change the files until the user agrees.

## The order of work

1. Ask the questions below, one at a time, in plain words.
2. Write each `_schemas/<name>.yml`: the fields, the relation fields and the `access` block.
3. Check the teams that the rules name: `rakerun teams ls`. Add a missing team with `rakerun teams add` when the user confirms it.
4. Give each agent its `data:` grants. Add `triggers.chat` with an `audience` to the agents that people call from the console.
5. Run `rakerun lint --explain` and read the sentences to the user.
6. Deploy. Test the access on a development project (see [Test the access](#test-the-access)).

## Questions to ask

| Question | Gives |
| --- | --- |
| "Who works on claims?" | `read` and `write` |
| "Who can delete them?" | `delete` (default: admins) |
| "Does each person see all of them, or only their own?" | `rows.owner` or `rows.team` |
| "Who sees all of them?" | `rows.all` (default: admins) |
| "Can people share one claim with a colleague?" | `shares` (default `read`) |
| "Should the people of an intake also see its lab results?" | `access: takes` on the `intake` field of the lab result (the child) |
| "Should the people of an intake also see its patient?" | `access: gives` on the `patient` field of the intake |
| "Through a link, can people change appointments, or only read them?" | `access.links` of appointments |
| "Do documents come in that someone must file into a case?" | A filing queue (`rakerun docs records-access`, Filing queues) |

For a filing agent, write `AGENTS.md` so that it adds one document record for each attachment, finds the case with `data_query`, calls `data_file` with a confidence and a reason, and calls `flag` for the queue team when no case matches. Tell the user to check **Filed automatically** on the Records screen of the queue. Raise `auto_at` for sensitive cases.

## Teams

```bash
rakerun teams ls                                     # slug, name, source, people, deleted teams
rakerun teams add "Claims West" --slug claims-west   # token scope admin; without --slug, Run makes one
```

- Add the teams before the live push: a live push fails with `schema_access_team_unknown`. A push to another branch only warns.
- `teams add` adds no people. An admin adds people with **Add a person** in **Settings > Teams** of the console, or picks a directory group there.
- `teams add` answers "Only an admin can add a team." for a token without the `admin` scope. Then ask an admin to add the team in the console.

## Explain the access: `rakerun lint --explain`

```bash
rakerun lint --explain          # the issues, then who can open each record type
rakerun lint --explain --json   # adds "explain": [{ table, label, path, sentences }]
```

- `rakerun lint --explain`, the console and the make-live dialog use the same sentences.
- Logged in, the sentences give the team names. Logged out, they give the slugs as words, and the CLI makes no call.
- For each lint rule in the result, `--explain` also prints a one-line fix and the docs topic to read.

## Test the access

- The rules and the links of the live project decide. A preview does not sync `_schemas`, and a link that only a branch or a Draft declares passes nothing there. So test on a development project: see [rakerun-projects](../rakerun-projects/SKILL.md#environments).
- `rakerun data add` acts as an admin with no email and no teams. It adds a record only when `write` names `admins` or `members`, and `rows.all` too when the record type has `rows`. Else it answers 403, for example "You cannot add lab results." Do not add `admins` to the rules only for a test. Add test records in one of these ways:
  - A person of the team adds them on the Records screen of the development project. This also tests the rules of that person.
  - A run of an agent with a `data.write` grant on the record type: `rakerun run start <agent> --repo <dev project> --input "Add a lab result 'Blood test' to intake INT-1" --stream`. A run that a token starts acts as the agent, so its `data` grant decides.
- A relation value is a record id, for example `{"title": "Blood test", "intake": "<intake id>"}`. A value with more than 50 ids is a write error: "Patients takes at most 50 records."
- After a change of links, a list can take a few seconds to show a record. A record page decides at once. **Who can open this** on the record page must agree with the sentences of `rakerun lint --explain`.

## See also

- [rakerun-knowledge](../rakerun-knowledge/SKILL.md) for field types, `data:` grants and the `rakerun data` commands
- [rakerun-agents](../rakerun-agents/SKILL.md) for the `flag` tool and runs on one record
- [rakerun-doors](../rakerun-doors/SKILL.md) for the email front door of a filing agent
