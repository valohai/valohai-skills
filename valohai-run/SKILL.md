---
name: valohai-run
description: Start and follow Valohai executions, pipelines and tasks with the Valohai CLI (vh). Use this skill when a user wants to run a step on Valohai from local code (--adhoc) or a Git commit, override parameters, inputs, image or environment, wait for a run and download its outputs, run a pipeline or reuse nodes from an earlier one, start a hyperparameter task, or stop a run. Triggers on mentions of vh execution run, vh pipeline run, vh task run, running or rerunning on Valohai, or launching a training job.
license: Apache-2.0
metadata:
  author: valohai
  version: "1.0"
compatibility: Requires valohai-cli installed (pip install valohai-cli), a Valohai token or saved login, a linked project, and jq. Designed for Claude Code or similar AI coding agents.
---

# Run Executions, Pipelines and Tasks on Valohai

Start a job, wait for it, and collect the result, using the `vh` CLI.

Related skills:

- `valohai-cli-agent-usage`: authentication, project selection and JSON output.
  Read it first in an unattended session.
- `valohai-yaml-step` and `valohai-design-pipelines`: writing the `valohai.yaml` that this skill runs.
- `valohai-debug`: finding out why a run failed, hangs or gave the wrong result.

## The Loop

```shell
# 1. Validate the YAML. The exit code is the number of errors.
vh lint

# 2. See which steps exist and what a step accepts
vh execution run --help                    # ends with the list of steps
vh execution run train --adhoc --help      # the step's parameters and inputs as flags

# 3. Start, and keep the counter
out=$(vh execution run train --adhoc --epochs=5 2>&1 < /dev/null)
counter=$(printf '%s\n' "$out" | sed -n 's/.*Execution #\([0-9]*\) created.*/\1/p')
[ -n "$counter" ] || { printf '%s\n' "$out" >&2; exit 1; }

# 4. Wait. This prints the log and exits when the execution finishes.
vh execution logs "$counter" --stream

# 5. Read the result
vh --output-format json execution info "$counter" 2>/dev/null | jq -r .status

# 6. Collect outputs, outside the working directory
vh execution outputs "$counter" --download "../outputs/{counter}"
```

`{counter}` in the download path is a placeholder the CLI fills in, not a shell variable.
Download outside the working directory, or add the folder to `.vhignore`: anything inside is uploaded by the next `--adhoc` run.

A finished execution is `complete`, `error` (the command exited non-zero, or the image, an input or the time limit failed it), `crashed` (the platform failed it) or `stopped`.
Until then it is `created`, `queued`, `started` or `stopping`.

The log command exits 0 whatever the outcome, and its closing line (`The execution has finished (status queued)`) can name an out-of-date status.
Always check `status` as in step 5.

## Choosing the Code to Run

| Flag | What runs |
|------|-----------|
| `--adhoc` | The working directory, packaged and uploaded. For iterating on local changes |
| `--commit SHA` | That commit, as fetched by Valohai. For reproducible runs |
| Neither | The local Git `HEAD`, which must already be known to Valohai |

Without `--adhoc`, Valohai must have fetched the commit.
Fetch first, or the CLI stops to ask a question:

```shell
git push
vh project fetch
vh execution run train --commit "$(git rev-parse HEAD)"
```

`--adhoc` and `--commit` cannot be combined.
`--adhoc` does not work in remote project mode.

### What `--adhoc` Uploads

- In a Git repository: tracked files plus untracked files that are not ignored.
  `--no-include-untracked` leaves untracked files out.
- Outside Git: the whole directory, with limited `.gitignore` support.
- A `.vhignore` file (same syntax as `.gitignore`) excludes further paths in both cases.

The package is refused above 1 GB compressed, and the CLI warns about files over 50 MB.
Do not silence this with `--no-validate-adhoc`: move data and checkpoints to Valohai inputs and ignore them.
Everything not ignored is uploaded, so check for secrets before the first ad-hoc run.

## Overriding Parameters and Inputs

Step parameters and inputs become flags placed **after** the step name.

```shell
vh execution run train --adhoc \
  --learning-rate=0.001 \
  --epochs=20 \
  --dataset=s3://bucket/train-v2.csv
```

- **Names are rewritten.** Every character that is not a letter, digit or dash becomes a dash: `learning_rate` is passed as `--learning-rate`, and `--learning_rate` is rejected as an unknown option.
- **Step names match by prefix.** `train` selects `train-model` if no other step starts with `train`.
- **Inputs replace, they do not append.** Passing an input flag discards the YAML default.
  Repeat the flag to give several files: `--dataset=s3://a --dataset=s3://b`.
- **Flag parameters need a value:** `--augment=true` or `--augment=false`.
- **Multiple-value parameters** repeat the flag: `--layers=64 --layers=128`.
- **Required values** are parameters and inputs with no default that are not `optional`.
  The run is rejected if one is missing.

To pass many parameters, use a JSON or YAML file.
Keys may use either the YAML name or the flag form:

```shell
vh execution run train --adhoc --parameter-file=params.yaml
```

## Run Options

These work before or after the step name.

| Option | Effect |
|--------|--------|
| `--environment SLUG`, `-e` | Machine type. List them with `vh environments --gpu --price` |
| `--image IMAGE`, `-i` | Override the step's Docker image |
| `--var NAME=VALUE`, `-v` | Environment variable. Repeatable |
| `--environment-variable-groups NAME` | Add an environment variable group. Repeatable |
| `--time-limit 1h30m` | Wall-clock limit; also accepts seconds. Overrides the step's limit |
| `--title TEXT`, `-t` | Title shown in the UI |
| `--tag TAG` | Tag the execution. Repeatable |
| `--priority N` | Higher runs sooner |
| `--autorestart` | Restart automatically after a spot instance interruption |
| `--yaml PATH` | Use a different YAML file. Only with `--adhoc` |

Kubernetes environments also accept `--k8s-cpu-min`, `--k8s-cpu-max`, `--k8s-memory-min`, `--k8s-memory-max`, `--k8s-device NAME=VALUE`, `--k8s-preset` and `--k8s-cache-volume`.

## Waiting for a Run

`vh execution run` returns as soon as the execution is created.
To block until it finishes:

```shell
vh execution logs "$counter" --stream
```

Filters: `--no-status`, `--no-stdout`, `--no-stderr`.
Without `--stream`, the command prints the most recent events and exits; add `--all` for the full log.

To wait silently, poll the status:

```shell
while :; do
  state=$(vh --output-format json execution info "$counter" 2>/dev/null | jq -r .status)
  case "$state" in complete|error|crashed|stopped) break ;; esac
  sleep 15
done
echo "$state"
```

Do not use these to wait:

- `--watch` / `vh execution watch`: a full-screen display that never exits.
- `--sync DIR` / `vh execution outputs --sync`: keeps running after the execution has finished.
  Wait first, then download.
- `--open-browser`, `--ssh`: need a person at the machine.

## Outputs

```shell
# List output files with their datum:// URLs
vh --output-format json execution outputs "$counter"

# Download everything, or only files matching a glob
vh execution outputs "$counter" --download ./outputs
vh execution outputs "$counter" --download ./outputs --filter-download '*.json'
```

Existing files are skipped unless `--force` is given.
A `datum://` URL from the listing can be passed as an input to the next run.

## Pipelines

```shell
vh pipeline run --help                       # ends with the list of pipelines
vh pipeline run training-pipeline --adhoc
```

Shared options: `--adhoc`, `--commit`, `--yaml`, `--title`, `--tag`, `--environment` (applied to every node), `--priority`.

Overrides follow different rules from executions.
Names are **not** rewritten; use them exactly as written in the YAML:

```shell
# Pipeline-level parameter, as declared under the pipeline's `parameters`
vh pipeline run training-pipeline --adhoc --learning_rate=0.001

# One node's parameter or input: --NODE.NAME=VALUE
vh pipeline run training-pipeline --adhoc --train.epochs=50
vh pipeline run training-pipeline --adhoc --train.dataset=s3://bucket/v2.csv

# Several values for one name
vh pipeline run training-pipeline --adhoc --train.layers+=64 --train.layers+=128
```

An unknown pipeline parameter or node name is rejected before anything starts.
Node input values must be URLs.

Two more differences from executions:

- **There is no `--time-limit`** on `vh pipeline run` or `vh task run`.
  Set the limit on the step in `valohai.yaml`:

  ```yaml
  - step:
      name: train
      time-limit: 30m
  ```

- **`--tag` tags the pipeline, not its executions.** A node's execution has an empty `tags` list and carries the tag in `pipeline_tags`.
  Executions of a task do get the task's tag.
  To find everything you started by tag, look in all three fields:

  ```shell
  vh --output-format json execution list --count 200 2>/dev/null \
    | jq -c --arg tag agent-search '.[] | select((.tags + .pipeline_tags + .task_tags) | index($tag)) | {counter, status}'
  ```

### Reusing Nodes From an Earlier Pipeline

When only a late node changed, skip the expensive early ones:

```shell
# Reuse the preprocess node, and every node starting with "featur", from pipeline 12
vh pipeline run training-pipeline --adhoc --reuse=12:preprocess,featur*

# From the newest pipeline in the project
vh pipeline run training-pipeline --adhoc --reuse=latest:preprocess
```

The command prints `Reusing nodes: =12: preprocess`.
A reused node gets no execution in the new pipeline; its outputs are wired in from the old one.
An override for a reused node is rejected with `Cannot set parameters for reused node`.

### Following a Pipeline

`vh pipeline run` prints `Pipeline =N queued. See <url>` and returns.
There is no pipeline log or info command.
Capture the counter, then poll the list and match on `counter`:

```shell
out=$(vh pipeline run training-pipeline --adhoc 2>&1 < /dev/null)
pipeline=$(printf '%s\n' "$out" | sed -n 's/.*Pipeline =\([0-9]*\) queued.*/\1/p')
[ -n "$pipeline" ] || { printf '%s\n' "$out" >&2; exit 1; }

while :; do
  state=$(vh --output-format json pipeline list --count 20 2>/dev/null \
    | jq -r --argjson n "$pipeline" '.[] | select(.counter == $n) | .status')
  case "$state" in complete|error|stopped) break ;; esac
  sleep 15
done
echo "$state"
```

A pipeline or task is finished when its status is `complete`, `error` or `stopped`.

Each node creates its own execution, which records the pipeline it belongs to.
List a pipeline's node executions, then use the execution counter for logs and outputs:

```shell
vh --output-format json execution list --count 50 2>/dev/null \
  | jq -c --argjson n "$pipeline" '.[] | select(.pipeline_counter == $n) | {counter, step, status}'
```

A node that has not started yet has no execution, so a short list while the pipeline is running is normal.

To start a pipeline over HTTP from another service, `vh pipeline convert-to-api` prints the API payload for it.

## Tasks (Parameter Sweeps)

A task runs one step many times over a parameter grid or search.
Define it in `valohai.yaml`:

```yaml
- task:
    name: lr-sweep
    step: train
    type: grid-search
    maximum-queued-executions: 3
    on-child-error: stop-all-and-error
    parameters:
      - name: learning_rate
        style: logspace
        rules:
          start: -5
          end: -1
          count: 5
          base: 10
          integerify: false
      - name: epochs
        style: multiple
        rules:
          items: [10, 20, 30]
```

```shell
vh task run --help                    # ends with the list of tasks
vh task run lr-sweep --adhoc --tag lr-sweep
```

Flags after the task name set fixed values for parameters the task does not vary, and override inputs, with the same naming rules as `vh execution run`.
`--max-queued N` and `--on-child-error` override the YAML.
The command prints `Task !N created` and returns.
Capture `N` with `sed -n 's/.*Task !\([0-9]*\) created.*/\1/p'` and wait on `vh --output-format json task list --count 20` as for a pipeline.
List its executions with:

```shell
vh --output-format json execution list --count 50 2>/dev/null \
  | jq -c --argjson n "$task" '.[] | select(.task_counter == $n) | {counter, status, metrics: .cumulative_metadata}'
```

See `valohai-experiment` for the rules each parameter style needs, the other task types, and reading the results.

## Stopping

```shell
vh execution stop "$counter"
vh pipeline stop "$pipeline"
vh task stop "$task"
```

Stop one counter per command.
Given several counters or a range, `vh execution stop` stops only one of them and still prints `Success! Done.` To stop several, loop, then verify:

```shell
printf '%s\n' 41 43 50 | while read -r c; do vh execution stop "$c"; done
vh --output-format json execution list --status incomplete 2>/dev/null | jq -c '.[] | {counter, status}'
```

`vh execution stop --all` stops **every** unfinished execution in the project, including other people's, without asking.
Only stop what you started.

## Keeping Runs Within Limits

When running without supervision:

- Pass `--time-limit` on every execution.
  For pipelines and tasks, set `time-limit` on the steps in `valohai.yaml`.
- Choose `--environment` explicitly, and check its cost with `vh environments --price`.
- Cap sweeps with `maximum-queued-executions` or `--max-queued`.
- Tag everything you start (`--tag agent-<purpose>`) and keep the counters as well: several people or agents can share a login, and a pipeline's tag does not reach its executions' `tags`.
- Before starting more work, check what is still running: `vh --output-format json execution list --status incomplete`.

## When a Run Fails

| Symptom | First check |
|---------|-------------|
| Rejected with `No such option` | Flag name: use dashes, and check `vh execution run STEP --help` |
| Rejected with `Required parameters missing` | Pass the parameter or give it a default in the YAML |
| CLI stops on `Use latest commit?` or `fetch new commits?` | Add `--adhoc`, or `vh project fetch` and pass `--commit` |
| Package size error on `--adhoc` | Exclude data with `.vhignore`; move it to inputs |
| Status `error` | The command failed, or the image, an input or the time limit did: `vh execution logs N --all` |
| Status `crashed` | The platform lost the run: read the status lines in `vh execution logs N --all`, and rerun once |
| Stays `queued` | No free machine in that environment yet: wait, or stop it and rerun with another `--environment` |

For anything beyond the first check, use `valohai-debug`.
