# Knowledge Base — Filing Rules

This repo is a personal knowledge base. It is filled through conversation: the user asks
questions and describes problems, and the substance of those discussions is written down here
as structured, named, cross-linked notes.

**This repo is the source of truth.** Claude's memory directory holds only a pointer to it.

There are two protocols, and **recall comes first**. Never answer from memory alone when the
vault might already know something.

## Recall protocol — before answering anything

Run this before responding to any substantive question or problem. Not after. Not "if it seems
relevant." Before.

1. **Read `INDEX.md`.** It is the map of everything in the vault and is kept small enough to read
   in full. Do this once per session, at the first substantive question.
2. **Grep for the subject** and its likely synonyms across the vault:
   ```
   grep -ril "<term>" --include='*.md' .
   ```
   Search entity names, error strings, hostnames, and tool names — not just the topic phrase.
3. **Read the notes that match**, plus anything they `[[link]]` to that looks relevant. Follow
   links one hop; the linked entity note often holds the context the topic note assumes.
4. **Answer using what you found**, and say what you drew on: `Per [[met-prod-db]] and the
   2026-07-29 incident note…`. If the vault contradicts your own assumption, the vault wins —
   flag the contradiction rather than quietly overriding it.
5. **If the vault has nothing**, say so in a few words (`Nothing in the vault on this yet`) and
   answer from general knowledge. Then capture the answer, per the protocol below.

Notes record what was true when written. If a note names a file, host, version, or setting,
**verify it still holds** before recommending action on it — and if it has drifted, update the
note as part of the same response.

Read `TAXONOMY.md` before filing anything.

## Capture protocol

After a substantive exchange — a problem worked through, a decision reached, an explanation that
took real effort, a named entity introduced — do this:

1. **Check for an existing note first.** Grep the vault for the subject and its synonyms. If a
   note already covers it, edit that note and bump `updated:` rather than creating a
   near-duplicate. Update over duplicate, always.
2. **Announce it in one line** as you write: the path, the category, and the wikilinks it
   creates. One line, not a summary of the note.
3. **Write the note** using the matching template from `_templates/`.
4. **Create any missing entity stubs** it links to (see the proper-names rule below).
5. **Add the row to `INDEX.md`** under the right type heading.

Announcement format:

```
→ problems/2026-07-29-met-prod-mysql-connection-exhaustion.md
  category: databases/mysql · links: [[met-prod-db]] [[afinium]]
```

The user can redirect at any point. If they say to file it differently, move it and fix the links.

### Do not capture

- Trivia, throwaway shell commands, one-off lookups
- Anything already recorded in a repo, git history, or a CLAUDE.md elsewhere
- Content that only matters to the current conversation
- Speculation. If the discussion did not settle something, either leave it out or write it under
  an explicit "Open questions" heading marked as unresolved.

### Never invent facts

If a note has a section you do not actually have information for, leave the heading with nothing
under it, or write `_unknown_`. An empty heading is useful — it shows what is missing. A plausible
guess presented as fact poisons the vault, because six months from now nobody can tell the
difference.

When a fact comes from somewhere specific, say where in the note.

## The proper-names rule

When a person, client, project, or named system comes up substantively, it gets its own note — a
two-line stub is acceptable — and every mention of it elsewhere becomes a `[[wikilink]]`.

**Never write a bare name in a note body where a link would do.** This is what makes the vault
navigable later: opening `[[afinium]]` should show everything that touches it.

A link to a note that does not exist yet is fine and encouraged. It marks work to do, not an error.

## Structure

| Folder | Holds | Filename pattern | Example |
|---|---|---|---|
| `topics/` | How things work — explanations, architecture, behavior | `kebab-subject.md` | `postgres-connection-pooling.md` |
| `problems/` | Incidents, bugs, debugging sessions | `YYYY-MM-DD-kebab-slug.md` | `2026-07-29-met-prod-disk-full.md` |
| `decisions/` | Why X over Y, ADR-style | `adr-NNNN-kebab-slug.md` | `adr-0001-markdown-vault.md` |
| `people/` | Named humans | `firstname-lastname.md` | `kaio-magalhaes.md` |
| `orgs/` | Companies — our entities, parents, vendors, clients | `kebab-name.md` | `carbon.md` |
| `projects/` | Products, engagements, initiatives | `kebab-name.md` | `afinium.md` |
| `systems/` | Named servers, services, databases | `kebab-hostname.md` | `met-prod-db.md` |
| `references/` | Pointers to external docs, dashboards, tickets | `kebab-name.md` | `grafana-monitoring-stack.md` |

Filenames are lowercase kebab-case, ASCII only, and are the wikilink target: `[[met-prod-db]]`.

**Do not rename a file casually.** The filename is the link target — renaming means finding and
fixing every inbound `[[link]]` and the `INDEX.md` row. If a rename is genuinely needed, do the
full sweep in the same change.

ADR numbers are sequential and never reused. Check the highest existing number before assigning.

## Frontmatter

Every note carries these keys:

```yaml
---
title: Postgres connection pooling      # human sentence case
type: topic                             # topic|problem|decision|person|project|system|reference
category: databases/postgres            # must exist in TAXONOMY.md
tags: [performance, pgbouncer]
projects: [afinium]                     # entity links, may be empty
created: 2026-07-29
updated: 2026-07-29
---
```

Type-specific additions:

- **problem** — `status: open|resolved|mitigated`, `severity: low|medium|high`, `systems: [...]`
- **decision** — `status: proposed|accepted|superseded`, `supersedes:`, `deciders: [...]`
- **person** — `org:`, `role:`, `projects: [...]`
- **project** — `client:`, `status: active|paused|archived`
- **system** — `environment: prod|staging|dev`, `project:`

Dates are absolute `YYYY-MM-DD`. Never write "last week" or "recently" anywhere in the vault —
resolve it to a date.

`created:` is set once and never changed. `updated:` is bumped on every edit.

## Categories

`category:` must be a value listed in `TAXONOMY.md`. A new category may be introduced at any
time, but **the same change that first uses it must add it to `TAXONOMY.md`** with a one-line
definition. This is what stops `db`, `database`, and `databases` from all existing.

Prefer an existing category that is approximately right over a new one that is exactly right.

## INDEX.md

This is the recall entry point, so it has to stay readable in one pass.

Hand-maintained. Every note gets exactly one row under its type heading, newest first within each
section, in the form:

```
- [Title](path/to/note.md) — one-line hook
```

The hook is what lets recall decide whether to open the note, so make it specific: the actual
finding, not the subject area. `— pgbouncer transaction mode broke prepared statements` beats
`— notes on connection pooling`.

Keep rows to one line. If `INDEX.md` grows past what is comfortable to read in full, split the
largest section into a per-type index and link it from here rather than letting rows get terse.

If a note is renamed or deleted, fix the index in the same change.

## Git

Commit only when the user asks. Do not auto-commit captured notes.
