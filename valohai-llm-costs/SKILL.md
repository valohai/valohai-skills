---
name: valohai-llm-costs
description: Record and report what LLM API calls cost, with Valohai Conduit, a local proxy between code and LLM providers. Use this skill when a user wants to track token usage or spend on OpenAI, Anthropic or other LLM APIs, see cost per model, team, feature or use case, set up or debug Conduit (conduit.toml, base URLs, the dashboard, conduit.db), price a model Conduit does not know, or send LLM usage to Valohai LLM's Monitor page. Triggers on mentions of Conduit, LLM cost, token usage, LLM spend, or X-VH-Tag headers.
license: Apache-2.0
metadata:
  author: valohai
  version: "1.0"
compatibility: Requires Valohai Conduit 0.3.0 or newer, and sqlite3 and curl for the examples. Designed for Claude Code or similar AI coding agents.
---

# LLM Costs with Conduit

[Conduit](https://github.com/valohai/conduit) is a proxy that runs beside your code.
The code sends its LLM calls to Conduit, which passes them on to the provider and records the tokens and the estimated cost of each one.
Nothing in the code changes but the base URL.

Conduit records usage, not content: the model, the token counts, the cost and the tags of a call.
It does not store prompts, responses or API keys.
API keys pass through to the provider in the request, as before.

## Workflow

1. Install Conduit and write `conduit.toml`.
2. Start `conduit proxy` and check that a request gets through.
3. Point the code's base URL at Conduit.
4. Tag the calls, so cost can be split by use case.
5. Read the costs: from the database, the dashboard, or Valohai LLM.

Related skill: `valohai-llm-evaluate`, for evaluating models and prompts and seeing the cost of each result.

## Install

```shell
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/valohai/conduit/releases/latest/download/valohai-conduit-installer.sh | sh
conduit --version
```

Prebuilt binaries for macOS, Linux and Windows are on the [releases page](https://github.com/valohai/conduit/releases/latest).
With Rust installed, `cargo install valohai-conduit` builds it.

## Configure

Conduit reads `conduit.toml` from the directory it is started in.
Each `[providers.<name>]` section is one provider, and `<name>` becomes the first part of the URL the code calls:

```toml
listen = "127.0.0.1:8080"

[providers.openai]
upstream = "https://api.openai.com"

[providers.anthropic]
upstream = "https://api.anthropic.com"
```

Any service that speaks the OpenAI or Anthropic API can be a provider: give it a name and its address as `upstream`.

`conduit proxy` exits with `No providers specified` when it finds no config, or a config without a provider.
That is also what a wrong working directory looks like.

Keep the config or the database elsewhere with these, and give them to every `conduit` command so the proxy and the dashboard agree:

| Setting | Option or key | Environment variable | Default |
|---------|---------------|----------------------|---------|
| Config file | `--config PATH`, before the command | `CONDUIT_CONFIG` | `conduit.toml` in the working directory |
| Database | `database = "PATH"` in the config | `CONDUIT_DATABASE` | `conduit.db` in the working directory |

Conduit creates the database file, but not the directory it is in.

## Start and Check

```shell
conduit proxy
```

The proxy runs until it is stopped and logs `proxy running at http://127.0.0.1:8080`.
As an agent, start it in the background and keep its log, then check it before sending real calls:

```shell
curl -sS -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/anthropic/v1/models
```

No API key is needed for the check.
Replace `anthropic` with one of your provider names.

| Result | Meaning |
|--------|---------|
| `401` | Working: the request reached the provider, which refused it for having no key |
| `404` | The provider name in the URL matches no `[providers.<name>]` section, or the path is wrong |
| `502` | Conduit runs but cannot reach the provider: check `upstream` and the network |
| `000`, `Failed to connect` | Conduit is not running, or listens on another address |

## Point the Code at Conduit

The base URL is `http://<listen address>/<provider name>`.
OpenAI-style SDKs need `/v1` after it, and the Anthropic SDK must not have it:

```shell
export OPENAI_BASE_URL=http://127.0.0.1:8080/openai/v1
export ANTHROPIC_BASE_URL=http://127.0.0.1:8080/anthropic
```

The official Python and TypeScript SDKs read these variables, so the code needs no change.
Otherwise pass the same value as `base_url` when creating the client.

**Read how the code creates its client before choosing.**
A client created with an explicit `base_url`, or from a variable of the project's own such as `LLM_BASE_URL`, ignores `OPENAI_BASE_URL` and `ANTHROPIC_BASE_URL`.
The calls then succeed and go straight to the provider, past Conduit, with nothing to show for it.
Set what the code reads, or change the code.

**Confirm that the calls arrive at Conduit** after the first run, before trusting any cost.
Run a few calls and count them:

```shell
sqlite3 conduit.db "SELECT COUNT(*) FROM identity WHERE stored_at >= strftime('%Y-%m-%dT%H:%M:%SZ', 'now', '-5 minutes')"
```

A count lower than the calls you made means some of them bypassed Conduit.

The suffix is the common mistake.
An Anthropic base URL ending in `/v1` gives `404` on `/v1/v1/messages`, and an OpenAI one without it gives `404` too.

For streamed OpenAI Chat Completions, ask for usage, or the stream carries no token counts and the call gets no cost:

```python
client.chat.completions.create(model=..., messages=..., stream=True,
                               stream_options={"include_usage": True})
```

The Responses API and Anthropic streams report usage without this.

## Tag the Calls

A request header named `X-VH-Tag-<key>` tags the call.
Tags are how cost is later split by team, feature or use case:

```python
# one call
client.messages.create(..., extra_headers={"X-VH-Tag-Use-Case": "support-bot"})

# every call of a client
client = OpenAI(default_headers={"X-VH-Tag-Use-Case": "support-bot", "X-VH-Tag-Team": "cx"})
```

- Keep the values of a tag few: teams, features, environments.
  Do not tag with user IDs or request IDs.
- Decide the tag keys once and use the same ones everywhere.
  `use_case` and `team` are a good start.
- Conduit forwards to Valohai LLM only the calls that carry an `X-VH-` header (see "Valohai LLM").

## Read the Costs

**From the database.**
This is the way that works unattended.
`conduit.db` is a SQLite file with two tables joined by `transit_id`: `identity` (time, provider, tags) and `usage` (model, tokens, cost).

```shell
# cost per model
sqlite3 -header -column conduit.db "
  SELECT u.model, COUNT(*) AS calls, ROUND(SUM(u.estimated_cost_usd), 4) AS usd
  FROM usage u GROUP BY u.model ORDER BY usd DESC"

# cost per value of one tag, here X-VH-Tag-Use-Case
sqlite3 -header -column conduit.db "
  SELECT json_extract(i.vh_headers_json, '\$.\"x-vh-tag-use-case\"') AS use_case,
         u.model, COUNT(*) AS calls, ROUND(SUM(u.estimated_cost_usd), 4) AS usd
  FROM identity i JOIN usage u USING (transit_id)
  WHERE i.stored_at >= strftime('%Y-%m-%dT%H:%M:%SZ', 'now', '-1 day')
  GROUP BY 1, 2 ORDER BY usd DESC"
```

- Tags are stored under the lower-case header name: `x-vh-tag-use-case`.
- `usage_json` holds the provider's own usage object.
  Its field names differ by API: `input_tokens` and `output_tokens` for Anthropic and OpenAI Responses, `prompt_tokens` and `completion_tokens` for Chat Completions.
- `stored_at` is UTC, written like `2026-12-17T13:18:54.692982Z`.
  Compare it with a time in the same form, as above; SQLite's `datetime()` uses a space where this has a `T`.
- The schema is Conduit's own and not a documented interface: after upgrading Conduit, check it with `sqlite3 conduit.db .schema` before relying on a saved query.
- Read the file while the proxy runs; do not write to it.

**In the dashboard.**
`conduit dashboard` is a full-screen terminal view of the same database, for a person.
It does not exit by itself, so do not start it from an unattended session: give the user the command, with the same `--config` the proxy has.

## When a Cost Is Missing or Wrong

`estimated_cost_usd` is an estimate from token counts and a price table, not the provider's invoice.

| Symptom | Cause | Fix |
|---------|-------|-----|
| No row at all for calls that succeeded | The calls did not go through Conduit: the code takes its base URL from somewhere else | See "Point the Code at Conduit" |
| Cost is empty for a model | The model is not in Conduit's built-in table of OpenAI and Anthropic models | Add a `[pricing]` entry |
| A new model is priced like an older one | Prices match by name prefix, so `gpt-5.6-x` falls under a built-in `gpt-5` | Add an entry with the longer prefix; the longest match wins |
| A call has no usage row | The response carried no usage: a failed request, or a Chat Completions stream without `include_usage` | See "Point the Code at Conduit" |
| Old calls keep their old cost | The cost is computed when the call is recorded | Only new calls use a changed price |

Prices are in USD per million tokens, and a key matches every model name that starts with it:

```toml
[pricing."my-model-"]
input = 1.0
output = 2.0
# optional: cached_input, cache_write_5m, cache_write_1h
```

Restart `conduit proxy` after changing `conduit.toml`.
`[pricing]` entries are checked before the built-in table, so they also override a built-in price with your own negotiated rate.

Look for unpriced models after the first real traffic:

```shell
sqlite3 conduit.db "SELECT model, COUNT(*) FROM usage WHERE estimated_cost_usd IS NULL GROUP BY model"
```

## Valohai LLM

[Valohai LLM](https://llm.valohai.com) charts the cost of tagged calls over time on its Monitor page, per tag value, across every machine that runs a Conduit.
Give Conduit a workspace API key, through the environment or the config:

```shell
export VALOHAI_LLM_API_KEY=...        # ask the user to set it; do not ask them to paste it
```

```toml
[valohai-llm]
api_key = ""                          # prefer the environment variable
# url = "https://llm.valohai.com"     # the default; VALOHAI_LLM_URL overrides it for a self-hosted one
```

- Conduit sends usage records in batches every few seconds: model, token counts, cost and tags.
  Prompts and responses are not sent.
- Only calls that have usage **and** at least one `X-VH-` header are sent.
  Untagged calls stay in the local database.
- A sent call has `sent_at` set in `identity`.
  Count what is waiting with:

  ```shell
  sqlite3 conduit.db "SELECT COUNT(*) FROM identity i JOIN usage u USING (transit_id)
                      WHERE i.vh_headers_json IS NOT NULL AND i.sent_at IS NULL"
  ```

- Tag keys become snake case there: `X-VH-Tag-Use-Case` is `use_case`.
- Besides tags, two more `X-VH-` headers matter: `X-VH-Run-Id` and `X-VH-Trace-Id` tie a call to one evaluation result, so Valohai LLM can show what each result cost.
  The `valohai-llm` library adds them by itself; see `valohai-llm-evaluate`.

## Edge Cases

- **One Conduit, several programs:** they can share a proxy; tags tell them apart.
- **Containers and other machines:** `listen = "127.0.0.1:8080"` accepts only local connections.
  Code in a container reaches a proxy on the host through the host's address, and the proxy must then listen on an address the container can reach.
  Conduit has no authentication of its own, so do not expose it beyond the machine or a private network.
- **Long responses:** there is no total time limit.
  `[upstream]` sets `connect_timeout_s` (default 10) and `idle_timeout_s` (default 600, the longest silence in a response); `0` turns either off.
- **A request that fails at the provider** is passed back unchanged, with the provider's status code.
  Conduit is not the cause of a `401` or `429` that the provider sent.
- **Removing Conduit:** unset the base URL variables.
  Nothing else in the code depends on it.
