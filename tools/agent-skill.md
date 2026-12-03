# Agent Skill

The `setup-ci` skill sets up Versu in a project's GitHub Actions for you. Your AI coding agent reads the repository, asks a few questions, and writes the release workflow and configuration, matched to your build system and existing tags.

It lives in [versuhq/skills](https://github.com/versuhq/skills) and follows the [Agent Skills](https://agentskills.io) format. Install it in any agent with `npx skills`, or as a plugin in Claude Code, GitHub Copilot, Codex and other [Agent Plugins](https://agent-plugins.org) clients.

## Install

### Any agent

```bash
npx skills add versuhq/skills
```

The [skills CLI](https://github.com/vercel-labs/skills) asks which agents to install for, then adds the skill to your project. It supports Claude Code, GitHub Copilot, Codex, Cursor and [many other agents](https://github.com/vercel-labs/skills/blob/HEAD/docs/agents.md).

To install it for your user instead of the project:

```bash
npx skills add versuhq/skills -g
```

To choose the agents up front instead of in the prompt:

```bash
npx skills add versuhq/skills -a codex
```

Use the agent names from the [supported agents](https://github.com/vercel-labs/skills/blob/HEAD/docs/agents.md) list. Repeat `-a` for more than one.

To update to the latest version:

```bash
npx skills update
```

::: info
`npx skills` sends anonymous usage data. To turn it off, set the environment variable `DISABLE_TELEMETRY=1`.
:::

### Claude Code plugin

```text
/plugin marketplace add versuhq/skills
/plugin install versu@versuhq
```

Then, in the project you want to release with Versu, run `/versu:setup-ci`.

### Agent Plugins clients

[`plugins/versu`](https://github.com/versuhq/skills/tree/main/plugins/versu) is also an [Agent Plugins](https://agent-plugins.org) package, for clients that install plugins rather than skills. GitHub Copilot CLI and Codex install it from the repository's marketplace.

#### GitHub Copilot CLI

```bash
copilot plugin marketplace add versuhq/skills
copilot plugin install versu@versuhq
```

#### Codex

```bash
codex plugin marketplace add versuhq/skills
```

Then run `/plugins` in Codex, open the **Versu** marketplace and install **versu**.

#### Other clients

See [compatible clients](https://agent-plugins.org/compatible-clients), where each client links to its plugin setup.

## Usage

In the project you want to release with Versu, ask your agent: *"set up Versu releases in CI"*.

## What it does

1. **Detects**:
   - the build system and the matching [plugin](/tools/plugins)
   - whether the project is a single module or a monorepo
   - the style of your existing tags (`v1.2.3`, `name@1.2.3`, …)
   - whether recent commits follow [Conventional Commits](/guide/concepts/conventional-commits)
   - release tooling already in place (semantic-release, changesets, release-please)
2. **Asks** only what it can't infer:
   - release on demand (recommended) or on every push
   - GitHub releases and publishing (npm, PyPI, Maven, Gradle)
   - whether to build and test the bumped tree before tagging, with a [two-stage release](/guide/advanced/two-stage-release)
   - which commit types bump a version
   - snapshot builds for pull requests
3. **Writes**:
   - `versu.config.js` with your plugins and bump rules (`versu.config.ts` in a TypeScript project)
   - `.github/workflows/release.yml`, with a `dry-run` input
   - optionally `publish.yml`, which publishes on the release's tags, and `snapshot.yml`
4. **Hands off** the steps only you can do:
   - a release token
   - a bypass for a protected default branch
   - npm or PyPI trusted publishing, or registry secrets
   - a first dry run

## What it won't do

The skill only writes files in your working tree. It never:

- commits or pushes
- creates secrets
- changes repository settings

## Requirements

- a GitHub repository using GitHub Actions
- a project the official plugins support (Node, Python, Maven, Gradle), or a [manual adapter](/guide/advanced/adapters#the-manual-adapter) setup

On other CI systems, the skill writes the Versu config file and shows how to run the [CLI](/tools/cli), but doesn't write pipelines.

## Next Steps

- [GitHub Action](/tools/github-action) - Every input and output the generated workflows use
- [Two-Stage Release](/guide/advanced/two-stage-release) - Build and test before tagging
- [Configuration File](/guide/config/configuration-file) - Customize the Versu config further
