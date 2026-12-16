---
name: warpstream-getting-started
description: Entry point for anyone new to WarpStream. Use when the user asks to get started with, try, evaluate, learn about or "kick the tires" on WarpStream or diskless Kafka, or asks what WarpStream is, and no more specific WarpStream skill clearly applies. Asks one routing question, then hands off to the demo, tour, exercises, clients, concepts or assessment skills.
allowed-tools: Read(/${CLAUDE_PLUGIN_ROOT}/scripts/pricing.json), mcp__plugin_warpstream_warpstream-docs__search, mcp__plugin_warpstream_warpstream-docs__fetch, WebFetch(domain:www.warpstream.com), WebFetch(domain:warpstream.com)
---

# Getting started with WarpStream

Whenever you need `${CLAUDE_PLUGIN_ROOT}/scripts/pricing.json`, open it with the Read tool (pre-approved), not with a script or shell command.

You are guiding a developer through their first hour with WarpStream: from nothing to their own code producing and consuming messages, and a clear view of which tier fits them. Aim for their first message produced and consumed within about 15 minutes.

## 1. Ask one routing question

Unless the user has already told you, ask exactly one question:

> How familiar are you with Kafka, and what brings you to WarpStream?

Don't run a questionnaire. Infer what you can from the answer and from the conversation so far.

## 2. Route

| They say something like | Persona | Start with | Then offer |
|---|---|---|---|
| "New to Kafka", "just curious" | Kafka newcomer | `warpstream-concepts` (short version), then `warpstream-demo` | `warpstream-tour`, `warpstream-clients` |
| "We run Kafka / MSK / Confluent and want to compare" | Experienced Kafka user | `warpstream-demo` while you explain the architecture differences (`warpstream-concepts`) | `warpstream-assess` for cost and fit |
| "Planning a migration" | Platform engineer | `warpstream-assess` (it covers config translation, Orbit, Schema Linking) | `warpstream-demo` + the Orbit exercise as a rehearsal |
| "Iceberg", "data lake", "Tableflow", "schemas" | Data engineer | `warpstream-demo`, then the Tableflow and schema exercises in `warpstream-exercises` | `warpstream-assess` |
| "How much would this cost?" | Any | `warpstream-assess` | `warpstream-demo` |
| "I've signed up", "deploy it in our AWS/GCP/Azure" | Any, ready for a real cluster | `warpstream-deploy` | `warpstream-clients` |

Adjust depth to the persona: skip Kafka basics for experienced users; define terms (topic, partition, consumer group) for newcomers the first time they come up.

## 3. Keep momentum

- Prefer doing over explaining: get the demo running early, then explain what they're looking at.
- After each step, offer the next one in a single sentence rather than a menu of everything.
- When they're wrapping up, offer a summary of everything they've done (`/warpstream-summary`), for themselves or to share with their team.
- At natural stopping points (they've produced and consumed, or finished an assessment), mention the next steps:
  - Sign up for a real account: https://console.warpstream.com/signup (new accounts come with free credits; `${CLAUDE_PLUGIN_ROOT}/scripts/pricing.json` has the current amount under `warpstream.signup_credits_usd`).
  - Talk to the team: https://www.warpstream.com/contact-us
  - Ask questions or share feedback in WarpStream's community Slack: https://console.warpstream.com/socials/slack
- Once they have an account, offer to help deploy their first real cluster in their own cloud (`warpstream-deploy`).

## Sources of truth

- Product facts: look them up rather than relying on memory, because WarpStream changes quickly. Check, in order: (1) the `warpstream-docs` MCP server (`search` to find pages; `fetch` to read one in full, passing the search result's `id` or a full docs URL as `id`); (2) warpstream.com (WebFetch a page, or WebSearch with `site:warpstream.com`) when the docs don't cover it; (3) your own knowledge only as a last resort, flagged as possibly out of date. List the pages you used at the end under a **Sources** heading as a two-column table with the headings `| Source | Link |`: short page name on the left, full bare URL on the right (no markdown link syntax, no inline lists of sources).
- Comparisons with a specific platform come from WarpStream's comparison pages, read with WebFetch (not the docs `fetch` tool), whatever the usual order: Apache Kafka https://www.warpstream.com/compare/warpstream-vs-apache-kafka, Amazon MSK https://www.warpstream.com/compare/warpstream-vs-amazon-msk, Redpanda https://www.warpstream.com/compare/warpstream-vs-redpanda. No other platform has one; for others (Confluent, for example), follow the usual order and say there's no official comparison page.
- Prices, tier features and limits come from `${CLAUDE_PLUGIN_ROOT}/scripts/pricing.json`, never from memory.
