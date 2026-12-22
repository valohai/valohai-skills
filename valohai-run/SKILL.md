---
name: valohai-run
description: Start, follow and stop Valohai executions, pipelines and tasks with MCP or the Valohai CLI (vh). Trace an output back through executions or find runs by input datum, dataset version or storage path. Use this skill to run a step from local code (--adhoc) or a Git commit, override parameters, inputs, image or environment, wait for a run and download outputs, rerun with changes, reuse pipeline nodes, start a hyperparameter task, or check which runs produced or used a file. Triggers on execution lineage, get_execution_inputs, find_executions_by_input, start_execution, vh execution run, vh pipeline run, vh task run, or launching a training job on Valohai.
license: Apache-2.0
metadata:
  author: valohai
  version: "1.0"
compatibility: Needs the Valohai MCP server connected, or valohai-cli installed (pip install valohai-cli) with a Valohai token or saved login and a linked project; jq for the JSON examples. Running uncommitted code, pipelines and tasks needs the CLI. Designed for Claude Code or similar AI coding agents.
---

# Run Executions, Pipelines and Tasks on Valohai

Start a job, wait for it and collect the result, or trace an existing run back to its inputs.

Related skills:

- `valohai-agent-usage`: choosing between the MCP tools and `vh`, authentication, project selection and JSON output.
  Read it first.
- `valohai-yaml-step` and `valohai-design-pipelines`: writing the `valohai.yaml` that this skill runs.
- `valohai-debug`: finding out why a run failed, hangs or gave the wrong result.

## Before the First Run of a Script

A script that works on a laptop can fail on Valohai, or complete there and leave nothing behind, and only a run shows it.
Read the script against these before its first run, and fix what does not hold:

1. **It accepts each parameter as the step passes it.**
   `{parameters}` in the command becomes `--name=value` with the name as the YAML has it: `--learning_rate=0.1`.
   An argument parser that knows only `--learning-rate` stops the run at its start.
   See `valohai-parameters`.
2. **It writes every file to keep into the directory that `VH_OUTPUTS_DIR` names.**
   On Valohai that is `/valohai/outputs`.
   A path of its own, such as `outputs/`, is inside the container and gone with it, without an error.
   See `valohai-data`.
3. **It prints each set of numbers to compare as a JSON object on a line of its own**, such as `{"epoch": 3, "accuracy": 0.81}`.
   Any other line is only log.
   See `valohai-metrics`.
4. **It exits with a code other than 0 when it has failed.**
   A script that catches its own exception and returns normally gives a `complete` run.

Then rehearse locally, starting the script as the step will:

```shell
mkdir -p ../rehearsal/outputs
VH_OUTPUTS_DIR=../rehearsal/outputs python train.py --learning_rate=0.1 --epochs=2
echo "exit code: $?"
ls ../rehearsal/outputs
```

- Copy the arguments from the step's `command` and `parameters`, in the spelling the step uses.
- A script that reads inputs needs `VH_INPUTS_DIR` as well, pointing at a directory laid out as Valohai does it: `<dir>/<input name>/<file>`.
- Keep the rehearsal directory outside the working directory, or the next `--adhoc` run uploads it.
- The rehearsal does not test the Docker image or the dependency installation.
  The first run on Valohai does that.

## With the MCP Tools

When the Valohai MCP server is connected, it can run one step of a **pushed** commit, follow it and report on it.
`valohai-agent-usage` has the full table of what the tools cover.

1. Read the repository yourself: `git remote get-url origin`, `git branch --show-current`, and `git status` for changes that are not pushed.
2. `find_project` with the remote gives the project.
   `list_steps` with the branch gives the step's parameters and inputs, and `list_environments` the machines with their prices.
3. `start_execution` with `dry_run` set returns the request as it would be sent, defaults included.
   Show it to the user and start for real after a yes, as "Keeping Runs Within Limits" says.
4. `get_execution_status` every 30 to 60 seconds, passing the `log.next_cursor` of the call before, until `finished` is true.
5. `get_execution_report` for the outcome, metrics, price, hardware use and output files.
6. `stop_execution` stops a run.

Use `vh`, as the rest of this skill describes, when the run needs any of these:

- **Code that is not pushed.**
  `start_execution` fails with `COMMIT_NOT_FOUND`; do not run an older commit in its place.
  Have the user push, or run `vh execution run --adhoc`.
- **Tags or a time limit.**
  `start_execution` takes a title but neither of these, and "Keep Runs Easy to Follow" and "Limits on Every Run" ask for both.
  Without the CLI, give the run a title that starts with `agent:`, tell the user that it has no tag and no time limit, and watch it to its end.
- **Another image, environment variables, priority or Kubernetes options.**
- **Starting, following or stopping a pipeline or task.**
- **Downloading output files.**
  `get_execution_report` lists them with their `datum://` URLs, which the next run can take as inputs without a download.

The two routes mix: an execution started with `vh` can be followed with `get_execution_status`, given its counter and project or its link.

### Tracing an Output Back Through Executions

Start with the execution that produced the file, checking the exact title if you found it with `list_executions`.
For a named output, check `outputs[].name` and `datum_url` in `get_execution_report`.
If the report fails or omits outputs, say what you couldn't verify.

1. Call `get_execution_inputs` with the execution ID, or a counter and `project_id`.
   Read each input's `name` and `sources`.
2. For a direct datum, follow `producer.id`.
   For a dataset, note the recorded `dataset_version` URI and follow each `datums[].producer.id`.
   Call `get_execution_inputs` once per producer ID, even across projects.
3. Keep every link as **producer → consumer's input name → consumer**.
   Report producers first, keeping separate branches distinct.

An available datum with `producer=null` has no recorded producer.
When `available=false`, follow any recorded producer: even a purged datum can name one.
If a source is inaccessible or `inputs_omitted`, `sources_omitted` or `datums_omitted` is nonzero, flag gaps rather than guessing.

### Finding Executions by Input

For a **direct datum**, call `find_executions_by_input` with `project_id` and `datum` (UUID or `datum://<UUID>`).
It covers all creators and statuses, including failures.
Pass `next_offset` as `offset` until null and deduplicate by execution ID.

There is no equivalent search by dataset version or storage path.
Use `list_executions` with `project_id` and `only_mine=false` to find recent candidates.
Check the exact step name: `step` matches prefixes.
Say which runs you checked if the list may be incomplete.

- **Dataset version:** Check `get_execution_inputs` for the recorded `dataset_version` or `dataset_version_id`, excluding sources with `model_version_id`.
  Matching files aren't proof: two versions can contain the same datums.
- **Storage directory:** `get_execution_inputs` shows only the URL scheme.
  Give `compare_executions` two explicit execution IDs and inspect each side's `what_ran.inputs`.
  Check `sources[].uri` or, for plain URLs with no sources, `urls` against the full prefix including the trailing slash.
  Don't count derived data or a similarly named directory.

## The Loop

The same loop with the CLI:

```shell
# 1. Validate the YAML. The exit code is the number of errors.
vh lint

# 2. See which steps exist and what a step accepts
vh execution run --help                    # ends with the list of steps
vh execution run train --adhoc --help      # the step's parameters and inputs as flags

# 3. Start, and keep the counter
out=$(vh execution run train --adhoc --title "quick test: 5 epochs" --tag agent --tag agent-quick-test \
        --epochs=5 2>&1 < /dev/null)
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

## Running an Earlier Execution Again

The CLI has no command that copies an execution, and neither have the MCP tools.
Read the source, then start a new execution with its settings and the change:

```shell
src=$(vh --output-format json execution info "$counter" 2>/dev/null)
printf '%s\n' "$src" | jq '{step, commit: .commit.identifier, ref: .commit.ref, environment: .environment.slug,
                           image, parameters, inputs: [.inputs[] | {name, urls}], title, tags, time_limit}'

# The same commit, with one parameter changed
sha=$(printf '%s\n' "$src" | jq -r .commit.identifier)
vh execution run train --commit "$sha" --environment aws-eu-west-1-g4dn-xlarge \
  --title "rerun of #$counter: epochs=20" --tag agent --tag agent-rerun --time-limit 2h \
  --learning-rate=0.001 --epochs=20 --dataset=datum://01234567-89ab-cdef-0123-456789abcdef
```

- **Pass every parameter and input of the source**, not only the changed one.
  What you leave out gets the step's default at the commit you run, which can differ from what the source used.
  Write parameter names as flags: `learning_rate` becomes `--learning-rate`.
- **Decide which code runs, and tell the user.**
  `--commit` with the source's identifier runs the same code.
  Pass the full identifier: a shortened hash is answered with `No commit found`.
  A newer commit runs the step as it is defined there, with that commit's image and command, and its parameters may have changed: check them with `list_steps` or `vh execution run STEP --commit SHA --help`.
  Say which commit you ran and whether its branch has a newer one: `git log --oneline "$sha"..origin/main`.
- **A source that ran ad-hoc code has no commit to return to.**
  Its identifier starts with `~`, and `--commit` answered it with `No commit found` when tested.
  Run from a Git commit or from the working tree with `--adhoc`, and say that the code may differ from the source's.
- **The image is not copied.**
  The new run uses the image of the step at its commit.
  If the source ran with another one, the `image` fields differ; pass `--image` to keep the source's.
- A time limit of `0` in the source means it had none.
  Set one on the new run all the same.
- A rerun of another person's execution needs their or the user's yes first, as "Before Starting Something Costly" says.

With the MCP tools, `get_execution_report` or `compare_executions` gives the source's commit, parameters, inputs and environment, and `start_execution` takes them, with `dry_run` first.

To run a pipeline again without repeating its finished nodes, see "Reusing Nodes From an Earlier Pipeline".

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
    | jq -c --arg tag agent-lr-search '.[] | select((.tags + .pipeline_tags + .task_tags) | index($tag)) | {counter, status}'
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

Once the pipeline finishes, call `get_pipeline_report` with `pipeline="=N"` and `project`.
See `valohai-debug` to explain failures or item losses.

While it runs, or without the report tool, list its executions and use their counters for logs and outputs:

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
vh task run lr-sweep --adhoc --title "sweep: learning rate and epochs" --tag agent --tag agent-lr-sweep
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

The MCP tool `stop_execution` stops one execution, given as its ID, link or counter.
Pipelines and tasks are stopped with the CLI.

## Keep Runs Easy to Follow

People watch the project in the web UI, not the conversation that asked for the runs.
Do these on everything you start, whether or not the request says so:

```shell
vh execution run train --adhoc --title "lr search: lr=0.01" --tag agent --tag agent-lr-search --learning-rate=0.01
vh task run lr-sweep --adhoc --title "sweep: learning rate and epochs" --tag agent --tag agent-lr-sweep
vh pipeline run training-pipeline --adhoc --title "retrain after the tokenizer fix" --tag agent --tag agent-retrain
```

- **Give it a title** that says what the run is for and what sets it apart from its neighbours.
  Titles over 100 characters are rejected.
- **Tag it `agent`.**
  The tag is the same on every run an agent starts, so one filter shows people all of them.
- **Tag it `agent-<purpose>` as well**, with one purpose per piece of work: `agent-lr-search`, `agent-debug-oom`.
  That is the tag you find, count, stop and clean up your own runs by.
  Tags are matched whole, so `agent` does not find `agent-lr-search`; this is why both are needed.
- **The title of a task or pipeline is the only title its runs have.**
  The executions of a task carry the task's tags and an empty title.
  The executions of a pipeline carry an empty title and the pipeline's tags in `pipeline_tags`, not in `tags`.
- **Give a pipeline only the tags that are true of every node.**
  They show on each of its executions, so a tag such as `eval` on the pipeline would mark the training node too.
- **Put a comparison in one task**, not in many loose executions: a task keeps its executions together under one title.
- Keep the counters as well.
  Several people or agents can share a login, so the creator does not tell your runs from theirs.

## Keeping Runs Within Limits

### Before Starting Something Costly

When a person is in the conversation, show them a plan and wait for a yes before starting a run that is any of these:

- On a GPU environment, or on any environment the user has not already named.
- Without a time limit.
- A task or pipeline that will create more than about ten executions.
- A rerun or a change of something another person started.

The plan is short:

1. The step, task or pipeline, and the code it will run (`--adhoc` or the commit).
2. The environment and its hourly price, from `list_environments` or `vh environments --price`.
   A price of `0` means no listed price, not free; say so.
3. The time limit and the number of executions, and so the most it can cost.
4. Parameters and inputs that differ from the step's defaults.

Do not ask for these:

- A short test on a CPU environment the user has already named, with a time limit.
- A run inside a budget the user has already agreed, such as the rounds of a search (see `valohai-experiment`).

In an unattended session nobody can answer, so do not wait for one.
Stay inside the budget your instructions give, and treat every limit below as required.
Without a stated budget, do not start anything from the first list.

### Limits on Every Run

- Pass `--time-limit` on every execution.
  For pipelines and tasks, set `time-limit` on the steps in `valohai.yaml`.
- Choose `--environment` explicitly, and check its cost with `vh environments --price`.
- Cap sweeps with `maximum-queued-executions` or `--max-queued`.
- Title and tag everything you start, as in "Keep Runs Easy to Follow".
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
