---
name: valohai-project-setup
description: Get a directory ready to run on Valohai with the Valohai CLI (vh). Use this skill when a user wants to install the CLI, log in, create a new Valohai project, link a directory to an existing project, check which project a directory is linked to, connect a Git repository so runs can use commits, or get from an empty directory to a first run. Triggers on mentions of vh login, vh project create, vh project link, vh project status, vh project fetch, vh init, setting up or onboarding to Valohai.
license: Apache-2.0
metadata:
  author: valohai
  version: "2.0"
compatibility: Requires Python to install valohai-cli (pip install valohai-cli). Designed for Claude Code or similar AI coding agents.
---

# Set Up a Valohai Project

Install the CLI, log in, and connect a directory to a Valohai project, so that the other skills can run things.

Related skills:

- `valohai-cli-agent-usage`: running `vh` without a person at the terminal.
  Read it first in an unattended session; this skill uses its rules.
- `valohai-yaml-step`: writing the `valohai.yaml` the project needs.
- `valohai-run`: running executions, pipelines and tasks once the project is set up.

## 1. Install

```shell
pip install valohai-cli       # or: uv tool install valohai-cli, pipx install valohai-cli
vh --help > /dev/null && echo installed
```

## 2. Log In

Prefer a token in the environment.
Nothing is written to disk and no login command is needed:

```shell
export VALOHAI_TOKEN=...                           # set by the user, never printed
export VALOHAI_HOST=https://valohai.example.com    # self-hosted installations only
```

To save a login for later sessions instead:

```shell
vh login --token "$VALOHAI_TOKEN" --yes
vh login --host https://valohai.example.com --token "$VALOHAI_TOKEN" --yes
```

Do not run `vh login` without a token: it waits for a username and password.
If no token is available, ask the user to create one in the Valohai web UI, under their profile's authentication settings, and to put it in the environment.

For a self-hosted installation with its own certificate authority, `vh login` also takes `--ca-file PATH` and `--no-verify-ssl`; both are remembered.

Check that it works:

```shell
vh --output-format json project list 2>/dev/null | jq -r '.[] | [.owner.username, .name, .id] | @tsv'
```

## 3. Create or Link a Project

A project lives on Valohai.
A **link** ties a local directory to it and is stored in the CLI's own config, not in the directory, so nothing is added to the repository.

First check whether the directory is already linked:

```shell
vh project status
```

It prints the project name, its web link and a count of executions, or fails with `No project is linked to <dir>`.

### Link to an existing project

```shell
vh project link my-project --yes < /dev/null
```

The argument is the project's name or ID.
If two projects you can see share the name, pass the ID from the project list.
Without an argument the command shows a menu and waits.

### Create a new project

```shell
vh project create --name my-project --owner my-org --yes < /dev/null
```

| Option | Meaning |
|--------|---------|
| `--name` | Required. Prompted for if missing |
| `--owner` | An organization, or `organization:team`. Spell it exactly as shown in Valohai. Prompted for if missing and you can create under more than one owner |
| `--description` | Free text |
| `--no-link` | Create the project without linking the current directory. The default is to link |
| `--yes` | Replace an existing link of this directory without asking |

Ask the user for the owner if it is not obvious.
Do not guess between a personal account and an organization.

Do not use `vh init`: it is an interactive wizard.

### Working without a link

In CI or a throwaway directory, select the project with `VALOHAI_PROJECT=<project id>` instead of linking.
See `valohai-cli-agent-usage`.

## 4. Add `valohai.yaml`

The project needs a `valohai.yaml` at the directory root that defines at least one step.
Write it with `valohai-yaml-step`, then validate:

```shell
vh lint
```

The exit code is the number of errors.

## 5. First Run

Run the working directory as it is, without Git:

```shell
vh execution run --help                  # ends with the list of steps
vh execution run train --adhoc
```

See `valohai-run` for waiting on the run and collecting its outputs, and `valohai-debug` if it fails.

## 6. Connect a Git Repository

Ad-hoc runs upload the working directory and suit iteration.
For runs that others can reproduce, connect the project to its Git repository so executions can use a commit.

This is done once, in the web UI, in the project's repository settings.
The CLI cannot set it.

- **GitHub:** installing Valohai's GitHub App for the repository gives access without a key.
  The repository is then set as an HTTPS URL, and an SSH key cannot be added to it.
- **Other hosts, or without the app:** use the SSH URL, generate a key pair without a passphrase, add the public key to the repository as a read-only deploy key, and paste the private key into the project's repository settings.
- Set the fetch reference to the branches Valohai should see, such as `main`.

Then, from the directory:

```shell
git push
vh project fetch                                   # Valohai reads the new commits
vh --output-format json project commits 2>/dev/null | jq -r '.[] | [.identifier, .ref] | @tsv'
vh execution run train --commit "$(git rev-parse HEAD)"
```

If `vh project fetch` reports no new commits after a push, check the fetch reference and that the push went to that branch.
If it fails with an access error, the key or the app installation is the problem.

## Checklist

```shell
vh --help > /dev/null                                # installed
vh --output-format json project list > /dev/null     # logged in
vh project status                                    # linked
vh lint                                              # valohai.yaml is valid
```

## Undoing

```shell
vh project unlink --yes     # remove this directory's link; the project is untouched
vh logout --yes             # remove the saved login
```

The CLI has no command to delete a project.
