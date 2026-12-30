---
name: valohai-llm-evaluate
description: Evaluate LLMs, prompts and configurations and track the results in Valohai LLM with the valohai-llm Python library. Use this skill when a user wants to compare models or prompts on a set of test cases, write or instrument an LLM evaluation script, post evaluation results (metrics and labels) to Valohai LLM, run a task defined in Valohai LLM over its parameters and datasets, or see what each evaluation cost. Triggers on mentions of LLM evals, prompt evaluation, LLM-as-judge, Valohai LLM, valohai-llm, post_result or VALOHAI_LLM_API_KEY. For comparing trained ML models on Valohai executions, use valohai-evaluate instead.
license: Apache-2.0
metadata:
  author: valohai
  version: "1.0"
compatibility: Requires Python 3.11+ and the valohai-llm package (pip install valohai-llm), and a Valohai LLM workspace API key. Cost per result also needs Valohai Conduit. Designed for Claude Code or similar AI coding agents.
---

# Evaluating LLMs with Valohai LLM

[Valohai LLM](https://llm.valohai.com) collects the results of LLM evaluations and compares them by model, prompt, dataset or any other label.
An evaluation script posts one result per test case with the `valohai-llm` library; the web UI does the comparing.

Related skills:

- `valohai-llm-costs`: Conduit, the proxy that records what each LLM call cost.
  With it, every result here also shows its cost.
- `valohai-evaluate`: comparing trained models on Valohai executions.
  That is a different product.

## What Needs a Person

An agent works with a workspace **API key**.
The key can post results, fetch the workspace's active task, and receive usage from Conduit.
It cannot do the rest:

| Needs the web UI, signed in | Why it matters |
|-----------------------------|----------------|
| Create a workspace and its API key | Ask the user to do this first, and to set `VALOHAI_LLM_API_KEY` in the environment. Do not ask them to paste the key |
| Read results back: tables, comparisons, costs | After a run, report what you posted and give the user the link; you cannot check the charts yourself |
| Create a task with a parameter grid, upload datasets, mark a task active | Only needed for "Run a Task Defined in the UI" below |

So the default is the first approach below, which needs nothing but the key.

**Do not look for a way to read results with the key. There is none.**
The library has no function for it, and the server's other endpoints answer a key with `401`, or with a redirect to the sign-in page for a path that does not exist.
Searching the library's source, the server's OpenAPI document or likely URLs finds only the three endpoints above.

Confirm what arrived from the sending side instead, and say that this is what the confirmation rests on:

- **Results:** every `post_result` call returned a dict with `created: True`. Count them against the number of cases you ran.
- **Costs:** Conduit's records show each call linked to a result and sent on, with the query in "Cost per Result" below.

When the user asks you to verify beyond that, tell them the remaining check is theirs to do in the web UI, and where to look.

## Setup

```shell
pip install valohai-llm        # or: uv add valohai-llm
```

| Variable | Meaning |
|----------|---------|
| `VALOHAI_LLM_API_KEY` | The workspace's API key. Required |
| `VALOHAI_LLM_URL` | A self-hosted installation's address. Default `https://llm.valohai.com` |
| `VALOHAI_LLM_PROXY_URL` | Conduit's address, such as `http://127.0.0.1:8080`. Links LLM calls to results for cost (see "Cost per Result") |
| `VALOHAI_LLM_REQUIRE_API_KEY` | Set to `1` to fail at import when the key is missing |

**Without the key nothing is posted and nothing fails.**
`post_result` prints a warning and returns `None`, and the script exits with 0.
Set `VALOHAI_LLM_REQUIRE_API_KEY=1` for any run whose results matter, or check the return value.

## Post Results from Your Own Loop

This works with the key alone.
A result is one evaluated case: which task it belongs to, labels to group by, and numeric metrics.

```python
import json
import valohai_llm
from anthropic import Anthropic

client = Anthropic()
CASES = [
    {"id": 1, "question": "What is 2+2?", "expected": "4", "category": "math"},
    {"id": 2, "question": "Capital of Finland?", "expected": "Helsinki", "category": "geography"},
]

traces = []
for model in ["claude-haiku-4-5", "claude-sonnet-4-6"]:
    for case in CASES:
        with valohai_llm.eval_scope() as trace_id:
            reply = client.messages.create(
                model=model, max_tokens=64,
                messages=[{"role": "user", "content": case["question"]}],
            )
            answer = reply.content[0].text
            posted = valohai_llm.post_result(
                task="qa-accuracy",
                labels={"model": model, "category": case["category"]},
                metrics={"correct": float(case["expected"] in answer),
                         "output_tokens": reply.usage.output_tokens},
            )
        assert posted is not None, "result was not posted: is VALOHAI_LLM_API_KEY set?"
        traces.append(trace_id)

with open("traces.json", "w") as f:
    json.dump(traces, f)
```

- **`task`** is a name.
  The first result with a new name creates the task, so no setup is needed in the UI.
  Use one task per question you are asking ("qa-accuracy"), not one per run.
- **`labels`** are what results are grouped and filtered by: model, prompt version, dataset, category.
  Put everything you will want to compare by in a label.
- **`metrics`** must be numbers.
  A value that is not a number (text, `None`) is dropped without an error; booleans are kept.
  Turn a pass or fail into `1.0` or `0.0`, and put text into a label or leave it out.
- **`eval_scope()`** marks which LLM calls belong to this result.
  Make the calls and `post_result` inside it.
  It costs nothing without Conduit and is what makes cost per result work with it.
  It gives the trace ID that links the calls to the result: keep them, as above, to check the link after the run (see "Cost per Result").
- **One run** is one process of the script: every result it posts carries the same run ID.
  The task's Compare page opens on its latest run, so post every model you compare from the same run, with one script that loops over them, not one invocation per model.
  Results from separate runs appear side by side only when the user picks "All runs".
- **`post_result`** returns the result's `id`, `created` and `task_name`.
  It raises on a rejected key (`401`) or an unreachable server.

Report to the user how many results were posted, under which task and labels, and where to look: the task's Compare page, which opens on its latest run.

### Scoring

The library records scores; it does not produce them.
Compute each metric in your loop:

- **Exact or contained answer:** `float(expected in answer)`.
- **Structured output:** parse it, and score `0.0` when parsing fails instead of skipping the case.
- **Judged by a model:** a second LLM call that returns a number.
  Make it inside the same `eval_scope()`, so its cost counts toward the result, and put the judge's model in a label.

Keep failed cases as results with a failing score.
A case that is skipped disappears from the averages and makes the model look better.

## Cost per Result

With Conduit running (see `valohai-llm-costs`), each result shows what its LLM calls cost.
Three things must be true:

1. **The calls go through Conduit:** the SDK's base URL points at it.
   Check which variable or argument the code takes its base URL from; `valohai-llm-costs` says how to confirm the calls arrive.
2. **The library knows where Conduit is:** `VALOHAI_LLM_PROXY_URL` is Conduit's address.
   The library then adds a run ID and a trace ID to every request it sees going there.
3. **Conduit sends usage to the same workspace:** it runs with the same `VALOHAI_LLM_API_KEY`, and `VALOHAI_LLM_URL` if the installation is self-hosted.

```shell
# terminal or background process 1, in the directory with conduit.toml
export VALOHAI_LLM_API_KEY=...          # set by the user
conduit proxy

# the evaluation
export ANTHROPIC_BASE_URL=http://127.0.0.1:8080/anthropic
export VALOHAI_LLM_PROXY_URL=http://127.0.0.1:8080
python evaluate.py
```

No change to the script is needed beyond `eval_scope()`.
The HTTP libraries behind the OpenAI, Anthropic and Mistral SDKs (`httpx`, `requests`, `aiohttp`) are covered.

Check the link from Conduit's side after a run, since you cannot read the costs from Valohai LLM.
Look up the trace IDs the run kept, not the calls of the last few minutes: a time window counts an earlier run's calls and misses the start of a long one.

```shell
sqlite3 -header conduit.db <<'SQL'
WITH posted(trace) AS (SELECT value FROM json_each(readfile('traces.json'))),
     calls AS (SELECT json_extract(vh_headers_json, '$."x-vh-trace-id"') AS trace, sent_at
               FROM identity)
SELECT (SELECT COUNT(*) FROM posted) AS results,
       (SELECT COUNT(DISTINCT trace) FROM calls WHERE trace IN (SELECT trace FROM posted)) AS linked,
       (SELECT COUNT(*) FROM calls WHERE trace IN (SELECT trace FROM posted)) AS calls,
       (SELECT COUNT(*) FROM calls WHERE trace IN (SELECT trace FROM posted)
                                     AND sent_at IS NOT NULL) AS sent;
SQL
```

- `linked` lower than `results`: Conduit has no call for the rest of the results.
  Either their calls bypassed Conduit, or `VALOHAI_LLM_PROXY_URL` does not match the address the SDK calls, so the calls arrived without a trace.
  Host and port must be the same in both; `localhost` and `127.0.0.1` do not match each other.
  `valohai-llm-costs` says how to confirm that calls arrive at all.
  Fix the cause and run the evaluation again as a whole.
  Do not measure costs in a separate run: its calls are not linked to the results already posted.
- `calls` can be higher than `linked`: a result with a judge, a retry or several steps has several calls.
- `sent` lower than `calls`: Conduit has not sent those calls to Valohai LLM yet, has no API key, or cannot reach it.
  Records are sent every few seconds, so look again before deciding.
  Tagged calls are sent even when they are not linked, so `sent` alone does not show that the link works.

`task.run` (below) does not hand back trace IDs.
For it, note the time before the run in Conduit's format, `datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%S.%fZ")`, and count the calls stored since then:

```shell
sqlite3 -header conduit.db "
  SELECT COUNT(*) AS calls,
         SUM(json_extract(vh_headers_json, '\$.\"x-vh-trace-id\"') IS NOT NULL) AS linked,
         SUM(sent_at IS NOT NULL) AS sent
  FROM identity WHERE stored_at >= '2026-12-30T10:15:00.000000Z'"
```

Calls from anything else using the same Conduit in that time are counted too.

## Run a Task Defined in the UI

The other approach puts the parameter grid and the test data in Valohai LLM, so people can change them without touching code.
It needs a person to create the task in the web UI, give it parameters such as `{"model": ["a", "b"]}`, attach dataset versions, and mark it active.

```python
import valohai_llm

def evaluate(*, params: dict, item: dict) -> dict:
    answer = call_llm(model=params["model"], question=item["question"])
    return {"correct": float(item["expected"] in answer)}

task = valohai_llm.get_current_task()
results = task.run(evaluate, item_labels=["category"])
print(f"posted {len(results)} results for {task.name}")
```

- `get_current_task()` returns the workspace's one active task.
  With none it fails with `404 No active task found`: a task created by `post_result` is not active, so this approach cannot follow the first one without a visit to the UI.
- `task.run` calls the function for every combination of parameter values and dataset items, inside an `eval_scope()`, and posts each result with the parameters as labels.
- The function takes keyword arguments `params` and `item` and returns a dict of numbers.
- `item_labels` names the item fields to add as labels.
- **A call that raises is logged and skipped.**
  `task.run` still returns normally, with fewer results.
  Compare `len(results)` with the number of combinations you expected, and treat a difference as a failure.
- Datasets are `.jsonl`, `.csv`, `.tsv` or `.json` files; an item's `id` field identifies it, or its position when there is none.

## Running the Evaluation on Valohai

An evaluation script is ordinary code, so it runs as a Valohai step like any other (see `valohai-yaml-step` and `valohai-run`).
That gives it a versioned commit, versioned test data as an input, and a record of each run.

- Store `VALOHAI_LLM_API_KEY` and the provider's key as secret project environment variables (see `valohai-operate`), not in `valohai.yaml`.
- Read the test cases from an input (see `valohai-data`).
- Pass something that identifies the run in `metadata`, such as the commit or a run name given as a parameter, so a result can be traced to the execution that made it.
- Set `VALOHAI_LLM_REQUIRE_API_KEY=1` in the step's environment, so a missing key fails the execution instead of completing with nothing posted.

## Edge Cases

- **Rerunning a script posts the results again, as a new run.**
  Compare opens on the latest run, but with "All runs" picked it averages every run together under the same labels.
  Add a label that tells runs apart, such as a prompt version or a date, when the runs are not meant to be pooled.
- **A test run after the full one hides it.**
  Compare opens on the latest run, and results cannot be deleted with the key.
  Try the script on a case or two before the full run, or under another task name.
- **A `dataset` label containing `/`** is split into `dataset` and `dataset_version`.
- **Langfuse:** when the `langfuse` package is in use, the library records each result's trace link by itself.
  Turn that off with `VALOHAI_LLM_NO_LANGFUSE_HOOK=1`, or every hook with `VALOHAI_LLM_NO_HOOKS=1`.
- **Logging:** `VALOHAI_LLM_LOG=debug` shows each request the library makes.
- **Nothing appears in the UI:** check, in order, that `post_result` returned a dict, that the key belongs to the workspace you are looking at, and that `VALOHAI_LLM_URL` names the installation you are looking at.
