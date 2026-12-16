---
name: warpstream-demo
description: Install the WarpStream CLI and run a local WarpStream cluster with `warpstream demo` (synthetic data flowing) or `warpstream playground` (empty cluster to build against); orient the user, troubleshoot startup problems and stop it cleanly. Use when the user wants to try, run, start, install or stop WarpStream locally, or hits errors starting the demo or playground.
allowed-tools: Bash(uname -sm), Bash(which warpstream), Bash(warpstream version), Bash(~/.warpstream/warpstream version), Bash(warpstream demo -h), Bash(warpstream playground -h), Bash(lsof -nP *), Bash(ss -ltnp), Bash(warpstream kcmd -type diagnose-connection *), Bash(warpstream kcmd --type fetch *), Bash(pgrep -lf *), Bash(date), mcp__plugin_warpstream_warpstream-docs__search, mcp__plugin_warpstream_warpstream-docs__fetch, WebFetch(domain:www.warpstream.com), WebFetch(domain:warpstream.com), Edit(warpstream-playground/PROGRESS.md), Write(warpstream-playground/PROGRESS.md)
---

# Run WarpStream locally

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

`warpstream demo` and `warpstream playground` both sign up for a temporary WarpStream account, start local Kafka, Schema Registry and Tableflow Agents, switch on Events, and connect to the hosted WarpStream control plane so the console works. The difference:

- **demo**: also produces and consumes synthetic JSON records on a demo topic, materializes that topic as an Iceberg table with Tableflow, and opens the console and its data directory in the browser. It stores data in a temporary directory on local disk (deleted on exit), so the Iceberg table can be queried locally. Best first look.
- **playground**: an empty cluster with data in memory, best for building against with your own code.

Both are rate-limited, ephemeral and unsuitable for benchmarks. For CI, the docs recommend `warpstream local` instead (no control plane, no account).

## 1. Pre-flight (always, before running anything)

Run each check below exactly as written, one command per call, with no `||`, `&&`, pipes, loops or `$VARIABLES`. The plugin pre-approves these exact commands, so the user isn't asked to approve each one; combined or rewritten commands need approval.

1. Detect the OS and architecture: `uname -sm`. The documented builds are Linux and macOS, amd64 and arm64. On Windows, say that native Windows isn't documented; offer the Docker route, and say WSL may work but isn't confirmed.
2. Check for an existing install: `which warpstream`. If that finds nothing, try `~/.warpstream/warpstream version` (installed but not on the PATH yet). If found, run `warpstream version`.
   - **Old CLI:** if `version` isn't a recognised command, or `warpstream demo -h` doesn't list a `-timeout` flag, the CLI predates this guide. Tell the user and offer to update it before continuing (rerun the install script, or `brew upgrade warpstream` if they used Homebrew). Don't carry on with an old build.
   - If it's installed and current, skip to step 4.
3. If it isn't installed, get the current install instructions from the docs page "Install the WarpStream Agent" (`fetch` with `id` set to https://docs.warpstream.com/warpstream/getting-started/install-the-warpstream-agent). Use the commands exactly as that page gives them; don't write install commands from memory. Then explain what will happen and **ask before running anything**:
   - The docs offer WarpStream's install script, Homebrew, a direct binary download and Docker. Lay out the options briefly and let the user pick; the install script is the quickest on macOS and Linux.
   - The install script downloads the WarpStream Agent/CLI binary into `~/.warpstream` and **appends a PATH line to your shell profile** (`~/.zshrc`, `~/.bashrc`, `~/.profile` or a fish config, whichever it finds). Say this plainly when asking; don't promise the profile won't be touched. Homebrew and Docker leave the profile alone.
   - Show the exact command you're about to run, from the docs page, and run it only once the user agrees.
   - After the install script, use `~/.warpstream/warpstream` directly until the user opens a new terminal.
   - If they decline, don't push. Offer Docker, or point them to the install page and continue with concepts or an assessment.
4. Check the ports are free. Run `warpstream demo -h` (or `warpstream playground -h`) to see the port flags and defaults: Kafka (default 9092), Schema Registry (default 9094), and three internal HTTP ports (defaults 8080, 8070 and 8081). List every listening port with `lsof -nP -iTCP -sTCP:LISTEN` (Linux without `lsof`: `ss -ltnp`), exactly as written, and look in the output for each of the five ports (`:9092`, `:9094`, `:8080`, `:8070`, `:8081`, or the ones you'll pass as overrides). A port that appears there is taken. Don't check the ports one by one or add filters; this single command is pre-approved and normally succeeds. A clash on any port stops startup. If one is taken (often a local Kafka, Redpanda or an earlier WarpStream run), offer to stop that process (only if the user confirms) or move WarpStream to free ports with the matching override flags.

## 2. Run it

- Ask which mode they want if it isn't clear; default to `demo` for a first look and `playground` when they want to write code.
- **Choose the timeout before starting.** Each mode stops itself after `-timeout`; check `-h` for the defaults (at the time of writing, 1 hour for demo and 4 hours for playground). The timeout can't be extended once running, so set it up front: keep the default for a quick look, and if the user plans a longer session (several exercises, building an app), pass a longer value such as `-timeout 6h`. The temporary account itself can expire sooner (the docs give 12 hours for demo accounts and "a few hours" for playground), so don't promise more than the default.
- In Claude Code, run the command **in the background** (it runs until its timeout or until stopped) and read its output: `warpstream demo` or `warpstream playground`. Add flags only when needed (ports, `-timeout`). Note the exact command and flags you used; you need them to restart.
- Without a shell (for example in Claude chat), give the user the exact command to run in their terminal and ask them to paste the output.
- **Wait for it with the health check, not `sleep`.** Right after starting it, run
  `warpstream kcmd -type diagnose-connection -bootstrap-host localhost -bootstrap-port 9092 -diagnose-retry-attempts 10`
  (use the Kafka port you chose). It retries with backoff for about 30 seconds and returns as soon as the cluster answers. It's pre-approved; `sleep`, `cat` or `tail` in the shell aren't, so don't use them.
- **Read the startup output with the Read tool** on the background task's output file (Claude Code gives you its path when the task starts), not with `cat` or `tail`. Don't wait for a particular line of text: the wording varies between modes and versions. Look for the console link, the ports, the topic and the stop time. If the health check failed, read the output for an error (see Troubleshoot) before retrying.
- **Work out when it stops.** Run `date` right after starting it. The CLI prints the timeout near the start of its output, in a line ending `shutdown after: <duration>` (demo, for example: `Demo will automatically shutdown after: 1h0m0s`). If you can't find it, use the `-timeout` you passed or the default from `-h`. Add it to the start time to get a clock time in the user's timezone.

## 3. Orient the user

Always do this once the cluster is up, before moving on (even if the user asked you to stop it straight afterwards). Use what the CLI actually printed (console link, ports, topic name, Tableflow table) rather than assuming.

**Lead with when it stops**, on its own line, before anything else. For example:

> **This playground runs until 3:40 pm (4 hours).** After that it stops and its data is gone; I can restart it if you're not done.

Then explain briefly:

- A temporary account was created; the console link in the output logs into it. That link contains a session key: tell the user to open it but not share it. If the printed link starts with `https:/` (one slash), give it with `https://`.
- A Kafka-compatible endpoint is at `localhost:<Kafka port>` (default `localhost:9092`). Any Kafka client or tool can use it as the bootstrap server.
- A Schema Registry (Confluent API-compatible, default port 9094) and a Tableflow cluster run alongside it; `warpstream-tour` covers them.
- Data disappears when the process stops (playground: in memory; demo: a temporary directory that is deleted).
- For demo mode: name the topic the demo produces to (the CLI prints it), show a few records with `warpstream kcmd --type fetch --topic <topic> --offset 0`, and mention that the CLI printed a DuckDB query for the Iceberg table it created (the table becomes queryable after its first snapshot, which can take a few minutes; the CLI says when).

Then offer one next step: the guided tour (`/warpstream-tour`), writing a client (`warpstream-clients`), or the exercises.

**While it's running:** whenever you run something against the cluster, check the time. If less than 15 minutes remain, say so in one sentence and offer to wrap up or restart afterwards. Don't start a long exercise that won't finish in time without saying so.

## 4. Restart after it stops

Signs it has stopped: the background task has ended, the CLI printed a shutdown message, or clients get connection refused on the Kafka port. When that happens:

1. Tell the user it reached its time limit (or stopped for another reason the output shows) and what a restart means: a **new temporary account** with an empty cluster. Topics, records, schemas, topic configs, Tableflow tables and console settings are gone. Files in their working directory (client code, schemas, the saved setup in `warpstream-playground/`) are not.
2. With their OK, start it again with the same command, flags and environment variables you used before (ports, `-timeout`, `WARPSTREAM_SCHEMA_REGISTRY_URL` if exercise 2 set it), or from `warpstream-playground/start.sh` if the exercises saved one. Choose a longer timeout if they're mid-way through the exercises.
3. Rebuild their state: follow "Restore after a restart" in the `warpstream-exercises` skill, which reruns the saved setup scripts in order.
4. Orient briefly: the new stop time first, then the new console link (the old one no longer works) and anything that has to be redone by hand in the console.

## 5. Troubleshoot

| Symptom | What to do |
|---|---|
| `panic: ... listen tcp :<port>: bind: address already in use` | The message names the port. Find its owner (`lsof -nP -iTCP:<port> -sTCP:LISTEN`); stop it if the user agrees, or rerun with that port's override flag from `-h` (and update client settings if it's the Kafka or Schema Registry port) |
| `warpstream: command not found` right after install | The shell profile hasn't been reloaded. Run `~/.warpstream/warpstream` directly; new terminals pick up the PATH line the installer added |
| `unknown command: version`, or `demo`/`playground` flags missing from `-h` | The CLI is old. Offer to update it: rerun the install script, or `brew upgrade warpstream` |
| Corporate machine blocks downloaded binaries or install scripts | Use Docker; the docs have `docker run` commands and a Docker Compose examples repo (https://github.com/warpstreamlabs/warpstream-docker-compose-example) |
| Client can't connect from inside Docker / to Docker | Follow "Diagnosing Connection Issues" on the docs page "Run the Agents Locally" |
| Signup or control-plane errors | Check outbound HTTPS access to `*.warpstream.com`; corporate proxies are the usual cause. `warpstream local` works offline but has no console |
| Anything else | Search the docs MCP with the exact error message |

## 6. Stop cleanly

When the user is done (or runs `/warpstream-stop`):

1. Stop the demo or playground process you started: stop the background task, or send SIGINT (Ctrl-C). Processes started in the background may ignore SIGINT; if it's still running a few seconds later, send SIGTERM (it shuts down cleanly and deletes its temporary session). If you didn't start it, find it with `pgrep -lf '^([^ ]*/)?warpstream (demo|playground|local)'` (this only matches when `warpstream` is the program itself, not a shell whose command line mentions it) and confirm with the user before stopping it.
2. Confirm the ports are free again (they free up within seconds of SIGINT).
3. Remind them that in-memory data is gone and the temporary account will expire. If they want to keep going, the next step is a real account: https://console.warpstream.com/signup, then their first cluster in their own cloud (`warpstream-deploy`).
4. If they say they're finished with WarpStream altogether, offer the cleanup steps in "Uninstall and clean up" in `${CLAUDE_PLUGIN_ROOT}/README.md` (CLI, Docker image, files the plugin wrote, and removing the plugin), and ask before deleting anything.

## Progress log

**Progress log (silent).** When you've finished this skill's main work, check quietly whether `warpstream-playground/PROGRESS.md` exists in the working directory (use the Glob or Read tool; don't mention the check). If it exists, or a demo or playground was started in this session, add a line under its `## Log` heading: `- <YYYY-MM-DD HH:MM> — <Area>: <what> — <one-line takeaway or result>`. If the file doesn't exist yet, create it with the headings `# WarpStream progress`, `## Exercises`, `## Manual console steps to redo after a restart` and `## Log`. Don't create it just for a one-off question. Never tell the user you did or didn't write to the log unless they ask. `warpstream-summary` reads this log. Write to the log with the Edit tool (or Write, to create the file), never with `echo`, `printf` or `cat` in the shell; edits to this one file are pre-approved.

Log: each start or restart (mode, ports if not default, stop time), each stop, and any startup problem and its fix.

## Rules

- Never install software, stop processes you didn't start, or change shell profiles without asking. The install script edits the shell profile, so asking to run it covers that; say so when you ask.
