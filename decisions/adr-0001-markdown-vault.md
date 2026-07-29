---
title: Knowledge base is a plain markdown vault
type: decision
category: meta/knowledge-base
status: accepted
supersedes:
deciders: [kaio-magalhaes]
tags: [knowledge-management, tooling]
projects: []
created: 2026-07-29
updated: 2026-07-29
---

## Context

Discussions about problems, systems, and decisions were producing real understanding that
evaporated at the end of each session. The need was a place where that substance accumulates,
organized into categories with named entities, and stays useful years later.

Constraints that mattered: it has to survive independently of any particular tool, be searchable
without infrastructure, and impose little enough overhead that it actually gets used.

## Options considered

### Option A — Plain markdown vault
Files in category folders, YAML frontmatter, wiki-style links. No build step, no runtime.
Greppable, diffable, Obsidian-compatible. Nothing to maintain, nothing to break. Search is grep
and an index file rather than a real query engine.

### Option B — Markdown plus a search CLI
Same files, plus `kb new` / `kb search` / `kb index` scripts. Better ergonomics for creating
notes and rebuilding the index. Adds a runtime dependency and a script that rots if the vault
goes quiet for a few months.

### Option C — Web app with a database
Next.js, Postgres, full-text search, tagging UI, phone access. Real search and real UI, but the
knowledge base becomes a project to maintain rather than a place to think, and the content ends
up locked behind a schema.

## Decision

Option A, plain markdown vault.

The deciding factor was durability over ergonomics. The value of this repo is entirely in the
content accumulating for years; anything that could break, need upgrading, or stop being
maintained is a liability against that. Grep plus a hand-maintained `INDEX.md` is weaker search
than a database, but it has no failure mode.

Three supporting decisions were made at the same time:

- **Recall before answering.** Claude reads `INDEX.md` and greps the vault before responding to
  any substantive question, rather than answering from memory and consulting the vault only
  afterward. This is what makes the vault compound instead of just accumulate.
- **Capture is automatic but announced.** Notes get written after substantive exchanges without
  being asked, but the path and category are stated so they can be redirected. Rejected
  save-on-request (good context gets dropped when you forget) and silent capture (the vault
  fills with unreviewed notes).
- **This repo is the source of truth.** Claude's memory directory holds only a pointer to it, so
  the knowledge survives independently of Claude.

## Consequences

- Search quality is bounded by grep and the quality of `INDEX.md` hooks. The index has to stay
  small enough to read in one pass — see the split rule in [[CLAUDE]].
- Consistency depends on written discipline rather than tooling. `TAXONOMY.md` is the controlled
  vocabulary; nothing enforces it automatically.
- Renaming a note means manually fixing inbound links. Accepted knowingly.
- No phone or browser access without a third-party app.

## What would change this

- `INDEX.md` outgrowing a single readable pass even after splitting by type, or grep routinely
  failing to surface notes that turn out to exist. Either signals the vault has outgrown flat
  search and wants Option B.
- Wanting to read or add notes away from a terminal often enough to matter.

## Related

[[kaio-magalhaes]]
