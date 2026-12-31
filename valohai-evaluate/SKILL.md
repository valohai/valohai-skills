---
name: valohai-evaluate
description: Decide which Valohai run produced the best model, check that the choice is sound, and record it, using the Valohai CLI (vh). Use this skill when a user wants to compare a candidate model against a baseline or the production model, evaluate several trained models on the same test data, pick a winner from a sweep, trace which code, data and parameters produced a model, mark a model file with an alias, or read the model catalog and its versions. Triggers on mentions of model evaluation, model comparison, model registry or catalog, promoting a model, datum aliases, or vh model on Valohai.
license: Apache-2.0
metadata:
  author: valohai
  version: "1.0"
compatibility: Requires valohai-cli installed (pip install valohai-cli), a Valohai token or saved login, a linked project, and jq. The Valohai MCP server, when connected, can run and compare the evaluations; aliases and the model catalog need the CLI. Designed for Claude Code or similar AI coding agents.
---

# Evaluate and Promote Models on Valohai

Compare trained models fairly, pick one, and record the choice, using the `vh` CLI.

Related skills:

- `valohai-agent-usage`: choosing between the MCP tools and `vh`, authentication, project selection and JSON output.
  Read it first.
- `valohai-experiment`: producing the candidates.
  This skill starts where a sweep or search ends.
- `valohai-llm-evaluate`: evaluating LLMs and prompts with Valohai LLM, which is a different product.
- `valohai-run`: starting and waiting for the evaluation runs.
- `valohai-metrics` and `valohai-data`: making code print metrics and read inputs.

## What Makes a Comparison Fair

The metrics stored with a training run were measured by that run, on whatever data it held out.
They rank the runs of one sweep, but do not settle whether a new model beats last month's.

To compare models you intend to act on:

1. Use **one evaluation step**, at one code version.
2. Give it **one fixed test set**, referred to by a `datum://` URL or an alias, not by a path that can change.
3. Run it once **per model**, baseline included.
4. Compare the metrics of those evaluation runs, not of the training runs.

Agree with the user before running anything: the metric and its direction, the baseline, the test set, and the margin that counts as better.

## The Evaluation Step

It takes the model and the test data as inputs and prints the metrics as one JSON line:

```yaml
- step:
    name: evaluate
    image: python:3.12
    command: python evaluate.py
    inputs:
      - name: model
      - name: test-data
        default: datum://test-set-v3
```

```python
# evaluate.py prints, as its last line:
print(json.dumps({"accuracy": acc, "f1": f1, "n_examples": n}))
```

Print the size of the test set too: a mismatch in `n_examples` between two evaluation runs means they did not see the same data.

Inside the run, an input's files are at `/valohai/inputs/<input name>/<original file name>`, so the model above is at `/valohai/inputs/model/model.pt`.

## Finding the Candidates

A candidate is an output file of a training execution.
List an execution's outputs to get the file's ID:

```shell
vh --output-format json execution outputs "$counter" 2>/dev/null \
  | jq -r '.[] | [.name, "datum://" + .id, .size] | @tsv'
```

To gather the best few from a sweep (see `valohai-experiment` for the ranking):

```shell
work=$(mktemp -d)                 # scratch space outside the project

# One counter per line
vh --output-format json execution list --count 200 2>/dev/null \
  | jq -r --argjson n "$task" '
      [.[] | select(.task_counter == $n and .status == "complete" and .cumulative_metadata.val_loss != null)]
      | sort_by(.cumulative_metadata.val_loss) | .[0:3][].counter' > "$work/candidates.txt"
```

The baseline is usually behind an alias such as `datum://model-prod`.
List aliases and what they point to:

```shell
vh --output-format json alias list 2>/dev/null \
  | jq -r '.[] | [.name, .datum.name, "datum://" + .datum.id, "#\(.datum.output_execution.counter // "-")"] | @tsv'
```

## Running the Evaluations

Start one evaluation per model, in parallel, and record which evaluation belongs to which model.

Keep the bookkeeping files in `$work`, **outside** the project directory.
Each `--adhoc` run uploads the directory as it is, so a file that changes between runs gives every evaluation a different code version.

```shell
tag="agent-eval-$(date +%Y%m%d)"
model_file=model.pt               # the output file name of the training step
: > "$work/eval-map.tsv"

# candidates.txt holds one training execution counter per line
while read -r c; do
  datum=$(vh --output-format json execution outputs "$c" 2>/dev/null \
    | jq -r --arg f "$model_file" '.[] | select(.name == $f) | .id')
  [ -n "$datum" ] || { echo "#$c has no output named $model_file" >&2; continue; }
  e=$(vh execution run evaluate --adhoc --environment azure-westeurope-f2sv2 --tag agent --tag "$tag" --time-limit 30m \
        --title "eval of #$c" --model="datum://$datum" 2>&1 < /dev/null \
      | sed -n 's/.*Execution #\([0-9]*\) created.*/\1/p')
  printf '%s\t%s\n' "$c" "$e" >> "$work/eval-map.tsv"
done < "$work/candidates.txt"

# The baseline, through its alias
e=$(vh execution run evaluate --adhoc --environment azure-westeurope-f2sv2 --tag agent --tag "$tag" --time-limit 30m \
      --title "eval of baseline" --model=datum://model-prod 2>&1 < /dev/null \
    | sed -n 's/.*Execution #\([0-9]*\) created.*/\1/p')
printf '%s\t%s\n' baseline "$e" >> "$work/eval-map.tsv"
```

Check the map afterwards: a row with an empty second column is an evaluation that was not created.

An alias is resolved to a file when the execution is created.
The execution records the file's ID, so the evaluation stays tied to the exact model even if the alias moves later.

Wait until this prints `0`:

```shell
vh --output-format json execution list --status incomplete 2>/dev/null \
  | jq --arg tag "$tag" '[.[] | select(.tags | index($tag))] | length'
```

## Reading the Comparison

```shell
while IFS=$'\t' read -r model eval; do
  vh --output-format json execution info "$eval" 2>/dev/null \
    | jq -r --arg model "$model" '[$model, .counter, .status, .cumulative_metadata.accuracy, .cumulative_metadata.f1, .cumulative_metadata.n_examples] | @tsv'
done < "$work/eval-map.tsv"
```

Before naming a winner:

- Every evaluation is `complete`.
  An `error` is a missing result, not a bad score.
  Use `valohai-debug`.
- `n_examples` is the same in every row.
- Every evaluation ran the same code: `.commit.identifier` is identical across them.
- Each evaluation's `inputs` show the model you meant: `vh --output-format json execution info "$eval" | jq '.inputs'`.
- The difference to the baseline is larger than the agreed margin.
  If it is close, say so; do not round a tie into a win.
  Without a baseline, say that the result only ranks the candidates against each other.
- More than one metric was read.
  A model that gains on accuracy and loses on latency or on a slice the user cares about is a trade, not a win.

### With the MCP Tools

When the Valohai MCP server is connected:

- `compare_executions` on two evaluation runs returns their commit, image, command, parameters, inputs and metrics side by side.
  That covers three of the checks above in one call: the same code, the intended model in `inputs`, and the metric values.
  It compares two runs; for more candidates, compare each with the baseline, or use the loop above.
- `get_execution_report` on one run lists its metrics and its output files with their `datum://` URLs.
- `start_execution` can run the evaluation step once per model when the step is in a pushed commit: pass the model's `datum://` URL in `inputs`.
  It sets no tag, so keep the counters it returns.

Finding candidates by tag or task, aliases and the model catalog are CLI work.

## Lineage of the Winner

Before promoting a model, write down where it came from.
Start with the training execution:

```shell
vh --output-format json execution info "$winner" 2>/dev/null \
  | jq '{counter, step, image, command: .interpolated_command, parameters,
         inputs: [.inputs[] | {name, urls}],
         commit: .commit.identifier, adhoc: .commit.adhoc,
         environment: .environment.slug, link: .urls.display}'
```

To trace its inputs back to earlier runs and dataset versions, see `valohai-run`.

Check two things:

- **`adhoc` is `false`.** An ad-hoc run used an upload of a working directory, which nobody can rebuild from the repository.
  If the winner is ad-hoc, commit and push the code, run `vh project fetch`, and retrain with `--commit` before promoting.
  Then evaluate the retrained model, with the evaluation step run from the same commit.
- **The inputs are `datum://` or versioned URLs.** An input such as `s3://bucket/latest.csv` may hold different data today.

## Recording the Choice

### Alias

An alias is a name that points at one file, and it can be moved.
`datum://model-prod` as an input gives the file the alias points to at that moment.
Aliases are set by the run that writes the file, through a metadata file next to the output:

```python
import json

# after saving /valohai/outputs/model.pt
with open("/valohai/outputs/model.pt.metadata.json", "w") as f:
    json.dump({"valohai.alias": "model-candidate", "valohai.tags": ["validated"]}, f)
```

The metadata file is named after the output file with `.metadata.json` appended.
If the alias exists, it moves to the new file.

The CLI cannot create or move an alias, or add a tag, for a file that already exists.
Either the user sets it in the web UI under the project's data aliases, or you run a small step that takes the winning file as input, copies it to `/valohai/outputs/` and writes the metadata file.
The copy is a **new file** with its own ID, produced by the copying run; the alias points at it, not at the training run's output.
Put the training execution's counter in the copying run's `--title` so the trail is visible.

Confirm that the alias and tags landed:

```shell
vh --output-format json execution outputs "$counter" 2>/dev/null \
  | jq -c '.[] | {name, id, tags, aliases: [.aliases[].name]}'
```

Because an alias moves silently, do not let a training step set the production alias on every run.
Have training set a candidate alias, and move the production alias only after evaluation.

### Model Catalog

The model catalog holds named models with numbered versions and an approval status, shared across projects.
A version is created by the run that writes the model file, by naming the model in the metadata file:

```python
json.dump({"valohai.model-versions": ["model://customer-churn/"]}, f)
```

The trailing slash asks for a new version of the model `customer-churn`, which must already exist in the catalog.
A version starts as `pending`; approving or rejecting it is done by a person in the web UI.
As an input, `model://customer-churn/3` is version 3 and `model://customer-churn/latest` is the latest approved version.

The CLI reads the catalog and does not write to it.

```shell
vh model list                                  # all models you can see
vh model list --name churn --tag production    # filter
vh model info customer-churn                   # details and versions
vh model versions customer-churn --status approved
vh model version customer-churn 3              # one version, with its source executions and files
```

- `MODEL` is a name, matched by prefix, or an ID.
  If a prefix matches several models, use the ID from `vh model list --quiet`, which prints one `name<TAB>id` per line.
  `N` is the version's `counter`.
  The `--name` filter of `vh model list` matches anywhere in the name.
- Version statuses are `creating`, `pending`, `approved` and `rejected`.
- All of these honour `--output-format json`.
  The JSON of `vh model version` has three parts: `version`, `source_executions` (with their `parameters` and `cumulative_metadata`) and `source_data`.
- `vh model describe MODEL` and `vh model version MODEL N --describe` print Markdown written for an agent to read: metadata, tags, descriptions, notes, source executions and files.
  Prefer them to understand a model, and JSON to compute on it.

To compare a candidate with what is approved now:

```shell
vh --output-format json model versions customer-churn --status approved --count 1 2>/dev/null \
  | jq '.[0] | {counter, status, source: .source.title, created: .ctime}'
vh --output-format json model version customer-churn 3 2>/dev/null \
  | jq '.source_executions[] | {counter, parameters, metrics: .cumulative_metadata}'
```

Then evaluate both with the evaluation step, giving `--model=model://customer-churn/3` for the approved one.

## Reporting Back

Give the user a decision they can check:

1. The table: each model with its file ID, its evaluation execution and status, and the metrics, with the baseline in the first row and the direction of the metric stated.
2. The recommendation and the margin, or a plain statement that there is no clear winner.
3. The winner's lineage: training execution link, commit, parameters, and data inputs.
4. What was recorded (alias, tags, model version) and what still needs a person, such as approving the version or moving the production alias.

Promotion to production is the user's decision.
Prepare it, and leave the final move to them unless they asked you to make it.
