---
name: valohai-migrate-project
description: Move an existing ML project onto Valohai from start to finish. Use this skill when a user wants to migrate a codebase, repository or training script to Valohai, port a project from local runs, notebooks, shell scripts, SageMaker, Vertex AI, Azure ML, Kubeflow, Airflow or another platform, or asks where to start with Valohai for existing code. Gives the order of work, the check after each stage, and which Valohai skill to use for each. Triggers on mentions of migrating to Valohai, porting or onboarding an existing ML project, or "make this run on Valohai".
license: Apache-2.0
metadata:
  author: valohai
  version: "1.0"
compatibility: Requires valohai-cli installed (pip install valohai-cli) and a Valohai account. Designed for Claude Code or similar AI coding agents.
---

# Migrate an ML Project to Valohai

The order of work for bringing an existing codebase onto Valohai.
Each stage names the skill that holds the details; this skill holds the sequence and the checks between stages.

## Principles

- **Change as little code as possible.** Valohai is configured in `valohai.yaml`.
  The code keeps reading command-line arguments and files, and stays runnable outside Valohai.
- **Get one step running end to end before touching the next.**
- **Verify with a real run after every stage.** Use a small machine, little data and a time limit.
- **Do not migrate what the user did not ask for.** Leave orchestration, serving and scheduling for later unless they are in scope.

## Stage 0: Survey

Read the project before changing it, and note:

- the entry points (scripts, `Makefile`, notebooks, CI files) and which one's output is another's input
- how they are configured: constants, argparse, config files, environment variables
- where data comes from and goes: cloud SDK calls, hardcoded paths, mounted volumes
- what metrics they log, and to which experiment tracker
- what they need to run: dependencies, `Dockerfile`, GPU and memory, secrets

Agree the scope with the user: which entry points to migrate first, and what "done" means for each.

## Stage 1: Project and Access

Use `valohai-project-setup` to install the CLI, log in, and create or link the project.
In an unattended session read `valohai-agent-usage` first.

**Check:** `vh project status` prints the project.

## Stage 2: One Step

Use `valohai-yaml-step` to write a `valohai.yaml` with a single step for the simplest entry point: Docker image, dependency installation, and the command as it is run today.
Start the command list with `set -e`.

Then run it with `valohai-run`:

```shell
vh lint
vh execution run <step> --adhoc --environment <slug> --time-limit 30m \
    --title "migration: first run of <step>" --tag agent --tag agent-migration
```

Keep the counter each run prints.
The checks below use it as `$counter`; on a shared project `latest` may be someone else's run.

The run may fail on data access at this point.
The aim is an image that starts and code that imports.

**Check:** the execution starts and the log shows the program running.
Use `valohai-debug` if it does not.

## Stage 3: Parameters

Use `valohai-parameters` to declare the values people change between runs, and pass them with `{parameters}`.

**Check:** override one from the command line and confirm it in the execution's `interpolated_command`:

```shell
vh --output-format json execution info "$counter" 2>/dev/null | jq '{parameters, command: .interpolated_command}'
```

## Stage 4: Data

Use `valohai-data` to replace cloud SDK downloads and hardcoded paths with inputs under `/valohai/inputs/`, and to write results to `/valohai/outputs/`.
Credentials move out of the code: data stores are configured in Valohai, and remaining secrets become project environment variables (`valohai-operate`).

To keep the code runnable outside Valohai, read both directories from the environment variables Valohai sets:

```python
import os

INPUTS = os.environ.get("VH_INPUTS_DIR", "/valohai/inputs")
OUTPUTS = os.environ.get("VH_OUTPUTS_DIR", "/valohai/outputs")
```

Outside Valohai, set the two variables to local directories.
`valohai-run` has a rehearsal that uses them to try the script before its first run.

**Check:** the execution completes, and `vh execution outputs "$counter"` lists the files you expect.

## Stage 5: Metrics

Use `valohai-metrics` to print metrics as JSON lines.
An existing experiment tracker can stay; the two run side by side.

**Check:** `cumulative_metadata` in the execution info is not `null`.

## Stage 6: Remaining Steps

Repeat stages 2 to 5 for each other entry point in scope.
Run each step by itself first, feeding it the previous step's output as a `datum://` input.

**Check:** every step completes when run alone.

## Stage 7: Pipeline

Use `valohai-design-pipelines` to connect the steps, then run the pipeline with `valohai-run`.
A pipeline run takes no `--time-limit`, so give each step a `time-limit` in `valohai.yaml` first.

**Check:** the pipeline completes, and each node's execution used the output of the node before it.

## Stage 8: Reproducible Runs

Ad-hoc runs upload the working directory.
Before handing over:

1. Commit `valohai.yaml` and the code changes.
2. Connect the Git repository to the project (`valohai-project-setup`).
3. Push, run `vh project fetch`, and run the pipeline once with `--commit`.

**Check:** a run from a commit completes, and its execution info shows `"adhoc": false`.

## After the Migration

These build on a migrated project and are separate pieces of work:

- Hyperparameter sweeps and comparing runs: `valohai-experiment`.
- Comparing models and recording the chosen one: `valohai-evaluate`.
- Environment variables, cleanup and usage: `valohai-operate`.

## What Usually Goes Wrong

| Symptom | Likely cause |
|---------|--------------|
| A parameter has no effect | The command has no `{parameters}` placeholder |
| The run is `complete` but a command failed | The command list does not start with `set -e` |
| Outputs are missing | Files were written outside `/valohai/outputs/` |
| Ad-hoc upload is refused or slow | Data or checkpoints are in the working directory; add them to `.vhignore` and make them inputs |
| Credentials error from a cloud SDK | The code still downloads data itself; move it to inputs |
| A step waits forever | Something prompts for input; add `-y` flags and `DEBIAN_FRONTEND=noninteractive` |

## Reporting Back

Tell the user, per entry point: whether it runs on Valohai, the link to a successful execution, what was changed in the code and in `valohai.yaml`, and what was left out of scope.
