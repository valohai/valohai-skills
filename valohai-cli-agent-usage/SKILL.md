---
name: valohai-cli-agent-usage
description: Drive the Valohai CLI (vh) unattended, as an AI agent. Use this skill before running any vh command in an agent or automated session, and when a vh command hangs on a prompt, fails with "not logged in" or "No project is linked", or prints output that is hard to parse. Covers token authentication, selecting a project without prompts, JSON output, execution counters, and which commands prompt.
license: Apache-2.0
metadata:
  author: valohai
  version: "1.0"
compatibility: Requires valohai-cli installed (pip install valohai-cli), and jq for the JSON examples. Designed for Claude Code or similar AI coding agents.
---

# Using the Valohai CLI as an Agent

The `vh` CLI was built for people at a terminal: several commands prompt, and the default output is a decorated table.
This skill covers what makes `vh` safe to run unattended.
What each command is for lives in the other Valohai skills.

## Rules

1. Authenticate through environment variables.
   Do not run `vh login` without a token.
2. Ask for JSON whenever you will read the output: `vh --output-format json <command>`.
3. Pass every value a command would otherwise prompt for, and add `--yes` where it exists.
4. Close stdin (`< /dev/null`) on commands that can prompt, so a missed prompt fails instead of hanging.
5. Never print a token.
   Refer to it as `$VALOHAI_TOKEN`.

## Authentication

With `VALOHAI_TOKEN` set, no login step is needed and nothing is written to disk.
Self-hosted installations also need `VALOHAI_HOST` (default `https://app.valohai.com/`).

```shell
# Check that the token works and see which projects it can reach
vh --output-format json project list
```

If this fails with `You're not logged in`, ask the user for a token.
They create one in the Valohai web UI under their profile's authentication settings.
Do not start the interactive `vh login`: it prompts for a username and password.

To save a login for later sessions (writes the token to the CLI config directory):

```shell
vh login --token "$VALOHAI_TOKEN" --yes
# Self-hosted
vh login --host https://valohai.example.com --token "$VALOHAI_TOKEN" --yes
```

## Selecting the Project

Most commands need a project.

**Linked directory (preferred in a repository).** The link is stored in the CLI config, keyed by directory, and applies to every subdirectory:
a scratch directory inside a linked repository silently uses the repository's project.

```shell
vh project status
```

If this fails with `No project is linked to <dir>`, link one (see `valohai-project-setup` for creating projects):

```shell
vh project link my-project --yes < /dev/null
```

The argument is the project name or ID, case-insensitive.
If two projects you can see share the name, the command falls back to an interactive chooser, so pass the ID.

**Environment variable (for CI and throwaway directories).**

```shell
export VALOHAI_PROJECT=01234567-89ab-cdef-0123-456789abcdef   # project UUID, not its name
```

Names can repeat under different owners, so match on both when looking up the UUID:

```shell
vh --output-format json project list 2>/dev/null \
  | jq -r '.[] | select(.name == "my-project") | [.owner.username, .name, .id] | @tsv'
```

With `VALOHAI_PROJECT`, the CLI picks a mode from the current directory:

- A `valohai.yaml` exists: **local** mode.
  Steps are read from the local file and `--adhoc` works.
- No `valohai.yaml`: **remote** mode.
  Steps are read from the newest commit Valohai knows, and `--adhoc` is rejected.

Override with `VALOHAI_PROJECT_MODE=local|remote` and `VALOHAI_PROJECT_ROOT=<dir>`.
Both are rejected unless `VALOHAI_PROJECT` is also set.

## Machine-Readable Output

`--output-format` is a global option.
It goes **before** the command, or into the environment:

```shell
vh --output-format json execution list --count 5
export VALOHAI_OUTPUT_FORMAT=json      # same effect for every command
```

Formats: `human` (default), `json`, `csv`, `tsv`, `scsv`, `psv`.
JSON output is the full API object, with more fields than the human table shows.

Data goes to stdout, and status messages (`Success!`, `Warning:`, `ERROR:`, progress lines) go to stderr:

```shell
vh --output-format json execution info "$counter" 2>/dev/null | jq -r .status
```

Commands that honour the output format:

| Command | JSON content |
|---------|--------------|
| `vh project list` | Projects, including `id` |
| `vh project commits` | Commits Valohai has fetched |
| `vh execution list`, `vh pipeline list`, `vh task list` | Newest first; filter with `--count N`, and `--status` for executions. Each execution carries `pipeline_counter`, `task_counter` and `cumulative_metadata` (its latest metrics) |
| `vh execution info <n>` | One execution: `status`, `parameters`, `inputs`, `urls`, and more |
| `vh execution outputs <n>` | Output files with `datum_url` |
| `vh execution summarize <n>...` | Metadata per execution (see caveat below) |
| `vh data list`, `vh alias list` | Files and aliases in the project |

Caveats:

- `vh execution summarize` writes the line `fetching information` to stdout before the data when output is piped.
  Drop it with `| tail -n +2`.
- `vh execution run`, `vh pipeline run` and `vh task run` do not return JSON.
  They print one line to stderr, such as `Execution #42 created. See https://...`.
  See "Counters".
- `vh execution logs` prints plain text lines, not JSON.
- `vh project status` and `vh lint` print human text only.
  The exit code of `vh lint` is the number of errors.

## Counters

Executions, pipelines and tasks are numbered per project, in separate sequences:
execution `#42`, pipeline `=42` and task `!42` are three different things.

- Commands accept the bare number (`42`) or the prefixed form (`#42`).
- `vh execution summarize` and `vh execution delete` accept several counters and ranges: `10 12 15-20`.
- Give `vh execution stop` **one counter per command**.
  With several counters or a range it stops only one of them and still reports success.
- `latest` is the newest in the **project**, not the one you started.

On a shared project, read the counter from the creation message instead of using `latest`:

```shell
out=$(vh execution run train --adhoc 2>&1 < /dev/null)
counter=$(printf '%s\n' "$out" | sed -n 's/.*Execution #\([0-9]*\) created.*/\1/p')
[ -n "$counter" ] || { printf '%s\n' "$out" >&2; exit 1; }
```

If the run is rejected, the counter is empty and the output holds the reason.
The messages for the other two are `Pipeline =N queued` and `Task !N created`.

## Commands That Prompt

| Command | Prompts when | Run it like this |
|---------|--------------|------------------|
| `vh login` | No token given; or already logged in | `vh login --token "$VALOHAI_TOKEN" --yes`, or just set `VALOHAI_TOKEN` |
| `vh init` | Always (interactive wizard) | Do not use. Write `valohai.yaml` directly and use `vh project create` or `vh project link` |
| `vh project create` | `--name` missing; `--owner` missing and you can create under more than one owner; directory already linked | `vh project create --name NAME --owner OWNER --yes` |
| `vh project link` | No project argument; ambiguous name; directory already linked | `vh project link NAME_OR_ID --yes` |
| `vh execution run`, `vh pipeline run`, `vh task run` | Not `--adhoc`, and the directory is not a Git repository or the commit is unknown to Valohai | Pass `--adhoc`, or run `vh project fetch` and pass `--commit SHA` |

The opposite risk: `vh execution delete` and `vh execution stop` never ask for confirmation.
Confirm with the user before running either on anything you did not start yourself.

Other things to avoid in an agent session:

- `--sync` on `vh execution run` and `vh execution outputs` downloads the outputs but does not return after the execution finishes.
  Wait with `vh execution logs <n> --stream`, then download with `vh execution outputs <n> --download DIR`.
- `vh execution watch` and `--watch` on `vh execution run` redraw the terminal every second and never exit.
  Use `vh execution logs <n> --stream`, which exits when the execution finishes.
  Its exit code is 0 whatever the outcome, and its closing line can name an out-of-date status (`status queued` for a run that completed), so read the status with `vh execution info` afterwards.
- `vh execution open`, `vh project open` and `--open-browser` open a web browser on the machine running the CLI.
  Give the user the URL from the JSON `urls.display` field instead.
- `--owned` on the list commands filters by the logged-in user, which the CLI does not know when authenticating with `VALOHAI_TOKEN`.
- Files created in the working directory are uploaded by the next `--adhoc` run and change its code version.
  Keep downloads and bookkeeping files outside it, or list them in `.vhignore`.

## Discovering Options

Help is the source of truth for flags, and it is generated per project:

```shell
vh --help                         # every command, grouped
vh execution run --help           # options, plus the steps defined in valohai.yaml
vh execution run train --adhoc --help     # the parameters and inputs of that step, as flags
```

The per-step help resolves the code version first.
Without `--adhoc` it prompts when the directory is not a Git repository or its `HEAD` is unknown to Valohai.
With `--adhoc` it packages and uploads the directory before printing.

Run options such as `--adhoc`, `--environment`, `--tag` and `--time-limit` work before or after the step name.
The step's own parameter and input flags must come after it.

`vh pipeline run NAME --help` is not supported and fails after uploading.
Read a pipeline's overrides from `valohai.yaml`.

## Preflight Checklist

Run these once at the start of a session:

```shell
vh --help > /dev/null                                # the CLI is installed
vh --output-format json project list > /dev/null     # authentication works
vh project status                                    # a project is selected
```
