---
name: valohai-experiment
description: Run and compare many Valohai executions to find better parameters, using the Valohai CLI (vh). Use this skill when a user wants a hyperparameter sweep, grid search, random search or Bayesian optimization on Valohai, wants to define or run a task in valohai.yaml, wants to compare the metrics of several runs and pick the best, or asks an agent to iterate on a model until a metric improves. Covers task definitions and the rules each parameter style needs, following a task, ranking runs by metric, and an agent-led search loop. Triggers on mentions of vh task run, vh execution summarize, sweeps, tuning, or comparing experiments on Valohai.
license: Apache-2.0
metadata:
  author: valohai
  version: "1.0"
compatibility: Requires valohai-cli installed (pip install valohai-cli), a Valohai token or saved login, a linked project, and jq; tasks are started and ranked with the CLI. The Valohai MCP server, when connected, compares two runs. Designed for Claude Code or similar AI coding agents.
---

# Run and Compare Experiments on Valohai

Start many runs of one step, read their metrics back, and decide what to try next, using the `vh` CLI.

Related skills:

- `valohai-agent-usage`: choosing between the MCP tools and `vh`, authentication, project selection and JSON output.
  Read it first.
- `valohai-run`: starting, waiting for and stopping single runs.
  This skill builds on it.
- `valohai-metrics`: making the code print metrics.
  Nothing here works without that.
- `valohai-debug`: when runs fail instead of producing metrics.

## What the MCP Tools Cover

Experiments are CLI work: the Valohai MCP server has no tool that starts a task or ranks many runs.
When it is connected, two of its tools help beside the CLI:

- `compare_executions` puts two runs side by side: what each ran, its price, and each numeric metric's final, lowest and highest value.
  Use it for "why was this run better than that one", and pass `metric_keys` when a run has more metrics than the tool returns.
  The lowest and highest values answer what `cumulative_metadata` cannot: whether the last value was also the best.
- `get_execution_status` shows a running execution's latest metrics and its CPU, memory and GPU use.

For a search an agent leads one run at a time, `start_execution` can start each run of a pushed commit, but it sets no tag and no time limit, and the search loop below finds its runs by tag.
Start them with `vh execution run`.

## Before You Start

An experiment compares runs by their metrics, so check these first:

1. **The step prints metrics as JSON to stdout**, one object per line: `{"epoch": 3, "loss": 0.41}`.
2. **The metric you will rank by is printed last with its final value.** Valohai keeps only the **latest** value of each key per execution, in `cumulative_metadata`.
   If the code prints `loss` every epoch, the stored value is the last epoch's, not the best, so print a separate key such as `best_val_loss` at the end.
3. **One run works.** Run the step once with `valohai-run` and confirm `cumulative_metadata` is not `null`:

```shell
vh --output-format json execution info "$counter" 2>/dev/null | jq .cumulative_metadata
```

## Choosing an Approach

| Situation | Use |
|-----------|-----|
| A fixed set of values to try | A task of type `grid-search` |
| A range to sample from | A task of type `random-search` |
| A hand-picked list of complete configurations | A task of type `manual-search` |
| A large search space and budget for many runs | A task of type `bayesian-tpe` |
| Each run depends on what the last one showed, or the change is in code and not in a parameter | Separate executions with a shared tag. See "An Agent-Led Search" |

A task is one object in Valohai that owns its executions, limits how many are queued at once, and can stop itself.
Prefer it whenever the plan fits in YAML.

## Defining a Task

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
          start: -4
          end: -1
          count: 4
          base: 10
          integerify: false
      - name: batch_size
        style: multiple
        rules:
          items: [32, 64]
```

This creates 4 × 2 = 8 executions.
Step parameters the task does not list keep their defaults.

`vh task run` has no `--time-limit`.
Put the limit on the step the task runs, so one stuck run cannot hold the task open:

```yaml
- step:
    name: train
    time-limit: 30m
```

### Parameter Styles

Every rule in the "Required rules" column must be present.
`vh lint` does not check rules; a missing one is only reported when the task is started, as `missing rule 'start'`.

| Style | Required rules | Values produced |
|-------|----------------|-----------------|
| `single` | `value` | One fixed value |
| `multiple` | `items` (a list) | Each item |
| `linear` | `start`, `end`, `step` | `start`, `start + step`, ... up to and including `end` |
| `logspace` | `start`, `end`, `count`, `base`, `integerify` | `count` values from `base^start` to `base^end`. `start: -3, end: -1, count: 3, base: 10` gives 0.001, 0.01, 0.1 |
| `random` | `min`, `max`, `count`, `distribution`, `integerify` | `count` samples between `min` and `max`. Use `distribution: uniform` |

Set `integerify: true` for an integer parameter and `false` for a float.
`linear` and `logspace` take `start` and `end`; some published examples show `min`/`max`/`count` for them, and the API rejects that form.

### Task Types

| Type | What it runs | Keys that matter |
|------|--------------|------------------|
| `grid-search` (default) | Every combination of the listed values | `parameters` |
| `random-search` | Random samples | `parameters` with `random` style, `execution-count`. Set `execution-count` and the rule's `count` to the same number |
| `manual-search` | Exactly the configurations you list | `parameter-sets` in place of `parameters` |
| `bayesian-tpe` | Batches chosen by an optimizer from earlier results | `execution-count`, `execution-batch-size`, `optimization-target-metric`, `optimization-target-value` |

Manual search:

```yaml
- task:
    name: candidates
    step: train
    type: manual-search
    parameter-sets:
      - {learning_rate: 0.5, epochs: 1}
      - {learning_rate: 0.05, epochs: 2}
```

Bayesian optimization:

```yaml
- task:
    name: tune
    step: train
    type: bayesian-tpe
    execution-count: 40
    execution-batch-size: 4
    maximum-queued-executions: 4
    optimization-target-metric: val_loss
    optimization-target-value: 0.0
    parameters:
      - name: learning_rate
        style: multiple
        rules:
          items: [0.0001, 0.0003, 0.001, 0.003, 0.01]
```

- Parameters must use the `multiple` style.
  `linear` and `random` are rejected with `parameter style ... is invalid for Bayesian Tpe tasks`.
- `optimization-target-value` is the value the optimizer steers toward.
  Set it to the best value the metric could reach: `0` for a loss, `1` for an accuracy.
- The optimizer can pick the same values more than once.
- The first runs are random, so with a small `execution-count` the task is in effect a random search.
  Use a grid for small spaces.

### Other Task Keys

| Key | Effect |
|-----|--------|
| `maximum-queued-executions` | How many of the task's executions may be queued or running at once. Always set it |
| `on-child-error` | `continue-and-complete`, `continue-and-error` or `stop-all-and-error`. Use `stop-all-and-error` while a sweep is new, so a bug does not fail every run |
| `stop-condition` | Expression over the metrics, such as `loss < 0.05`. When one execution reports a match, the task stops and ends as `stopped`. Its remaining executions still exist, with status `stopped` and no metrics, so leave them out when counting results |
| `tags` | Tags for the task and its executions |
| `reuse-children` | Allow reuse of earlier successful executions with the same configuration |

## Running a Task

```shell
vh lint
vh task run --help                    # ends with the list of tasks

out=$(vh task run lr-sweep --adhoc --environment azure-westeurope-f2sv2 \
        --title "sweep: learning rate and batch size" --tag agent --tag agent-lr-sweep 2>&1 < /dev/null)
task=$(printf '%s\n' "$out" | sed -n 's/.*Task !\([0-9]*\) created.*/\1/p')
[ -n "$task" ] || { printf '%s\n' "$out" >&2; exit 1; }
```

- Flags after the task name give a fixed value to step parameters the task does not vary, and override inputs: `vh task run lr-sweep --adhoc --epochs=5`.
  Names follow the rules of `vh execution run`: `learning_rate` is passed as `--learning-rate`.
- `--max-queued N` and `--on-child-error` override the YAML for one run.
- `--tag` tags the task and its executions.
  Repeatable.
  Use `agent` and one `agent-<purpose>` tag, as `valohai-run` describes.
- `--title` names the task.
  Its executions have no title of their own, so the task's title is what people see.
- `--environment` takes the environment's slug, from `vh environments`.

### Following a Task

```shell
vh --output-format json task list --count 10 2>/dev/null \
  | jq -c --argjson n "$task" '.[] | select(.counter == $n)
      | {status, n_executions, summary: (.status_summary | with_entries(select(.value > 0)))}'
```

`status_summary` counts the executions by state, such as `{"count": 8, "complete_count": 5, "started_count": 3}`.
The task is finished when `status` is `complete`, `error` or `stopped`.
To wait:

```shell
while :; do
  state=$(vh --output-format json task list --count 20 2>/dev/null \
    | jq -r --argjson n "$task" '.[] | select(.counter == $n) | .status')
  case "$state" in complete|error|stopped) break ;; esac
  sleep 30
done
```

If `$task` is empty the loop never ends, which is why the capture above checks it.

Stop a task and all its executions with `vh task stop "$task"`.

## Reading Results

The execution list carries each run's latest metrics, so one call ranks a whole task:

```shell
# Best five by loss, lowest first
vh --output-format json execution list --count 200 2>/dev/null \
  | jq -r --argjson n "$task" '
      [.[] | select(.task_counter == $n and .status == "complete" and .cumulative_metadata.loss != null)]
      | sort_by(.cumulative_metadata.loss) | .[0:5][]
      | "\(.counter)\t\(.cumulative_metadata.loss)"'
```

For a metric where higher is better, add `| reverse` after `sort_by(...)`.
To select by tag in place of a task, use `select(.tags | index("agent-lr-sweep"))`.
`--count 200` is a window over the project's newest executions; raise it on a busy project.

The list does not include parameters.
Read them for the runs you care about, here the best three:

```shell
vh --output-format json execution list --count 200 2>/dev/null \
  | jq -r --argjson n "$task" '
      [.[] | select(.task_counter == $n and .status == "complete" and .cumulative_metadata.loss != null)]
      | sort_by(.cumulative_metadata.loss) | .[0:3][].counter' \
  | while read -r c; do
      vh --output-format json execution info "$c" 2>/dev/null \
        | jq -c '{counter, parameters, loss: .cumulative_metadata.loss, link: .urls.display}'
    done
```

For a table of all metrics across a set of runs, use `summarize`.
It takes counters and ranges, not a task, and on a shared project a task's counters are not always consecutive, so derive them:

```shell
vh --output-format json execution list --count 200 2>/dev/null \
  | jq -r --argjson n "$task" '.[] | select(.task_counter == $n) | .counter' \
  | xargs vh --output-format csv execution summarize 2>/dev/null | tail -n +2
```

`summarize` prints a line `fetching information` before the data, which `tail -n +2` removes.
It shows metrics and duration, not parameters, and it skips executions that have not started.

Before trusting a ranking:

- Failed and stopped runs, and runs that did not print the metric, are missing from it.
  Compare the row count with `status_summary`.
- If the best value is at the edge of the range tried, extend the range and run again.
- Rerun the top candidates with another seed before declaring a winner on a small difference.

## An Agent-Led Search

Use this when each round depends on the last, or when the change is to code or data and not to a parameter.

Agree the budget with the user before the first run: the metric and its direction, the maximum number of runs or hours, the environment, and when to stop.

```shell
tag="agent-lr-search-$(date +%Y%m%d)"       # one tag per search
```

Each round:

1. **Propose** the values to try, changing one thing per round.
2. **Run** the candidates in parallel, each with the tag and a time limit, and keep the counters:

```shell
counters=""
for lr in 0.001 0.003 0.01; do
  c=$(vh execution run train --adhoc --environment azure-westeurope-f2sv2 --tag agent --tag "$tag" --time-limit 30m \
        --title "lr search: lr=$lr" --learning-rate="$lr" 2>&1 < /dev/null \
      | sed -n 's/.*Execution #\([0-9]*\) created.*/\1/p')
  [ -n "$c" ] || { echo "run with lr=$lr was not created" >&2; break; }
  counters="$counters $c"
done
```

3. **Wait** until this prints `0`:

```shell
vh --output-format json execution list --status incomplete 2>/dev/null \
  | jq --arg tag "$tag" '[.[] | select(.tags | index($tag))] | length'
```

4. **Read** the results with the ranking command above, selecting by tag.
   Send failed runs to `valohai-debug`; do not count them as bad results.
5. **Decide:** narrow the range around the best value, move to the next parameter, or stop.

Stop when the budget is used, the metric has not improved for two rounds, or the target is met.

Keep a log of the rounds as you go: hypothesis, counters, best value.
Tags and titles make the runs findable in the web UI, but the reasoning lives only in your notes.

Code changes between rounds are safe with `--adhoc`: each run uploads the working directory as it is at that moment, and `commit.identifier` in the execution info shows which upload a run used.
Commit the winning state to Git before reporting, so the result can be reproduced from a real commit.

## Keeping Experiments Within Limits

A sweep is usually over the threshold in `valohai-run` ("Before Starting Something Costly"): show the user the plan, with the number of executions and the most it can cost, before the first `vh task run`.

- Set `maximum-queued-executions` on every task, and start at most that many executions at once in an agent-led round.
- Count the runs a grid multiplies out to before starting it.
- Give the step a `time-limit`, and pass `--time-limit` on separate executions.
- Start with a short version of the run (fewer epochs, a data sample) to find the promising region, then rerun the best few in full.
- Check the environment's price with `vh environments --price`, and multiply by the expected run time and run count.
- Before starting more, check what is still running: `vh --output-format json execution list --status incomplete`.

## Reporting Back

Give the user:

1. What was searched: parameters, ranges, and the number of runs, including how many failed.
2. The best run: its counter, link, parameters and metric, next to the baseline's.
3. How sure you are: whether the best value was confirmed by a repeat, and whether it sits at the edge of the range.
4. The task counter or the tag, so they can open the whole set in the web UI.
