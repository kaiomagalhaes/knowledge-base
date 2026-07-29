# Knowledge Base

A personal knowledge base, filled through conversation. Plain markdown — no build step, no
database, no dependencies. Readable in any editor, greppable from a shell, diffable in git, and
openable as an [Obsidian](https://obsidian.md) vault.

## How it works

Ask questions and describe problems in a Claude Code session started in this directory. Claude
reads the vault before answering, then writes what was worked out back into it as a structured
note, announcing where it filed things.

The rules Claude follows are in [CLAUDE.md](CLAUDE.md) — recall before answering, capture after,
never invent facts, link every proper name.

## Finding things

Start with [INDEX.md](INDEX.md) — every note, one line each, grouped by type.

Otherwise just grep:

```sh
grep -ril "connection pool" --include='*.md' .    # find notes on a subject
grep -rl "\[\[afinium\]\]" --include='*.md' .     # find everything linking to an entity
```

Or open the folder in Obsidian and use the graph view.

## Layout

| Folder | Holds |
|---|---|
| `topics/` | How things work — explanations, architecture, behavior |
| `problems/` | Incidents, bugs, debugging sessions — symptom through prevention |
| `decisions/` | Why X over Y, ADR-style, with the tradeoffs |
| `people/` | Named humans |
| `projects/` | Clients, products, engagements |
| `systems/` | Named servers, services, databases |
| `references/` | Pointers to external docs, dashboards, tickets |
| `_templates/` | One template per note type |

[TAXONOMY.md](TAXONOMY.md) has the category vocabulary and the file naming rules.

## Adding a note by hand

1. Copy the matching file from `_templates/` into the right folder.
2. Name it per the rules in [TAXONOMY.md](TAXONOMY.md).
3. Fill the frontmatter. `category:` must already exist in `TAXONOMY.md` — if it does not, add it
   there too.
4. Link every person, project, and system you mention as `[[wikilinks]]`. Links to notes that do
   not exist yet are fine; they mark what to write next.
5. Add a row to [INDEX.md](INDEX.md).

## Conventions worth knowing

- **Dates are absolute.** `2026-07-29`, never "last week".
- **Empty headings are meaningful.** They mark what is not known. Better than a plausible guess.
- **Update over duplicate.** Edit the existing note and bump `updated:` rather than adding a
  second note on the same subject.
- **Filenames are link targets.** Renaming one means fixing every inbound `[[link]]`.
