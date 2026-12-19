# ResolveOS

A set of plain markdown files that tells an AI assistant how to run a project like a disciplined product team.

I built it because AI engineers are fast and confident, and both of those things make scope drift. ResolveOS gives the assistant roles, rules and templates, so it works out where a project stands before it changes anything.

## What's inside

| Folder | Contents |
|---|---|
| `00-system` | Entrypoint, operating principles, file standards |
| `01-context` | How the assistant loads context, and what it does when context is missing |
| `02-roles` | Strategic Product Director, Product Manager, Business Analyst, Technical Strategy Lead, Implementation Engineer, QA Tester |
| `03-skills` | Ticket writing, acceptance criteria, completion reporting, implementation review, requirement traceability, dependency management, information architecture, feedback processing |
| `04-templates` | Decision log, ticket context, completion report, blocker report, chat handoff, briefing, role prompt |
| `05-workflows` | Project initiation, feedback to ticket, ticket to implementation, review loop |
| `06-governance` | Source of truth rules, duplication control, readiness checks, architecture decisions |

## Use it

Point any AI tool that reads GitHub at this repo and tell it:

```text
Use this repository as the ResolveOS source.
Always begin by reading and following 00-system/resolveos-entrypoint.md.
If you cannot load it, stop and say so.
```

No GitHub access? Upload the files in `chatgpt-project-export/` instead.

## The rules that matter most

The assistant preserves the current state of a project before it recommends a change.
It never creates a second planning system next to the one you already have.
Every implementation ends with a completion report: what changed, how it was checked, and what was not done.

Built by [Simeon Fabowale-Makinde](https://simeonfab.com).
