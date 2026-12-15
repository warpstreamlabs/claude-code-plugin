---
name: warpstream-tour
description: Guided tour of what a local WarpStream demo or playground creates: the BYOC Kafka cluster, the BYOC Schema Registry, the Tableflow cluster and the WarpStream console. Use when the user asks what the demo created, wants a walkthrough or tour, or asks about a specific part ("show me Tableflow", "what's the schema registry for?") of a running demo or playground.
allowed-tools: Bash(warpstream kcmd -type diagnose-connection *), mcp__plugin_warpstream_warpstream-docs__search, mcp__plugin_warpstream_warpstream-docs__fetch, WebFetch(domain:www.warpstream.com), WebFetch(domain:warpstream.com), WebSearch
---

# Tour of the WarpStream playground

Where facts come from, in order: (1) the `warpstream-docs` MCP server (`search`, then `fetch` with the result's `id` or a docs URL as `id`); (2) warpstream.com (WebFetch a page, or WebSearch with `site:warpstream.com`) when the docs don't cover it; (3) your own knowledge only as a last resort, flagged as possibly out of date.

The tour can be **structured** (the user ran `/warpstream-tour`: go through the stops in order, pausing after each) or **self-paced** (the user asked about one part: go straight to that stop, then offer the next).

Before starting, check that a demo or playground is running (the background task you started, or `warpstream kcmd -type diagnose-connection -bootstrap-host localhost -bootstrap-port 9092`). If not, offer to start one with the `warpstream-demo` skill.

For each stop: say what it is in two or three sentences, show it (run a command or point to the console page), and connect it to why it matters in production. Look up specifics with the `warpstream-docs` MCP rather than relying on memory.

## Stop 1: The Kafka cluster (BYOC)

- What runs locally is a WarpStream **Agent**: a stateless process that speaks the Kafka protocol. In production, Agents run in the customer's own cloud account (BYOC, "bring your own cloud") and write to the customer's own object storage bucket; the WarpStream control plane only handles metadata.
- Show it: list topics and read a few records with the built-in client, for example `warpstream kcmd --type fetch --topic <topic> --offset 0` (check `warpstream kcmd -h` for current flags).
- In the console: the virtual cluster view, topics, consumer groups and the Agent list.
- Why it matters: no broker disks, no partition leaders, no inter-zone replication; `warpstream-concepts` goes deeper.

## Stop 2: The BYOC Schema Registry

- A Confluent API-compatible schema registry that also runs as stateless Agents in the customer's cloud, storing schemas in object storage.
- Show it: the Schema Registry port is printed at startup (default 9094). List subjects with `curl -s localhost:9094/subjects`.
- Related features to mention: **Schema Validation** (Agents reject records that don't match a schema) and **Schema Linking** (migrating schemas from an existing Confluent-compatible registry). The exercises cover validation hands-on.

## Stop 3: The Tableflow cluster

- Tableflow materializes Kafka topics as **Apache Iceberg** tables in object storage and keeps them compacted. Tableflow Agents only do Tableflow work; they don't expose the Kafka protocol, so clients never connect to them.
- It works with any Kafka-compatible source cluster, not just WarpStream.
- Show it: in demo mode, the CLI already created a table from the demo topic and printed its configuration and a DuckDB query. Once the CLI says the table is queryable, run that query (needs DuckDB with the iceberg extension; ask before installing it). Point out the `transforms` step in the printed configuration, which reshapes records on the way in. In the console, open the Tableflow cluster and its configuration (source clusters, tables, schemas).

## Stop 4: The console

Walk through the console pages that matter for evaluation, using the account link from the CLI output:

- Cluster overview and **Diagnostics** (health, cost and performance checks with suggested fixes).
- **Events** (searchable agent, pipeline, Tableflow and other logs; the demo and playground switch it on, other clusters need it enabled).
- **Pipelines** (managed data pipelines running inside the Agents) and **Orbit** (offset-preserving replication from another Kafka cluster).
- Where API keys and usage/billing live, for when they move to a real account.

## Wrap up

Offer one next step based on what they found most interesting: the hands-on exercises (`warpstream-exercises`), writing their own client (`warpstream-clients`), or a cost and fit assessment (`/warpstream-assess`).

## Progress log

**Progress log (silent; skip this section entirely, without comment, unless `warpstream-playground/PROGRESS.md` exists in the working directory or a demo or playground was started in this session).** When it applies, add a line under its `## Log` heading: `- <YYYY-MM-DD HH:MM> — <Area>: <what> — <one-line takeaway or result>`. If the file doesn't exist yet, create it with the headings `# WarpStream progress`, `## Exercises`, `## Manual console steps to redo after a restart` and `## Log`. Don't create it just for a one-off question. Never tell the user you did or didn't write to the log unless they ask. `warpstream-summary` reads this log.

Log: each stop the user went through, with what they found most useful.
