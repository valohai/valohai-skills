# Valohai Agent Skills

A collection of [Agent Skills](https://agentskills.io/specification) for working with [Valohai](https://valohai.com), the MLOps platform.

These skills give AI coding agents (Claude Code, GitHub Copilot, Cursor, etc.) the knowledge to set up a Valohai project, write its configuration, run and debug jobs, run experiments, and compare models, using `valohai.yaml`, the [Valohai MCP server](https://github.com/valohai/valohai-mcp) and the `vh` CLI.

## Skills

The skills follow the stages of an ML project.

| Stage | Skill | Description |
|-------|-------|-------------|
| Onboard | [`valohai-project-setup`](./valohai-project-setup/) | Install the CLI, log in, create or link a project, and connect a Git repository |
| Onboard | [`valohai-migrate-project`](./valohai-migrate-project/) | The order of work for moving an existing ML project onto Valohai |
| Data | [`valohai-data`](./valohai-data/) | Read data through inputs, save results as outputs, and find existing files and aliases |
| Author | [`valohai-yaml-step`](./valohai-yaml-step/) | Create `valohai.yaml` step definitions with Docker images, commands, and configuration |
| Author | [`valohai-parameters`](./valohai-parameters/) | Define parameters and wire them into code with argparse + YAML |
| Author | [`valohai-metrics`](./valohai-metrics/) | Print metrics as JSON so Valohai tracks them, and read them back |
| Author | [`valohai-design-pipelines`](./valohai-design-pipelines/) | Analyze ML projects and design multi-step Valohai pipelines |
| Run | [`valohai-run`](./valohai-run/) | Start, follow and stop executions, pipelines and tasks, collect outputs, trace their lineage and find runs by input |
| Debug | [`valohai-debug`](./valohai-debug/) | Find out why an execution, pipeline or task failed, hangs or gave the wrong result |
| Experiment | [`valohai-experiment`](./valohai-experiment/) | Run parameter sweeps, compare the metrics of many runs, and search for better parameters |
| Evaluate | [`valohai-evaluate`](./valohai-evaluate/) | Compare models on the same test data, trace their lineage, and record the chosen one |
| Operate | [`valohai-operate`](./valohai-operate/) | See what is running, stop and clean up runs, check usage, and manage environment variables |
| LLM | [`valohai-llm-evaluate`](./valohai-llm-evaluate/) | Evaluate LLMs, prompts and configurations and track the results in Valohai LLM |
| LLM | [`valohai-llm-costs`](./valohai-llm-costs/) | Record what LLM API calls cost with Valohai Conduit, by model and use case |
| All stages | [`valohai-agent-usage`](./valohai-agent-usage/) | Choose between the Valohai MCP server and the `vh` CLI for each action, and use both unattended |

## Installation

```shell
npx skills add valohai/valohai-skills --all
```

## Renamed Skills

Four skills were renamed.
If you installed them before the rename, remove the old directories and install again; the old names are no longer published.

| Old name | New name |
|----------|----------|
| `valohai-migrate-parameters` | `valohai-parameters` |
| `valohai-migrate-metrics` | `valohai-metrics` |
| `valohai-migrate-data` | `valohai-data` |
| `valohai-project-run` | `valohai-project-setup`, with running moved to `valohai-run` and `valohai-debug` |

## Migrating an Existing Project

[`valohai-migrate-project`](./valohai-migrate-project/) holds the full sequence and the check after each stage.
In short:

1. **Survey** the project: entry points, configuration, data flow, dependencies
2. **Set up the project** (`valohai-project-setup`)
3. **Create one step** (`valohai-yaml-step`) and get it to start (`valohai-run`)
4. **Add parameters** (`valohai-parameters`)
5. **Move data to inputs and outputs** (`valohai-data`)
6. **Add metrics** (`valohai-metrics`)
7. **Connect the steps into a pipeline** (`valohai-design-pipelines`)
8. **Run from a Git commit** so results can be reproduced

## Using the Skills From an Agent

An agent reaches Valohai through the tools of the [Valohai MCP server](https://github.com/valohai/valohai-mcp), through the `vh` CLI, or both.
The MCP server needs nothing installed and works where there is no shell, but it cannot see local files.
The CLI runs uncommitted code, validates `valohai.yaml` and downloads outputs, but it was built for people: some commands ask questions and the default output is a table.

An agent should read `valohai-agent-usage` first.
It says which route to take for each action, how to connect the MCP server, and how to run `vh` without prompts.

## Philosophy

Valohai follows a **YAML-over-SDK** approach: your ML code should not be entangled with the platform.
Configuration lives in `valohai.yaml`, and your code remains portable and framework-agnostic.

## License

Apache-2.0
