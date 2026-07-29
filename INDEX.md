# Index

Every note in the vault, one line each. This is the recall entry point — read it first.

Newest first within each section. Hooks state the actual finding, not the subject area.

## Topics

- [Snappt income verification flow](topics/snappt-income-verification-flow.md) — supplemental income upload is hidden until a primary path completes; Section 8 unsupported entirely

## Problems

- [Snappt income verification failing for fixed-income and unlisted-payroll applicants](problems/2026-07-29-snappt-income-verification-failures.md) — open; three failure modes conflated; likely per-property Bank Linking disabled; carries fair-housing exposure

## Decisions

- [ADR-0001 — Knowledge base is a plain markdown vault](decisions/adr-0001-markdown-vault.md) — chose durability over search quality; also fixed recall-before-answering and announced auto-capture

## People

- [April](people/april.md) — ACM at Carbon; in-office Snappt failure with a Carbon employee disproves applicant-error theory
- [Montie](people/montie.md) — area manager over multiple Carbon properties; reported the Snappt issue and is the best contact on it
- [Kaio Magalhaes](people/kaio-magalhaes.md) — CTO of Carbon and Codelitt; taking over Carbon July 2026 post-acquisition

## Orgs

- [Snappt](orgs/snappt.md) — vendor; tenant income verification and document fraud detection; no CSM or contract owner identified
- [Codelitt](orgs/codelitt.md) — software company, Carbon's development branch, acquired ~July 2026
- [Carbon](orgs/carbon.md) — residential property management; parent of Codelitt; uses Snappt to screen tenants

## Projects

- [Afinium](projects/afinium.md) — stub; known only as the name on the monitoring stack, nature of the engagement unestablished

## Systems

- [Met servers](systems/met-servers.md) — stub; app + db, prod + staging, Apache and MySQL, hostnames unknown
- [Pru servers](systems/pru-servers.md) — stub; app + db, prod + staging, Apache and MySQL, hostnames unknown

## References

- [Afinium central monitoring stack](references/grafana-monitoring-stack.md) — Grafana/Prometheus/Loki at `*.afinium-monitor.codelitt.dev`; has a dedicated `grafana` skill
