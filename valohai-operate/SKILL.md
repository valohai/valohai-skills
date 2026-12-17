---
name: valohai-operate
description: Keep a Valohai project in order with the Valohai CLI (vh). Use this skill when a user asks what is running in a project, wants runs stopped, wants to know what a set of runs cost or how long they took, needs to choose a machine type, wants to add, list or remove project environment variables and secrets, wants old executions or large output files cleaned up, or asks which commits Valohai knows about. Triggers on mentions of vh environments, vh execution stop, vh execution delete, vh project environment-variables, cleanup, cost or housekeeping on Valohai.
license: Apache-2.0
metadata:
  author: valohai
  version: "1.0"
compatibility: Requires valohai-cli installed (pip install valohai-cli), a Valohai token or saved login, a linked project, and jq. The Valohai MCP server, when connected, covers seeing what runs, environments and stopping one execution. Designed for Claude Code or similar AI coding agents.
---

# Operate a Valohai Project

See what a project is doing, stop what should not run, account for usage, and manage its settings, using the `vh` CLI.

Related skills:

- `valohai-agent-usage`: choosing between the MCP tools and `vh`, authentication, project selection and JSON output.
  Read it first.
- `valohai-run`: starting runs.
  `valohai-debug`: why a run failed.

## Rules

Several commands here change or remove things for everyone on the project, and none of them asks for confirmation.

1. Before stopping or deleting, list exactly what will be affected and show it to the user.
2. Act only on runs you started, unless the user names others.
   Record the counter of everything you start; a tag helps, and the creator does not when several people or agents share a login.
3. Never use `vh execution stop --all` or a counter range on a shared project without the user's explicit request.
4. Never print the value of an environment variable.
   Print names.

## With the MCP Tools

When the Valohai MCP server is connected, three questions here have a tool:

- **What is running?**
  `get_context` with a project returns its execution counts by status, its unfinished executions, tasks and pipelines, and the newest ended ones.
  Without a project it lists the user's projects with their running and queued counts, which answers "where is something running" when there is no linked directory.
- **Which machine?**
  `list_environments` returns the environments a project can run in, the default first, with GPU, price per hour and the number of queued and running jobs.
- **Stop this run.**
  `stop_execution` stops one execution.
  The rules below hold for it too.

`get_execution_report` gives the price of one finished execution.

Everything else in this skill is CLI work: stopping pipelines and tasks, usage over many runs, environment variables, deleting, and finding large files.

## What Is Running

```shell
# Unfinished executions, newest first
vh --output-format json execution list --status incomplete 2>/dev/null \
  | jq -c '.[] | {counter, status, step, creator: .creator_name, tags, pipeline: .pipeline_counter, task: .task_counter, created: .ctime}'

# Unfinished pipelines and tasks. These lists have no --status option.
vh --output-format json pipeline list --count 50 2>/dev/null \
  | jq -c '.[] | select(.status == "started" or .status == "queued" or .status == "created") | {counter, status, title}'
vh --output-format json task list --count 50 2>/dev/null \
  | jq -c '.[] | select(.status == "started" or .status == "queued" or .status == "created") | {counter, status, n_executions}'
```

`incomplete` covers `created`, `queued`, `started` and `stopping`.
An execution that belongs to a pipeline or task has `pipeline_counter` or `task_counter` set; stop the pipeline or task, not the single execution, or the parent may start the next one.
A tag given to `vh pipeline run` shows on its executions as `pipeline_tags`, not `tags`.

`--owned` on the list commands does not work when authenticating with `VALOHAI_TOKEN`.
Filter on `creator_name` or on a tag instead:

```shell
vh --output-format json execution list --status incomplete 2>/dev/null \
  | jq -c --arg tag agent-lr-search '.[] | select(.tags | index($tag)) | .counter'
```

## Stopping

```shell
vh execution stop 41
vh pipeline stop 7
vh task stop 3                      # also stops the task's executions

# Several: one command each
printf '%s\n' 41 43 50 | while read -r c; do vh execution stop "$c"; done
```

- **Stop one counter per command.** `vh execution stop 41 43` or `vh execution stop 50-55` stops only one of them, prints `Success! Done.` and exits 0.
- `vh execution stop --all` stops every unfinished execution in the project, including other people's.
- With no counters and no `--all`, it does nothing and exits 0.
- A stopped execution moves to `stopping`, then within some seconds to `stopped`.
  Its outputs written so far are kept.
- Check the result afterwards with the listing above.

## Usage and Price

Two figures are available per execution: `duration` in seconds, in the list, and `price`, in `vh execution info` only.

```shell
# Run count and total machine time for a tag
vh --output-format json execution list --count 500 2>/dev/null \
  | jq --arg tag agent-lr-sweep '[.[] | select(.tags | index($tag))]
      | {runs: length, hours: ((map(.duration // 0) | add) / 3600)}'

# Price per execution, and the total, for a set of counters
printf '%s\n' 21 22 23 | while read -r c; do
  vh --output-format json execution info "$c" 2>/dev/null | jq -r '[.counter, .environment.slug, .duration, .price] | @tsv'
done | awk -F'\t' '{print; total += $4} END {print "total", total}'
```

- `price` is the execution's `duration` multiplied by the environment's hourly price, in US dollars.
  Environments owned by your organization often have a price of `0`, because the cloud bill is paid elsewhere, so a total of zero does not mean the runs were free.
- For those environments, report machine hours per environment and let the user apply their own rates.
  The list has no environment field, so read it per execution:

  ```shell
  printf '%s\n' 21 22 23 | while read -r c; do
    vh --output-format json execution info "$c" 2>/dev/null | jq -r '[.environment.slug, (.duration // 0)] | @tsv'
  done | awk -F'\t' '{h[$1] += $2 / 3600} END {for (e in h) print e, h[e]}'
  ```

- `duration` is `null` for runs that never started, and keeps counting for runs still going.
- The list call returns at most `--count` executions, newest first.
- There is no command for a project's or organization's total spend, quotas or billing.
  Those are in the web UI.

## Environments

```shell
vh environments --price --gpu      # one record per environment, with price and GPU columns added
```

As JSON, to choose one by rule:

```shell
# Enabled environments with a listed price, cheapest first
vh --output-format json environments 2>/dev/null \
  | jq -r '[.[] | select(.enabled and (.per_hour_price_usd | tonumber) > 0)] | sort_by(.per_hour_price_usd | tonumber) | .[]
      | [.slug, .per_hour_price_usd, .gpu_spec, (if .spot then "spot" else "" end)] | @tsv'

# The same, GPU machines only
vh --output-format json environments 2>/dev/null \
  | jq -r '[.[] | select(.enabled and (.gpu_spec | test("GPU")) and (.per_hour_price_usd | tonumber) > 0)]
      | sort_by(.per_hour_price_usd | tonumber) | .[] | [.slug, .per_hour_price_usd, .gpu_spec] | @tsv'
```

Environments with a price of `0.00000` are left out above: zero means no listed price, not free.
List them separately if the user has their own machines.

Useful fields: `slug` (what `--environment` takes), `name`, `per_hour_price_usd`, `gpu_spec`, `has_gpu`, `spot`, `enabled`, `per_user_queue_quota` (how many of your runs it accepts at once), `type`, `provider`.

- To tell whether a machine has a GPU, test whether `gpu_spec` contains the text `GPU`.
  `has_gpu` is true for CPU-only machines too, and `gpu_spec` then holds a CPU description.
  Both `per_hour_price_usd` and `gpu_spec` are strings.
- Spot environments are cheaper and can be interrupted.
  Pair them with `--autorestart` on the run and with code that resumes from a checkpoint.
- `vh environments --queue` is meant to show queue lengths, but can run for minutes and then fail.
  Do not depend on it.

## Project Environment Variables

Project variables are set on every execution in the project.

```shell
# Names only
vh --output-format json project environment-variables list 2>/dev/null | jq -r 'keys[]'

# Names, values of public ones, and which are secret. Do not paste this output into a report.
vh project environment-variables list

# Add or replace public variables
vh project environment-variables create LOG_LEVEL=info DATA_REGION=eu

# Add or replace a secret, taking the value from your own environment
vh project environment-variables create --secret "WANDB_API_KEY=$WANDB_API_KEY"

# Remove
vh project environment-variables delete LOG_LEVEL DATA_REGION
```

- **Creating an existing name replaces its value without a warning.** List first.
- `--secret` applies to every variable in that command.
  Add secrets and public variables in separate commands.
- A secret's value cannot be read back.
  The table shows `****` and the JSON shows `null`.
  The JSON is an object keyed by name: `{"NAME": {"secret": true, "value": null}}`.
- Deleting a name that does not exist prints `not found` and exits 1.
- Names may contain letters, digits, underscores and dashes.
- Pass a secret as `"NAME=$VARIABLE"` from the environment, as above, so the value stays out of shell history and the session transcript.
  If the user has not put the value in the environment, ask them to, or to add it in the web UI; do not ask them to paste it into the conversation.
- The command group is listed as `environment_variables` in `vh project --help`.
  Both spellings work.

For one run only, use `--var NAME=VALUE` on the run command.
For sets shared between projects, the organization defines environment variable groups in the web UI and a run adds one with `--environment-variable-groups NAME`.

## Cleaning Up

### Executions

```shell
vh execution delete 41
vh execution delete 41 43 50-55      # several and ranges work here, unlike stop
```

- Deleting does not ask for confirmation.
  Show the user the list first.
- A deleted execution leaves the normal listing and appears under `vh execution list --deleted`.
  Its info and outputs can still be read by counter.
  The CLI has no command to restore one, and deleting it a second time fails.
- **Deleting an execution does not remove its output files.** They stay in the data store and in `vh data list`, and an alias that points at one keeps working.
- `--purge-outputs` is meant to remove the files as well, but in CLI 0.38.0 it purges nothing and still reports success.
  Purge output files in the web UI.
- If nothing matched, the command prints `Nothing was deleted` and exits 1.

Typical candidates are failed runs from a debugging session and stopped runs of an abandoned sweep.
Select them by tag and status and show them before deleting:

```shell
vh --output-format json execution list --count 500 2>/dev/null \
  | jq -r --arg tag agent-debug-oom '.[] | select((.tags | index($tag)) and (.status == "error" or .status == "stopped")) | .counter'
```

Do not delete an execution whose output is used as an input elsewhere, is behind an alias, or belongs to a model version.
Check `aliases` in the data list first.

### Large Files

```shell
# The largest files among the newest 500: size in bytes, name, producing execution, aliases
vh --output-format json data list --count 500 2>/dev/null \
  | jq -r '[.[] | select(.purged | not)] | sort_by(-.size) | .[0:20][]
      | [.size, .name, "#\(.output_execution.counter // "-")", (.aliases | map(.name) | join(","))] | @tsv'
```

The CLI can find large files but cannot purge them.
Give the user the list; they purge in the web UI.

## Code Versions

```shell
vh project fetch                              # make Valohai fetch new commits from the Git repository
vh --output-format json project commits 2>/dev/null | jq -c '.[] | {identifier, ref, commit_time}'
```

`vh project fetch` works when the project has a Git repository connected, which is done in the web UI.
The list holds Git commits only; ad-hoc uploads are not in it.
The identifier of the commit that matches the local `HEAD` has ` (current)` appended, in the JSON as well, so strip that before passing it to `--commit`.

## Sessions and Links

```shell
vh project status      # which project this directory is linked to
vh project unlink      # remove the link for this directory
vh logout              # remove the saved login
```

Neither `unlink` nor `logout` changes anything on the server.

## What the CLI Does Not Do

Send the user to the web UI for these, with the project link from `vh project status`:

- Spend totals, billing and quotas.
- Purging output files and configuring data stores.
- Members, teams and access.
- Connecting a Git repository or registry credentials.
- Environment variable groups, and scheduled or triggered runs.
- Restoring deleted executions.

## Reporting Back

After a cleanup or a stop, report what was affected by counter, what was left alone and why, and anything that still needs the web UI.
For usage, give the run count, machine hours per environment and the `price` total, and say when the price is zero because the environment has no listed price.
