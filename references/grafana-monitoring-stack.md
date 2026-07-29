---
title: Afinium central monitoring stack
type: reference
category: infra/monitoring
tags: [grafana, prometheus, loki, observability]
projects: [afinium]
created: 2026-07-29
updated: 2026-07-29
---

## What it is

The central monitoring stack for [[afinium]] — Grafana for dashboards, Prometheus for metrics,
Loki for logs.

Covers the [[met-servers]] and [[pru-servers]] fleets (app and db, prod and staging), exposing:

- Disk usage
- Memory, CPU, and load
- Apache metrics and Apache logs
- MySQL metrics

## Link

`*.afinium-monitor.codelitt.dev`

## When to use it

Any question about server health, disk state or space, memory or CPU usage, or whether a
monitored host is still reporting. Also the first stop when investigating an Apache or MySQL
issue on Met or Pru.

There is a `grafana` Claude Code skill that queries this stack directly — prefer it over
constructing queries by hand.

## Related

[[met-servers]] · [[pru-servers]] · [[afinium]]

---
_Source: the `grafana` Claude Code skill description, as available on 2026-07-29. Not yet
verified against the live stack._
