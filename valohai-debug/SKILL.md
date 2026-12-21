---
name: valohai-debug
description: Find out why a Valohai execution, pipeline or task failed, hangs, or produced the wrong result. Report item counts and explain attrition at each pipeline node, even on successful runs. Use this skill when a run ends with status error, crashed or stopped, stays queued, runs longer than expected, completes with missing outputs or wrong metrics, or when a pipeline or task failed and you need the execution behind it. Covers execution details and logs, the log lines that identify each kind of failure, comparing against a run that worked, and SSH debug sessions. Triggers on mentions of vh execution logs, vh execution info, a failed or stuck Valohai run, or debugging on Valohai.
license: Apache-2.0
metadata:
  author: valohai
  version: "1.0"
compatibility: Needs the Valohai MCP server connected, or valohai-cli installed (pip install valohai-cli) with a Valohai token or saved login and a linked project; jq for the JSON examples. Following pipelines, inspecting tasks, whole logs and SSH sessions need the CLI. Designed for Claude Code or similar AI coding agents.
---

# Debug Executions, Pipelines and Tasks on Valohai

Work out why a run failed, fix the cause, and rerun, with the Valohai MCP tools or the `vh` CLI.

Related skills:

- `valohai-agent-usage`: choosing between the MCP tools and `vh`, authentication, project selection and JSON output.
  Read it first.
- `valohai-run`: starting, waiting for and stopping runs.
- `valohai-yaml-step`: fixing the step definition once you know what is wrong.

## With the MCP Tools

For a finished pipeline, use `get_pipeline_report` instead of a call per execution (see "Pipelines").

For a single execution:

- `get_execution_failure_details` returns what ran (step, command, image, environment, parameters, inputs), the platform's status log, the alerts and the end of the stdout and stderr log, in one call.
  Give it the execution's ID, its pasted link, or its counter with `project_id`.
  Without an execution it takes the signed-in user's latest failed one.
- `compare_executions` puts the failed run beside one that worked: commit, image, environment, command, parameters, inputs, price and metrics.
  `baseline` set to `previous` is the run before it of the same step, whatever its status, so name a run that completed when the previous one failed too.
- `get_execution_logs` reads further back, up to 200 lines a call, and one stream at a time with `stream`.
- `list_executions` with `status` set to `error` finds failed runs.
  It lists only the signed-in user's unless `only_mine` is false.

What the tool returns is the evidence for "Reading the Status", "Reading the Log" and "Reporting Back" below, which apply on either route.

Use `vh` for these:

- **The whole log, or a search in it.**
  The tools return the newest lines.
  A traceback that scrolled past them needs `vh execution logs N --all`, saved to a file once.
- **A failed task or a pipeline without the report tool.**
  Find the failed execution as "Tasks" and "Pipelines" show, then use the execution tools.
- **The image digest check** in "Comparing With a Run That Worked", which reads the whole status log.
- **An SSH session**, and the rerun of uncommitted code after the fix.

## The Loop

The same with the CLI:

```shell
# 1. What ended, and how
vh --output-format json execution info "$counter" 2>/dev/null \
  | jq '{status, status_detail, step, duration, image, command: .interpolated_command,
         parameters, inputs: [.inputs[] | {name, urls}], environment: .environment.slug,
         commit: .commit.identifier, n_outputs}'

# 2. Why: the platform's account first, then the program's
vh execution logs "$counter" --all --no-stdout --no-stderr     # platform lines only
vh execution logs "$counter" --all --no-status                 # the program's output only

# 3. Fix the cause (code, valohai.yaml, or the run's flags), then rerun and wait
vh execution run "$step" --adhoc ...        # see valohai-run
```

If the user pasted an execution link, the execution tools take it as it is.
For the CLI, get its project and counter as `valohai-agent-usage` shows under "From a Link to a Counter".

To find runs that need attention when you have no counter yet:

```shell
vh --output-format json execution list --count 20 2>/dev/null \
  | jq -c '.[] | select(.status == "error" or .status == "crashed") | {counter, step, pipeline_counter, task_counter}'
```

Filter with `jq` as shown: `--status crashed` is rejected by the API with `Select a valid choice`.
Empty output means none in that window; raise `--count` to look further back.

## Known Failures First

Failures recur, and a project that has run on Valohai for a while has often written its own down.
Before working through the log, look for a troubleshooting page in the repository the step ran from: its `AGENTS.md`, `CLAUDE.md`, `README` or docs index says where one is.

- List the page's headings and read only the entry that matches the status and the error line.
  A match usually means the fix is already known.
- Read the page on the default branch (`git fetch`, then `git show origin/main:docs/troubleshooting.md`), not in a checkout that may be old.
- No page, or no match: carry on below.

When you have diagnosed a failure that is likely to recur and is not on the page, offer the user a short entry for it in the page's own format, or as symptom, cause and fix.
Do not add it without asking.

## Reading the Status

| Status | Meaning | Where to look |
|--------|---------|---------------|
| `error` | The program exited non-zero, or the run failed before the program started: image pull, input download, time limit | Platform log lines, then program output |
| `crashed` | The platform lost the run | Platform log lines; rerun before changing code |
| `stopped` | Someone stopped it, or it was a pipeline node cancelled because another node failed | The pipeline's other nodes |
| `complete` | The last command exited 0, which does not prove the run did what you wanted | "Complete but Wrong" |
| `queued` or `started` for a long time | No machine has picked it up, or it is still running or hung | "Stuck Runs" |

`status_detail` in the JSON is usually `null`, and a run's time limit is not in the JSON at all.
The log is the source of the reason.

## Reading the Log

```shell
vh execution logs "$counter" --all
```

The log has three streams, each with its own switch:

| Stream | Content | Hide with |
|--------|---------|-----------|
| `status` | Lines written by the platform: machine, image pull, input downloads, container start, exit code, output uploads | `--no-status` |
| `stdout` | Your program's standard output | `--no-stdout` |
| `stderr` | Your program's standard error, including tracebacks | `--no-stderr` |

- The output is plain text, and `--output-format json` has no effect on it.
  Lines are not labelled with their stream, so use the switches to separate them.
- Without `--all` the command prints only the most recent events.
- **Do not infer order across streams.** Events arrive in batches that share a timestamp, so a program line can be printed before the platform line `starting container`.
  Order within one stream is reliable.
- Timestamps are UTC time of day, without a date.
- If the log ends earlier than expected, Python's stdout buffering may have swallowed the last prints: rerun with `--var PYTHONUNBUFFERED=1`.

For a long log, fetch it once into a file outside the working directory and search the file.
A training run can have many thousands of lines, and every `vh execution logs` call downloads them again:

```shell
mkdir -p ../debug
vh execution logs "$counter" --all > "../debug/$counter.log" 2>/dev/null
grep -n -E '\*\* Error|return code|Traceback|Error:|Killed|exceeded' "../debug/$counter.log" | tail -20
```

Fetch again only while the run is still going.

### Platform Lines That Name the Failure

| Line in the `status` stream | Cause | Fix |
|-----------------------------|-------|-----|
| `container finished with return code N` (N not 0) | A command in the step exited with N | Read the stderr stream for the program's error. 137 usually means out of memory: use a larger environment or load less at once |
| `** Error: [check_and_pull_image] Pull failed: manifest ... not found` | The Docker image name or tag does not exist, or the registry needs credentials | Correct `image` in `valohai.yaml`, or pass `--image`. A private registry needs credentials configured for the project |
| Many `downloading <url> failed (n/5)` lines, then `** Error: [download_inputs_with_retry] ... 404 ...` | An input URL is wrong or not readable by the project's data stores | Correct the input default or the flag. The platform retries for about three minutes before failing, so this failure is slow |
| `Time limit N seconds exceeded, killing execution.` | The run hit `--time-limit` or the step's `time-limit` | Raise the limit, or find why the run is slow |
| `container terminated with signal SIGINT (2) ...` | The container was interrupted: time limit or a stop request | Look a few lines up in the status stream for the reason. A `KeyboardInterrupt` traceback in stderr is a result of the kill, not a bug |

A line that starts with `** Error:` is the platform's own statement of why it failed the run.
When one exists, it is the answer, and the program's output is not relevant.

## Complete but Wrong

A step's `command` can be a list, and the run's status comes from the **last** command only.
If an earlier command fails and a later one succeeds, the run is `complete` with a traceback in the log.
The commands of a list run in one shell, so start the list with `set -e` to stop at the first failure:

```yaml
command:
  - set -e
  - python prepare.py
  - python train.py
```

Other reasons a `complete` run is wrong:

| Symptom | Check |
|---------|-------|
| No outputs (`n_outputs` is 0) | The program must write under `/valohai/outputs/`, the directory `VH_OUTPUTS_DIR` names. Files written elsewhere are discarded with the container |
| No metrics (`cumulative_metadata` is `null`) | Metrics are JSON objects printed to stdout, one per line. Look for them with `vh execution logs N --all --no-status --no-stderr`. See `valohai-metrics` |
| A parameter had no effect | Compare `parameters` with `interpolated_command` in the execution info. If the value is in `parameters` but not in the command, the step's `command` has no placeholder for it. Add `{parameters}`, as in `python train.py {parameters}`. See `valohai-parameters` |
| The wrong data was used | Check `inputs[].urls` in the execution info. Passing an input flag replaces the YAML default instead of adding to it |
| The wrong code ran | Check `commit.identifier`. An identifier starting with `~` is an ad-hoc upload of the working directory at that time; otherwise it is a Git commit that Valohai fetched |

## Comparing With a Run That Worked

When a step used to work, compare the two runs.
The MCP tool `compare_executions` does it in one call.
With the CLI, print the same fields for both runs and diff them:

```shell
show() {
  vh --output-format json execution info "$1" 2>/dev/null \
    | jq -S '{image, command: .interpolated_command, parameters, environment: .environment.slug,
              inputs: [.inputs[] | {name, urls}], commit: .commit.identifier,
              environment_variables: (.environment_variables | keys)}'
}
diff <(show "$good") <(show "$bad")
```

The filter prints only the names of environment variables.
Keep it that way: values can be secrets.

If nothing differs except `commit`, the code changed.
Two Git commits can be compared with `git diff`, but the CLI cannot show the contents of an ad-hoc upload (`~` identifier).

**Read the code the run used, not the working tree.**
A run executes one commit, and the checkout in front of you may be on another branch or weeks ahead of it.
Before blaming a line, read the file as it was in that commit:

```shell
commit=$(vh --output-format json execution info "$bad" 2>/dev/null | jq -r .commit.identifier)
git show "$commit:train.py"
git diff "$commit" origin/main -- train.py     # what has changed since
```

**If nothing differs at all, suspect the image.**
A tag such as `latest` can be rebuilt between two runs, so the same `image` name can hold different software.
The platform log names the exact image each run started:

```shell
for c in "$good" "$bad"; do
  vh execution logs "$c" --all --no-stdout --no-stderr 2>/dev/null | grep 'starting container with image'
done
```

The lines end in a digest, as in `python@sha256:c5ba3dee...`.
Different digests under one tag mean the image changed: pin the tag to a version, or to the digest of the run that worked.
To compare results as well as settings, read `.cumulative_metadata` of each execution.

To find the last good run of a step:

```shell
vh --output-format json execution list --status complete --count 50 2>/dev/null \
  | jq -r --arg step train '[.[] | select(.step == $step)][0].counter'
```

## Getting More Information Out of a Run

Outputs are uploaded even when the run fails.
Have the program write what you need (the failing batch, a config dump, the metric history) under `/valohai/outputs/` before it raises, then:

```shell
vh --output-format json execution outputs "$counter"
vh execution outputs "$counter" --download "../debug/{counter}"
```

On a run without outputs, `vh execution outputs` prints a warning on stderr and exits 0.

Other cheap ways to see more:

- Put diagnostic commands in front of the real one for a single run: `nvidia-smi`, `df -h`, `ls -la /valohai/inputs/*`, `pip freeze`, `env | cut -d= -f1` (names only).
- Shorten the run while debugging: fewer epochs, a data sample, a small environment, and always `--time-limit`.

## Pipelines

For the latest completed run, pick the highest `complete` counter matching the title in `get_context(project)`.
Read all pages of `get_pipeline_report` (see `valohai-agent-usage`).

The CLI has no pipeline info or log command. Without the tool, use both lists, raising `--count` as needed:

```shell
vh --output-format json pipeline list --count 10 2>/dev/null \
  | jq -c '.[] | {id, counter, title, status, link: .urls.display}'

# Set pipeline to the chosen counter, without the =
vh --output-format json execution list --count 100 2>/dev/null \
  | jq -c --argjson n "$pipeline" '.[] | select(.pipeline_counter == $n) | {id, counter, step, status, cumulative_metadata}'
```

For the graph without MCP, `GET /api/v0/pipelines/{id}/` gives `nodes` and `edges`. Match `node.execution.id` to execution `id`.
With only the CLI, use the run's `valohai.yaml` and distinguish repeated steps by inputs and parameters.

### Writing an Attrition Report

Do not rerun. Link the pipeline and give its counter and status.

1. Follow data edges by node ID, not step name or execution order. Give one row per node name, even without an execution.
2. Take counts from final execution `metadata` (CLI: `cumulative_metadata`). For filters, drops = in − out.
   Distinguish zero drops from unknown counts or reasons.
3. Cite reasons from stdout, stderr or output paths. If those don't explain a loss, check the relevant file's metadata by datum ID (see `valohai-agent-usage`), without downloading it.
   For a truncated tail, use `get_execution_logs` on that execution only.
   CLI: `vh execution logs N --all --no-status` and `vh --output-format json execution outputs N`.
4. Check splits and joins. Add disjoint partitions, not copies (count distinct IDs). Never sum all node inputs.
   Reconcile original inputs with final outputs plus drops; flag omitted edges or unexplained differences.

Example: photo import `=42` completed. Decode splits by format and publish joins the results.

| Node | Status | In | Out | Dropped | Evidence |
|------|--------|---:|----:|--------:|----------|
| decode | complete | 50 | 48 | 2 | stdout: `unreadable 2` |
| jpeg | complete | 30 | 29 | 1 | stderr: `bad_header 1` |
| png | complete | 18 | 15 | 3 | Output `rejected/too_small.csv` |
| publish | complete | 44 | 42 | 2 | `held.csv` file metadata: `{"reason":"no_consent","count":2}` |

Split: 48 = 30 + 18. Join: 29 + 15 = 44. Total: 50 in = 42 published + 8 dropped.

### Finding a Failed Node

- Start with the execution whose status is `error` or `crashed`. Debug it with the loop above.
- Nodes with status `stopped` and an empty log may have been cancelled because another node failed, even if they did not depend on it.

After the fix, rerun without repeating the nodes that succeeded:

```shell
vh pipeline run training-pipeline --adhoc --reuse="$pipeline":preprocess,train
```

A pipeline that fails before any execution exists was rejected at creation, and the CLI printed the reason, such as `check does not accept a INPUT edge with key model (code: invalid_edge)`.
Fix the `edges` in `valohai.yaml`; `vh lint` does not catch every edge mistake.

## Tasks

```shell
vh --output-format json execution list --count 200 2>/dev/null \
  | jq -c --argjson n "$task" '.[] | select(.task_counter == $n) | {counter, status}'
```

If every execution failed, debug one: the cause is shared.
If only some failed, the parameter values that differ are the lead.
The list JSON does not carry parameters, so read them per execution:

```shell
printf '%s\n' 21 24 | while read -r c; do
  vh --output-format json execution info "$c" 2>/dev/null | jq -c '{counter, status, parameters}'
done
```

## Stuck Runs

**Queued and not starting.** The environment has no free machine, is scaling one up, or your queue quota is used.

```shell
# What else is waiting or running in this project
vh --output-format json execution list --status incomplete 2>/dev/null \
  | jq -c '.[] | {counter, status, step, ctime}'
```

An environment that scales from zero starts a machine on demand, so several minutes in `queued` is normal for the first run.
If it stays queued, stop it and rerun with another `--environment`; list the choices with `vh environments`.

Do not depend on `vh environments --queue` for queue lengths: on an installation with many environments it can run for minutes and then fail with `Not Found`.

**Started and silent.** Check when the log last moved:

```shell
vh execution logs "$counter" | tail -5
date -u +%H:%M:%S          # log timestamps are UTC
```

If the last line is old and the program should have printed since, treat it as hung: stop it with `vh execution stop "$counter"`, then rerun with `--var PYTHONUNBUFFERED=1` and a `--time-limit`.

## Live Debugging Over SSH

A running execution can accept an SSH connection.
The session itself needs a person or a real terminal, and it has conditions:

- It is refused in shared environments with `Remote debugging is not available in public environments`.
  It works only in environments owned by the organization.
- `--debug-port` and `--debug-key-file` must be given together.
  The key file is a **public** key.
  Use an RSA key: an Ed25519 key was rejected with `Not a valid SSH public key`.
- The connection only works while the execution is `started`.
  To inspect a container after a failure, temporarily append `sleep 3600` as the last command and set a `--time-limit`.

```shell
ssh-keygen -t rsa -b 4096 -N "" -f ../debug-key

vh execution run train --adhoc --time-limit 1h \
  --debug-port 2222 --debug-key-file ../debug-key.pub

# Waits until the execution has started, prints "SSH address is IP:PORT",
# then opens a root shell in the container
vh execution ssh "$counter" --private-key-file ../debug-key
```

Always pass `--private-key-file`: without it the CLI shows a menu of the keys it found and waits for a choice.
For the same reason, do not use `--ssh` on `vh execution run` in an unattended session.
Stop the execution when the session is over, or it keeps running until its command ends or the time limit is reached.

## Reporting Back

Give the user:

1. **The run:** the execution counter and its link (`urls.display` in the execution info), and its status.
2. **The cause:** one or two concrete sentences.
   Lead with the most likely cause and name at most one other candidate.
3. **How sure you are:** high, medium or low, and what would raise it.
   A rerun that completes after the fix makes it high; a cause read from the log alone does not.
4. **The next action:** the file and the change, the flag or the parameter.
   If you already made the change, the counter of the rerun that confirms it.
5. **The evidence:** the one to three log lines or values behind the cause.
   Do not paste the log back.

If the cause is on the platform side (`crashed`, or an `** Error:` line that is not about the image, inputs or time limit), say so, and rerun once before changing any code.
