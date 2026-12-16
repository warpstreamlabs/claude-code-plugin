# WarpStream plugin for Claude

A guided first hour with [WarpStream](https://www.warpstream.com/) without leaving Claude: run the local demo, tour the playground, build against it, learn how diskless Kafka works, get a tier recommendation and cost estimate, and deploy your first real cluster in your own cloud.

## Install

In Claude Code:

```
/plugin marketplace add warpstreamlabs/claude-code-plugin
/plugin install warpstream@warpstream
```

To try it from a local clone instead:

```
claude --plugin-dir .
```

## What it does

| Command | What it does |
|---|---|
| `/warpstream-demo` | Checks your machine, installs the WarpStream CLI (with your permission), and runs `warpstream demo` with synthetic data |
| `/warpstream-playground` | Same, but starts an empty cluster with `warpstream playground` |
| `/warpstream-tour` | Walks through what the demo creates: Kafka cluster, Schema Registry, Tableflow, console |
| `/warpstream-assess` | Short fit assessment: tier recommendation, cost estimate and platform comparison, migration outline, exported as Markdown |
| `/warpstream-stop` | Stops the local demo or playground cleanly |
| `/warpstream-deploy` | Guides you from a new account to your first real BYOC cluster in AWS, GCP or Azure: cluster, bucket and permissions, Agents (Helm, Terraform, Docker or ECS), and a first produce and consume |
| `/warpstream-summary` | Summarizes what you've done (what you ran, concepts, exercises, cost assessment, next steps) in the terminal or as a Markdown file |

### Example prompts

You don't need the commands; you can just ask. For example:

- "Help me get started with WarpStream."
- "Run the WarpStream demo and show me what it created."
- "How does diskless Kafka work, and how is WarpStream different from Apache Kafka?"
- "We run MSK with about 50 MiB/s of writes and 7 days of retention. What would WarpStream cost, and which tier fits?"
- "Write a Python producer and consumer for the local playground."
- "Summarize what I've done so far so I can share it with my team."

The plugin connects Claude to the public WarpStream docs through the `warpstream-docs` MCP server.

### Cost estimates

`scripts/estimate.py` reproduces the calculator on [warpstream.com/pricing](https://www.warpstream.com/pricing) using the prices in `scripts/pricing.json`. Estimates are not quotes; the pricing page is authoritative.

## What runs on your machine

Everything below happens only when you use the related feature. Claude asks before installing anything, starting a cluster, stopping a process it didn't start, or changing your cloud, and Claude Code asks you to approve any command the plugin hasn't pre-approved.

- **WarpStream CLI.** If it isn't installed, the demo offers to install it using the method you choose from WarpStream's install docs (https://docs.warpstream.com/warpstream/getting-started/install-the-warpstream-agent): the install script, Homebrew, a direct download or Docker. The install script puts the CLI in `~/.warpstream` and adds a PATH line to your shell profile.
- **Local cluster.** `warpstream demo` and `warpstream playground` run in the background on localhost (Kafka 9092, Schema Registry 9094, and internal ports 8080, 8070 and 8081) until their timeout or until you stop them.
- **Pre-approved read-only checks.** These run without a prompt:
  - your OS and architecture (`uname`) and the CLI version
  - whether the ports are free (`lsof` or `ss`)
  - finding a running demo (`pgrep`)
  - read-only cluster commands (`warpstream kcmd` to list topics and groups, describe the cluster and read records)
  - the Schema Registry's subject list (`curl localhost:9094/subjects`)
- **Cost estimator.** `python3 scripts/estimate.py` runs locally, uses only the Python standard library and makes no network calls.
- **Exercises.** Create topics, produce records and register schemas on your local cluster, and save rerunnable setup scripts in `warpstream-playground/`.
- **DuckDB.** The tour and exercises can query the demo's Iceberg table with DuckDB and its `iceberg` extension, after asking before installing either.
- **Client code.** The clients skill writes example producer and consumer code in your working directory, with the install commands for the Kafka client library you choose (`pip`, Maven/Gradle, `go get`, `npm`).
- **Deploying.** The deploy skill writes Terraform, Helm values and IAM policies for you to review. It runs commands that create or change cloud resources (`terraform apply`, `helm install`, `aws`, `gcloud`, `az`, `kubectl apply`) only after showing what they do and asking.

## Data and privacy

The plugin doesn't collect, store or send any data about you or your usage. There's no telemetry or analytics.

What does leave your machine, and only when you use the related feature:

- **Docs questions** go to WarpStream's public documentation server (`docs.warpstream.com`) through the `warpstream-docs` MCP server.
- **Questions the docs don't cover** may fetch public pages from `warpstream.com`, or run a web search limited to `site:warpstream.com` through Claude's web search tool.
- **The local demo and playground** connect to WarpStream's control plane and create a temporary account, as the WarpStream CLI does when you run it yourself. Your records stay on your machine.
- **Deploying a real cluster** uses your WarpStream account and your own cloud account, with your approval for each change.

Cost estimates run locally with `scripts/estimate.py`, and files the plugin writes (assessments, summaries, the `warpstream-playground/` folder) stay in your working directory. Your conversations with Claude are covered by your agreement with Anthropic. WarpStream's privacy policy: https://www.warpstream.com/privacy-policy

## Getting help

Ask questions and share feedback in WarpStream's community Slack: https://console.warpstream.com/socials/slack

## Uninstall and clean up

Remove the plugin in Claude Code:

```
/plugin uninstall warpstream@warpstream
/plugin marketplace remove warpstream
```

The plugin may also have set up the following, depending on what you used. Remove whichever apply:

- **WarpStream CLI**, if you installed it with the install script: delete `~/.warpstream` and remove the line the installer added to your shell profile (`~/.zshrc`, `~/.bashrc` or similar). If you used Homebrew: `brew uninstall warpstream && brew untap warpstreamlabs/homebrew-tap`.
- **Docker image**, if you used Docker: `docker rmi public.ecr.aws/warpstream-labs/warpstream_agent:latest`.
- **Files in your project**: the `warpstream-playground/` folder and any `warpstream-assessment-*.md` or `warpstream-summary-*.md` files.
- **Temporary demo and playground accounts** expire on their own; there's nothing to delete.
- **A real cluster you deployed** keeps running and costing money until you remove it: delete the Agents and bucket with the same tool you created them with, and the cluster in the WarpStream console.

## Development

Run the estimator tests (Python 3.8+, standard library only):

```
python3 -m unittest discover -s tests
```

`tests/fixtures/website_reference.json` holds figures produced by the website's own calculator code. After a pricing change on the website, update `scripts/pricing.json` and regenerate the fixtures (Node 18+):

```
node tests/website_harness.mjs > tests/fixtures/website_reference.json
```

## Changelog

### 0.1.4
- Installing the CLI: the demo takes the install commands from WarpStream's install docs and asks which method you want (install script, Homebrew, direct download or Docker), instead of the plugin containing an install command.
- Fewer blanket pre-approvals, to meet the Claude plugin directory's rules: web searches and the cost estimator now ask for approval, and the CLI version check is pre-approved only as the exact command.
- Fewer prompts and cleaner output in the demo: the port check no longer shows a red "exit code 1", and the demo waits for startup with the cluster health check and reads its output directly instead of running `sleep` and `cat`.
- The progress log is written with Claude's file-editing tool (pre-approved for that one file) instead of shell commands.
- Comparison pages on warpstream.com are opened with web fetch on the first try.

### 0.1.3
- README: example prompts, and a "What runs on your machine" section listing everything the plugin can install, run or change.

### 0.1.2
- Sources: answers end with a **Sources** table (page name and link) instead of an inline list.
- Comparisons: comparisons with Apache Kafka, Amazon MSK or Redpanda always use WarpStream's comparison pages, including the new Apache Kafka page. Other platforms follow the usual docs, then website, order, and Claude says there's no official comparison page.
- Cleaner output: command output and query results (topics, consumer groups, Agents, records, DuckDB results) are shown as tables, one per result set, instead of raw or hand-aligned text.
- Tour: Stop 1 lists topics, consumer groups and Agents as tables, and the tour's read-only cluster commands no longer ask for approval.

### 0.1.1
- Fewer permission prompts: each skill pre-approves the read-only commands it runs, the docs search and fetch tools, and reading `pricing.json`. Installing the CLI, starting a cluster and changing data still ask first.
- Demo: no longer waits for an exact startup message; says the install script edits your shell profile; detects an outdated CLI and offers to update it; the stop search no longer matches the shell that launched the demo.
- Answers come from the docs first, then warpstream.com, and only then from Claude's own knowledge (flagged as possibly out of date). Concepts always looks things up before answering and links the pages it used.

### 0.1.0
- Initial release.

## License

MIT (see [LICENSE](LICENSE)).
