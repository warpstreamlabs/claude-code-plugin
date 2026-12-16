---
name: warpstream-clients
description: Write or configure Kafka producer and consumer code for WarpStream in Python, Java, Go or Node.js with WarpStream's recommended client settings, or point an existing project or Kafka tool (Kafka Connect, Flink, Spark, kcat, a Kafka UI, and others) at a local WarpStream cluster. Use when the user wants sample code, asks how to connect a Kafka client or app to WarpStream, asks how to use an existing Kafka tool or integration with WarpStream, or asks about client settings, throughput tuning, idempotence or client IDs for WarpStream.
allowed-tools: mcp__plugin_warpstream_warpstream-docs__search, mcp__plugin_warpstream_warpstream-docs__fetch, WebFetch(domain:www.warpstream.com), WebFetch(domain:warpstream.com)
---

# Kafka clients for WarpStream

**Formatting results:** whenever you show what a command or query returned (topics, groups, Agents, schema subjects, records, DuckDB query results, row counts, config values), use markdown tables, never raw output or columns lined up with spaces. Use one table per result set, each under its own short bold label, stacked one after another: never put two results side by side. Show a few representative rows rather than everything, and say so ("first 3 of 718 rows"). A single value can go in the sentence ("The table has 718 rows"). Keep raw output only when the user asks for it, or for an error message, which goes in a code block.

Where facts come from, in order: (1) the `warpstream-docs` MCP server (`search`, then `fetch` with the result's `id` or a docs URL as `id`); (2) warpstream.com (WebFetch a page, or WebSearch with `site:warpstream.com`) when the docs don't cover it; (3) your own knowledge only as a last resort, flagged as possibly out of date.

**Comparisons with a specific platform are the exception to that order.** Always read WarpStream's comparison page for that platform first, with WebFetch (these pages are on warpstream.com, so the docs `fetch` tool can't open them), and base the comparison on it, using the docs only for extra detail on the WarpStream side:

| Comparing with | Page |
|---|---|
| Apache Kafka (self-hosted) | https://www.warpstream.com/compare/warpstream-vs-apache-kafka |
| Amazon MSK | https://www.warpstream.com/compare/warpstream-vs-amazon-msk |
| Redpanda | https://www.warpstream.com/compare/warpstream-vs-redpanda |

These are the only comparison pages. For any other platform (Confluent, Kinesis, Google Cloud Managed Kafka and so on), follow the usual order and say that WarpStream doesn't publish a comparison page for it. Include the comparison page you used in the Sources table.

When you cite pages, put them at the end of your answer under a **Sources** heading as a two-column table, one row per page:

| Source | Link |
|---|---|
| Write path | https://docs.warpstream.com/warpstream/overview/architecture/write-path |

The left column is a short page name (no URL); the right column is the full bare URL, with no markdown link syntax, so the terminal keeps it clickable. Drop `#anchor` fragments unless the section matters. Never list sources inline in a sentence or as `Name (URL), Name (URL)`.

WarpStream speaks the Kafka protocol, so standard Kafka clients work unchanged: set the bootstrap server and go. A few settings matter more than with Apache Kafka because WarpStream writes to object storage (higher per-request latency, so throughput depends on concurrency and batch size).

## 1. Get the current recommended settings

The recommended values change over time, so don't write them from memory. Fetch the page with the `warpstream-docs` MCP (pass each URL as the `id` argument; `fetch` has no `url` argument):

- `fetch` https://docs.warpstream.com/warpstream/kafka/configure-kafka-client/tuning-for-performance (per-client settings tables)
- `fetch` https://docs.warpstream.com/warpstream/kafka/configure-kafka-client/known-issues when idempotence, transactions or a specific client's behavior comes up
- `fetch` https://docs.warpstream.com/warpstream/kafka/configure-kafka-client/configure-clients-to-eliminate-az-networking-costs for zone-aware client IDs in production

If the docs can't be reached, use plain client defaults with the bootstrap server set, say that the code isn't tuned, and link the tuning page.

## 2. Pick the client

| Language | Default library | Notes |
|---|---|---|
| Python | `confluent-kafka` (librdkafka) | Use the librdkafka settings table |
| Java | `org.apache.kafka:kafka-clients` | Use the Java table; don't set `client.rack` or rack-aware assignment (the docs explain why) |
| Go | `github.com/twmb/franz-go` | Use the franz-go table |
| Node.js | `@confluentinc/kafka-javascript` (librdkafka) or `kafkajs` | Ask which they prefer if they don't already use one; each has its own table |

If the user already has a project, use the library it already depends on and change only connection settings and the recommended tuning.

## 3. Write the code

Produce a small, runnable producer and consumer pair:

- Bootstrap server `localhost:9092` for the local demo or playground (or the `-kafkaPort` they chose), read from an environment variable such as `KAFKA_BOOTSTRAP_SERVERS` so the same code works against a real cluster later.
- Apply the recommended settings from step 1, with a short comment linking the tuning page. Follow the docs on idempotence: the recommended producer configs disable it for throughput, and the docs explain the trade-off. Mention it in one sentence if the user's use case needs exactly-once.
- Prefer null keys unless the user needs ordering per key (the docs explain why this helps batching with librdkafka).
- Create the topic first (`warpstream kcmd --type create-topic --topic <name>`) or rely on auto-creation if the cluster allows it; check `warpstream kcmd -h`.
- Include install instructions (`pip install`, Maven/Gradle coordinates, `go get`, `npm install`) and the command to run each part.

Then run it (in Claude Code) or give the commands, and confirm records arrive: the consumer output, `warpstream kcmd --type fetch --topic <name> --offset 0`, or the topic page in the console.

## 4. Pointing an existing app at WarpStream

1. Find where the app configures Kafka (bootstrap servers, security protocol, SASL settings).
2. For the local playground: bootstrap `localhost:9092`, `PLAINTEXT`, no SASL (unless they started it with authentication).
3. Keep their existing serializers; if they use a schema registry, point it at the local Schema Registry port (default 9094).
4. Suggest the recommended tuning settings, but separate "needed to connect" from "recommended for throughput" so it's clear what's optional.

## 5. Existing tools and integrations

Users often want to point a tool they already use at WarpStream rather than write code.

1. Check the integrations index with the docs MCP (`fetch` https://docs.warpstream.com/warpstream/reference/integrations). It lists tools with a WarpStream-specific page (stream processors, UIs, ETL services and others). If the tool is there, follow its page.
2. For Kafka Connect and connectors, see the docs' "Manage Connectors" section; WarpStream also runs managed data pipelines inside the Agents, which may replace a separate Connect cluster.
3. For any other Kafka-compatible tool (kcat, Kafka CLI tools, UIs, Flink or Spark Kafka connectors), the bootstrap server is all it needs for the local cluster: `localhost:9092` (or the port the CLI printed), `PLAINTEXT`, and the Schema Registry URL if the tool uses one (default `http://localhost:9094`). Apply the recommended client settings from step 1 where the tool exposes them.
4. Check "Protocol and Feature Support" if the tool relies on something specific (transactions, compacted topics, a particular API).

## 6. Production notes (mention briefly, don't over-explain)

- In production, clients connect to Agents in their own availability zone; encoding the zone in the client ID (`ws_az=...`) avoids inter-zone networking charges. Link the AZ page above.
- Real clusters use SASL or mTLS; the console's Connect tab shows the bootstrap URL and credentials.
