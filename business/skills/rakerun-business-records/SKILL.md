---
name: rakerun-business-records
description: |
  Design the records of a CloudRaker Run project with a person who is not a developer: record types and their fields, "Linked to" fields and the direction in which they open records, who can open, change and delete each record type, teams of people, sharing, and a queue where incoming documents wait until they are filed. You write the files, read back the sentences of `npx rakerun lint --explain` and change the files until the person agrees. Use when the person wants to track something new, link records, decide who sees what, add a team, or sort incoming documents.
allowed-tools:
  - Bash(npx rakerun *)
  - Bash(rakerun *)
---

# Records, links and who can open what

The person decides in plain words. You write the files. Save each change as the [rakerun-business](../rakerun-business/SKILL.md) skill says: a change, a check, a try, then a publisher makes it live.

Run `npx rakerun docs` and read the page for your task. The pages match the installed CLI version. Read `npx rakerun docs records-access` before you write an `access` block, a "Linked to" field or a document queue. Read `npx rakerun docs data` for the field types. `npx rakerun docs` is preferred when the installed rakerun has the docs command (0.4.0 or later). Else read the same page at https://docs.cloudraker.com/run/guides/<topic>. The docs are for you. Never read them to the person.

## Words

Never say space, reach, stamp, hop, relation, takes, gives or rows to the person. Say the sentences of `npx rakerun lint --explain` instead. Say record type, "Linked to" field, team and Draft.

## Rules

- A record type is one file, `_schemas/<name>.yml`, at the root of the project. Never change its `name` after the first save. A saved change can add a field, but it cannot remove a field or change its type: add a new field instead.
- An access entry is `members`, `admins` or a team slug. Never put an email in these lists. To open one record to one person, the person shares it.
- Put `takes` on the part of a case (a lab result takes from its intake). Put `gives` on a case that points to a shared record (an intake gives its patient).
- Never put `gives` on a shared record that points back to its cases. One patient would then open every intake of that patient.
- Access through a link stops after one link. Delete never passes through a link.
- With `rows.owner: $creator`, a person who can only read the record type cannot add its records through a link.
- Never save a change to record types, links or access before the person says yes to the access sentences.
- Never invent a team or a person.

## Questions to ask

Ask one question at a time. Use the words of the person for each name.

| Question | What the answer gives |
| --- | --- |
| "What do you keep track of?" | The record types: each thing with its own number, owner or status |
| "What do you need to know about one intake?" | The fields |
| "What names one intake?" | `label_field` |
| "Who works on intakes?" | `read` and `write` |
| "Who can delete them?" | `delete` |
| "Does each person see all intakes, or only their own?" | `rows.owner` or `rows.team` |
| "Who sees all of them?" | `rows.all` |
| "Can people share one intake with a colleague?" | `shares` |
| "Should the people who work on an intake also see its lab results?" | `access: takes` on the `intake` field of the lab result |
| "Should the people who work on an intake also see its patient?" | `access: gives` on the `patient` field of the intake |
| "Through the intake, can they change the lab results, or only read them?" | `access.links` of the lab result: `write` (default), `read` or `none` |

## Read it back

After each change to record types, links or access, run:

```bash
npx rakerun lint --explain
```

Read each sentence to the person, word for word. Leave out the file names in parentheses. When you are signed in, the sentences use the names of the teams. Ask: "Is this right?" Change the files until the person says yes.

When a publisher makes the change live, the dialog lists each record type that more people can open, for example "People who can open intakes can now open patients (412 records)." Ask the person to read that list before they confirm.

## Teams

Teams are groups of people (not Microsoft Teams). An access rule names a team by its slug.

```bash
npx rakerun teams ls                                # slug, name, source, people
npx rakerun teams add "Reception" --slug reception  # admins only
```

- When `teams add` answers `forbidden`, ask the person to ask an admin to add the team in Settings > Teams.
- Admins add people to teams in Settings > Teams. Teams from the company directory show the source `directory`.
- A team that does not exist yet is a warning on a change and an error when the change goes live. Add the team first.

## A queue for documents

When documents come in (by email or by upload) and someone must sort them, make a queue. Read `npx rakerun docs records-access` (Filing queues) for the record type and the `data.file` tool. You write three things: the queue record type, the filing agent and an email front door (`npx rakerun docs doors-yml`).

The filing agent works alone, so its `data` lists decide what it can open. Write its `AGENTS.md` with these steps:

```markdown
# mail-intake

You file the documents that come in by email.

1. For each attachment, add one inbound document with `data.create`: the subject, the sender, the file id and the status `waiting`.
2. Find its intake with `data.query` on intakes: the intake number, or the name of the patient.
3. Call `data.file` with the document, the field `intake`, the id of the intake, your confidence from 0 to 1 and a short reason.
4. When no intake fits, call `flag` to `reception` with the document. Do not guess.
5. Reply with one sentence: the number of documents that you received. Never name an intake, a patient or another record, and never say whether a record exists.
```

- The reply of the filing agent goes to the sender by email, and the sender may not be able to open the intakes. So the reply holds no record data.
- A confident wrong guess can file a document to the wrong case. Tell the person to check the documents that the agent filed alone. A higher `auto_at` sends more documents to a person.
- After the change is live, bind an email address to the door on the Channels page of the console, or with `npx rakerun channel bind email <alias> --door <project>/inbound-mail`.

## Test records

```bash
npx rakerun data schemas <project>                         # the record types and their counts
npx rakerun data records <project> intake --limit 20
npx rakerun data add <project> intake --data '{"number": "INT-0001", "status": "new"}'
```

`data add` needs an admin. Prefer to let the person add records in the console, or an agent through its tools.
