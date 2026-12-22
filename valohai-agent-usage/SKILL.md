---
name: valohai-agent-usage
description: Work with Valohai as an AI agent, through the Valohai MCP server and the Valohai CLI (vh). Use this skill before the first Valohai action in an agent or automated session, to choose between an MCP tool and a vh command, and when a vh command hangs on a prompt, fails with "not logged in" or "No project is linked", or prints output that is hard to parse, or when the user pastes an app.valohai.com link to an execution, pipeline or task. Covers which route to take for each action, connecting the MCP server and what its tools accept, token authentication, selecting a project without prompts, JSON output, execution counters, turning a pasted link into a counter, and which commands prompt.
license: Apache-2.0
metadata:
  author: valohai
  version: "1.1"
compatibility: Needs at least one of the Valohai MCP server (connected in the client) and valohai-cli (pip install valohai-cli); jq for the JSON examples. Designed for Claude Code or similar AI coding agents.
---

# Using Valohai as an Agent

An agent reaches Valohai in two ways: the tools of the Valohai MCP server, and the `vh` CLI.
This skill says which to use for what, and what makes each safe to use unattended.
What each action is for lives in the other Valohai skills.

## Choosing the Route

Find out what you have before the first action:

- **MCP:** your tool list has the Valohai server's tools, such as `get_context` and `list_executions`.
  Clients prefix them with the server's name: `mcp__valohai__get_context` in Claude Code.
- **CLI:** `vh --version` prints a version, and `vh --output-format json project list` returns projects.

Then, for each action:

1. **Use an MCP tool when one covers the action.**
   The tools return reduced, structured results and check a request before sending it.
2. **Use `vh` for what no tool does.**
   The table below marks these with a dash.
3. **With only one of the two, use it, and say what you cannot do.**
   Do not install the CLI or ask the user to connect the server only to avoid saying so.

The MCP server runs elsewhere and cannot see the machine you work on.
It cannot read `valohai.yaml` from the working directory, package local code or download files:
it knows only what has been pushed to Git and fetched by Valohai.
Whatever depends on local files is CLI work.

| Action | MCP tool | CLI |
|--------|----------|-----|
| See projects, and what is running or recently ended in one | `get_context` | `vh project list`, `vh execution list --status incomplete` |
| Find the project of a Git repository | `find_project` | `vh project status` (the directory's link) |
| Create a project and connect its repository | `suggest_project_settings`, then `create_project` | `vh project create`, repository in the web UI |
| Link a directory to a project | – (`create_project` returns the command) | `vh project link` |
| Validate `valohai.yaml` | – | `vh lint` |
| List steps with their parameters and inputs | `list_steps` (a fetched commit) | `vh execution run STEP --adhoc --help` (the local file) |
| List environments with price and queue | `list_environments` | `vh environments --price` |
| Start an execution of a pushed commit | `start_execution`, with `dry_run` first | `vh execution run STEP --commit SHA` |
| Start an execution of uncommitted code | – | `vh execution run STEP --adhoc` |
| Start with tags, a time limit, another image or environment variables | – | `vh execution run` with `--tag`, `--time-limit`, `--image`, `--var` |
| Follow a running execution | `get_execution_status` | `vh execution logs N --stream`, then `vh execution info N` |
| Read a log | `get_execution_logs` (the last 200 lines at most, or the lines since a cursor) | `vh execution logs N --all` (the whole log) |
| Summarize a finished execution | `get_execution_report` | `vh execution info N`, `vh execution outputs N` |
| Explain a failed execution | `get_execution_failure_details` | `vh execution info N`, `vh execution logs N --all` |
| Compare two executions | `compare_executions` | `vh execution info` on each, `vh execution summarize` |
| List executions, by status, step or tags | `list_executions` | `vh execution list`, with `jq` for step and tags |
| Trace an execution's inputs to their producers | `get_execution_inputs` (see `valohai-run`) | – |
| Find executions that used a datum directly | `find_executions_by_input` | – |
| Compare the metrics of many executions | – | `vh execution summarize` |
| Stop an execution | `stop_execution` | `vh execution stop N` |
| Download output files | – (`get_execution_report` lists them with datum URLs) | `vh execution outputs N --download DIR` |
| Inspect a finished pipeline | `get_pipeline_report` (see `valohai-debug`) | `vh pipeline list`, `vh execution list`, then logs and outputs |
| Start, follow or stop a pipeline or task | – (`get_context` lists them) | `vh pipeline ...`, `vh task ...` |
| Delete executions | – | `vh execution delete` |
| Project environment variables, data files, aliases, models | – | `vh project environment-variables`, `vh data list`, `vh alias list`, `vh model` |

Neither route uploads a local file to a data store: use the web UI or the store's own tools.

## The MCP Server

The server is a research preview: tools are added and their names and results can change.
The tool list your client shows is the source of truth.
If a tool named here is missing, take the CLI route for that action.

### Connecting

The user connects the server; an agent cannot sign in for them.
In Claude Code:

```shell
claude mcp add --transport http valohai https://mcp.valohai.com/mcp
```

Then they run `/mcp`, choose `valohai` and sign in to Valohai.
Self-hosted installations run their own server; ask the user for its address.

The sign-in gives the server a Valohai token, and the tools see what that user sees.

- A read-only token (scope `api:read`) can read everything the tools read.
- `start_execution`, `stop_execution` and `create_project` change data and need a full token (scope `api`).
  With a read-only token they are refused, and the refusal says so: tell the user, do not retry.

### What the Tools Accept

- **An execution** is given as its ID, its web link, or its counter (`#57` or `57`).
  A pasted link works as it is, so "From a Link to a Counter" below is only for the CLI.
  A counter needs the project beside it.
- **A pipeline** for `get_pipeline_report` is a UUID or `=42` with `project`, not execution `#42`.
- **A project** is given in one of two ways, depending on the tool; its description says which.
  `list_steps`, `list_environments`, `start_execution`, `get_pipeline_report` and the tools that follow a run take `project`: the ID, `owner/name`, link or name.
  `list_executions`, `find_executions_by_input`, `get_execution_inputs`, `compare_executions` and `get_execution_failure_details` take `project_id`: the ID only.
  Get the ID from `get_context` or `find_project`.
- **The repository** is yours to read.
  Run `git remote get-url origin` and `git branch --show-current` and pass the results to `find_project`, `list_steps` and `start_execution`.

### What to Know Before Relying on a Tool

- `list_executions` and the words `latest` and `previous` in `compare_executions` cover only the signed-in user's executions unless `only_mine` is false.
  `vh execution list` shows everyone's.
- The `tags` of `list_executions` match executions that carry all of the given tags, counting the tags of their task and pipeline.
  It finds the runs tagged `agent` and `agent-<purpose>` in one call.
- `get_execution_inputs` follows one step upstream, including through a dataset version.
- `find_executions_by_input` takes a datum UUID or `datum://<UUID>`, not an alias.
  It misses runs that got the file through a dataset, model version, wildcard, query or storage URL.
  See `valohai-run` for checking dataset versions with `get_execution_inputs` and storage paths with `compare_executions`.
- `start_execution` runs only commits Valohai has fetched.
  It fetches the repository first; a commit that is not pushed fails with `COMMIT_NOT_FOUND`.
  Tell the user to push, or use `vh execution run --adhoc`; do not run an older commit in its place.
- `start_execution` takes a title, but no tags and no time limit.
  A run that needs them goes through `vh execution run` (see `valohai-run`).
- `start_execution` with `dry_run` returns the request as it would be sent, defaults included, and starts nothing.
  `create_project` is a dry run unless told otherwise, and creates only with `confirmed` set after the user has agreed.
- No tool waits for a run.
  Call `get_execution_status` again with the `log.next_cursor` it returned, every 30 to 60 seconds, until `finished` is true.
  Then `get_execution_report`, which fails with `NOT_FINISHED` on a run that is still going.
- `get_pipeline_report` returns `NOT_FINISHED` until the pipeline is `complete`, `error` or `stopped`.
  Check status with `get_context(project)` or `vh pipeline list`.
  For more pages, repeat with `next_offset` as `offset` until null.
- For file metadata, use the output's datum ID (`outputs[].id`) in `GET /api/v0/data/{id}/` on the same host with `Authorization: Token $VALOHAI_TOKEN`.
  Without API access, say what you couldn't verify.
- Results are cut to a bounded size: log lines, list lengths and metric counts are capped, and the result says when something was left out.
  For the whole log, use the CLI.

## The CLI: Rules

The `vh` CLI was built for people at a terminal: several commands prompt, and the default output is a decorated table.
The rest of this skill covers what makes `vh` safe to run unattended.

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

If this fails with `You're not logged in`, ask the user to set `VALOHAI_TOKEN` in the environment the session runs in.
They create a token in the Valohai web UI under their profile's authentication settings.
Do not ask them to paste the token into the conversation.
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

## From a Link to a Counter

Execution tools take the link as is; `get_pipeline_report` takes the UUID from it.
The CLI commands take only counters:
`vh execution info` and `vh execution logs` refuse the long ID in a link.

A link has this shape, for `execution`, `pipeline` and `task` alike:

```
https://app.valohai.com/p/<owner>/<project>/execution/<id>/
```

Take the link apart, find the project's ID, then find the counter by matching the long ID in the list:

```shell
url="https://app.valohai.com/p/acme/churn/execution/01a250a9-e4eb-174c-22e4-61d72fc230b3/"

read -r owner project kind id <<EOF
$(printf '%s\n' "$url" | sed -n -E 's#.*/p/([^/]+)/([^/]+)/(execution|pipeline|task)/([0-9a-f-]+).*#\1 \2 \3 \4#p')
EOF

pid=$(vh --output-format json project list 2>/dev/null \
  | jq -r --arg o "$owner" --arg p "$project" '.[] | select(.owner.username == $o and .name == $p) | .id')

counter=$(VALOHAI_PROJECT="$pid" vh --output-format json "$kind" list --count 200 2>/dev/null \
  | jq -r --arg id "$id" '.[] | select(.id == $id) | .counter')

[ -n "$counter" ] || echo "not among the newest 200 of the project" >&2
VALOHAI_PROJECT="$pid" vh --output-format json execution info "$counter"
```

- `VALOHAI_PROJECT` wins over the directory's link, so this works from a directory linked to another project.
  Set it on each command, as above, and the link stays as it was.
  Leave it out when the link's project is the linked one.
- The list is a window over the newest items.
  If the counter comes back empty, raise `--count` and look again.
- An empty `pid` means the token cannot see that project, or the link is from another Valohai installation: compare its host with `VALOHAI_HOST`.
- With only a long ID and no link, the project is unknown.
  Try the linked project, then ask the user which project it is in.
- Give links back the same way: `urls.display` in the JSON of an execution, pipeline or task is its link.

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

For the CLI route, run these once at the start of a session:

```shell
vh --help > /dev/null                                # the CLI is installed
vh --output-format json project list > /dev/null     # authentication works
vh project status                                    # a project is selected
```
