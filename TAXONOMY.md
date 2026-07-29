# Taxonomy

The controlled vocabulary for the `category:` frontmatter key.

**Rule:** a new category may be introduced at any time, but the same change that first uses it
must add it here with a one-line definition. Prefer an existing category that is approximately
right over a new one that is exactly right.

Categories are `area/sub-area`, lowercase kebab-case. Two levels maximum.

## Categories

### databases
| Category | Definition |
|---|---|
| `databases/postgres` | PostgreSQL — schema, queries, tuning, extensions |
| `databases/mysql` | MySQL and MariaDB |
| `databases/migrations` | Schema change process, migration tooling, rollbacks |

### infra
| Category | Definition |
|---|---|
| `infra/monitoring` | Metrics, logs, dashboards, alerting |
| `infra/servers` | Hosts, capacity, disk, memory, OS-level concerns |
| `infra/deployment` | Build, release, CI/CD, rollout and rollback |
| `infra/networking` | DNS, TLS, load balancing, connectivity |

### app
| Category | Definition |
|---|---|
| `app/frontend` | Client-side code, UI, browser behavior |
| `app/backend` | Server-side application code and APIs |
| `app/performance` | Latency, throughput, resource use in application code |
| `app/security` | Authn, authz, vulnerabilities, hardening |

### ai
| Category | Definition |
|---|---|
| `ai/models` | Model selection, capabilities, pricing, limits |
| `ai/tooling` | Agents, MCP, SDKs, prompt and context engineering |

### process
| Category | Definition |
|---|---|
| `process/engineering` | How work gets done — review, testing, on-call, standards |
| `process/client` | Client engagements, scope, communication, delivery |

### business
| Category | Definition |
|---|---|
| `business/organizations` | Companies — our own entities, parents, subsidiaries, acquisitions |
| `business/property-management` | Residential property operations — leasing, applicants, tenants, on-site staff |

### vendors
| Category | Definition |
|---|---|
| `vendors/management` | Vendor relationships — contracts, SLAs, CSM contacts, escalation paths |
| `vendors/snappt` | Snappt tenant application screening platform |

### compliance
| Category | Definition |
|---|---|
| `compliance/fair-housing` | Fair housing, source-of-income protections, disparate impact |

### meta
| Category | Definition |
|---|---|
| `meta/knowledge-base` | The vault itself — its conventions and structure |

## Naming rules

| Folder | Pattern | Example |
|---|---|---|
| `topics/` | `kebab-subject.md`, no date | `postgres-connection-pooling.md` |
| `problems/` | `YYYY-MM-DD-kebab-slug.md` | `2026-07-29-met-prod-disk-full.md` |
| `decisions/` | `adr-NNNN-kebab-slug.md`, sequential | `adr-0001-markdown-vault.md` |
| `people/` | `firstname-lastname.md` | `kaio-magalhaes.md` |
| `orgs/` | `kebab-name.md` | `carbon.md` |
| `projects/` | `kebab-name.md` | `afinium.md` |
| `systems/` | `kebab-hostname-or-service.md` | `met-prod-db.md` |
| `references/` | `kebab-name.md` | `grafana-monitoring-stack.md` |

Filenames are lowercase kebab-case, ASCII only, and are the wikilink target: `[[met-prod-db]]`.

## Tags vs. categories

A note has **one** category — where it is filed. Tags are freeform and plural — how it is
cross-cut. Use tags for things that span categories: `performance`, `outage`, `cost`,
`security`, a specific tool name.

Tags are not controlled. If a tag becomes load-bearing and keeps recurring, promote it to a
category and update the notes that use it.
