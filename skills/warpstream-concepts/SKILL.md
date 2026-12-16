---
name: warpstream-concepts
description: Explain how WarpStream and diskless Kafka work — stateless Agents, object storage as both the storage and network layer, zone-aligned clients, no partition leaders, BYOC — and the cost, operational and latency trade-offs, including which workloads aren't a good fit. Use when the user asks how WarpStream works, what diskless Kafka is, how it differs from Apache Kafka, MSK, Confluent or Redpanda architecturally, or whether its latency is acceptable for their use case.
allowed-tools: Read(/${CLAUDE_PLUGIN_ROOT}/scripts/pricing.json), mcp__plugin_warpstream_warpstream-docs__search, mcp__plugin_warpstream_warpstream-docs__fetch, WebFetch(domain:www.warpstream.com), WebFetch(domain:warpstream.com), Edit(warpstream-playground/PROGRESS.md), Write(warpstream-playground/PROGRESS.md)
---

# Diskless Kafka, explained

Whenever you need `${CLAUDE_PLUGIN_ROOT}/scripts/pricing.json`, open it with the Read tool (pre-approved), not with a script or shell command.

## Look it up first, in this order

**Before answering any question about how WarpStream works, look it up**, even if you think you know the answer. WarpStream changes quickly, and this skill is only a framing guide, not the source of truth. Check sources in this order, and stop as soon as one answers the question:

1. **The docs.** Search the `warpstream-docs` MCP server (`search`) with the user's question or its key terms. For architecture, the core pages are "Write Path", "Read Path" and "Service Discovery". Then `fetch` the most relevant page or two (pass the search result's `id`, or a full docs URL, as the `id` argument; there is no `url` argument).
2. **The website, warpstream.com**, when the docs don't cover it or only partly do: positioning, comparisons, benchmarks, customer stories and blog posts often live only there. Fetch a known page with WebFetch (for example `https://www.warpstream.com/diskless-kafka` for the big-picture "what is diskless Kafka" question, or the comparison pages below), or find one with WebSearch using `site:warpstream.com <terms>`.
3. **Your own knowledge, last.** Only if neither source covers it. Say that you couldn't find it in the docs or on the website, and flag the answer as possibly out of date. Never quote numbers (latency, cost, limits) from memory.

**Comparisons with a specific platform are the exception to that order.** Always read WarpStream's comparison page for that platform first, with WebFetch (these pages are on warpstream.com, so the docs `fetch` tool can't open them), and base the comparison on it, using the docs only for extra detail on the WarpStream side:

| Comparing with | Page |
|---|---|
| Apache Kafka (self-hosted) | https://www.warpstream.com/compare/warpstream-vs-apache-kafka |
| Amazon MSK | https://www.warpstream.com/compare/warpstream-vs-amazon-msk |
| Redpanda | https://www.warpstream.com/compare/warpstream-vs-redpanda |

These are the only comparison pages. For any other platform (Confluent, Kinesis, Google Cloud Managed Kafka and so on), follow the usual order and say that WarpStream doesn't publish a comparison page for it. Include the comparison page you used in the Sources table.

If the docs and the website disagree, the docs win; if either disagrees with this skill, they win. End the answer with the page(s) you used, in the Sources table below. The only time to skip the lookup is a short follow-up about something you already looked up in this conversation.

When you cite pages, put them at the end of your answer under a **Sources** heading as a two-column table, one row per page:

| Source | Link |
|---|---|
| Write path | https://docs.warpstream.com/warpstream/overview/architecture/write-path |

The left column is a short page name (no URL); the right column is the full bare URL, with no markdown link syntax, so the terminal keeps it clickable. Drop `#anchor` fragments unless the section matters. Never list sources inline in a sentence or as `Name (URL), Name (URL)`.

The sections below say how to frame and pitch the explanation.

Match depth to the user. Newcomers get the one-paragraph version and a diagram in words; experienced Kafka users get the comparison with classic brokers and the trade-offs.

## The core idea

Classic Kafka brokers store data on local disks and replicate every partition across availability zones. In the cloud, that means paying for inter-zone network traffic on every write and for three copies on block storage, plus spare capacity.

WarpStream separates the three things a Kafka broker bundles together:

1. **Compute: stateless Agents.** Agents speak the Kafka protocol but hold no data. Any Agent can serve any partition, so there are no partition leaders, no rebalancing when Agents come and go, and Agents can autoscale.
2. **Storage: object storage.** Agents batch records from many partitions into files written directly to object storage (S3, GCS, Azure Blob). The object store provides durability and replication; there is one copy, not three on disks.
3. **Metadata: the control plane.** WarpStream's control plane assigns offsets and tracks which file holds which records. In BYOC it only sees metadata, never record contents.

Because object storage is regional, it also acts as the **network layer**: producers and consumers talk to Agents in their own zone, and data moves between zones through the object store rather than broker-to-broker replication. That removes most inter-zone networking charges.

## BYOC (bring your own cloud)

Agents run in the customer's cloud account and write to the customer's bucket. WarpStream runs the control plane. Data never leaves the customer's account, which is why BYOC suits regulated data. Pricing reflects this split: the customer pays their cloud provider for Agent VMs and object storage, and WarpStream for cluster minutes, writes and storage (the `warpstream-assess` skill shows both).

## Trade-offs (be candid)

- **Latency.** The default profile is tuned for cost and throughput; produce and end-to-end latency are in the hundreds of milliseconds. Get the current figures from `${CLAUDE_PLUGIN_ROOT}/scripts/pricing.json` (`latency_profiles`) or the docs page "Low Latency Clusters". Lower-latency options exist and stack: shorter client linger and Agent batch timeout, a higher cluster tier, S3 Express One Zone (or equivalents on other clouds), and **Lightning Topics** for lower produce latency. Each has costs or caveats (Lightning Topics, for example, don't support idempotent producers or transactions); look them up before recommending.
- **Throughput needs concurrency.** Object storage writes have higher latency than local disks, so clients need large batches and many in-flight requests. The `warpstream-clients` skill covers the settings.
- **Protocol compatibility.** WarpStream supports the Kafka protocol broadly, but check the docs page "Protocol and Feature Support" for anything specific the user depends on (transactions, KIP-specific features, particular clients).

### When it isn't a fit

Say so plainly when it applies:

- Workloads that need single-digit-millisecond end-to-end latency on every message.
- Environments with no object storage or no cloud/on-prem object store available.
- Very small workloads where a free or bundled service already meets the need; the cost advantage matters most at sustained throughput.

## Comparisons with other platforms

For architectural comparisons with Apache Kafka, MSK or Redpanda, use the comparison pages listed under "Look it up first". Be fair: describe what each design is good at.

For "diskless topics" in other products (KIP-1150-style designs), the diskless-kafka page explains the difference between a diskless topic type inside a classic cluster and a fully diskless cluster. Be fair: describe what each design is good at.

For costs, hand off to `warpstream-assess`.

## Progress log

**Progress log (silent).** When you've finished this skill's main work, check quietly whether `warpstream-playground/PROGRESS.md` exists in the working directory (use the Glob or Read tool; don't mention the check). If it exists, or a demo or playground was started in this session, add a line under its `## Log` heading: `- <YYYY-MM-DD HH:MM> — <Area>: <what> — <one-line takeaway or result>`. If the file doesn't exist yet, create it with the headings `# WarpStream progress`, `## Exercises`, `## Manual console steps to redo after a restart` and `## Log`. Don't create it just for a one-off question. Never tell the user you did or didn't write to the log unless they ask. `warpstream-summary` reads this log. Write to the log with the Edit tool (or Write, to create the file), never with `echo`, `printf` or `cat` in the shell; edits to this one file are pre-approved.

Log: each topic you explained, with the one-line takeaway (for example, whether the default latency fits their use case).
