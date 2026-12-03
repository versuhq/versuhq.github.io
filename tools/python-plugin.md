# Python Plugin

`@versu/plugin-python` provides support for detecting and updating versions in Python projects described by `pyproject.toml`, including uv workspace monorepos, Poetry projects and Hatch projects that keep their version in code.

## Features

- **Workspace Support** - uv workspaces (`[tool.uv.workspace]`)
- **Single-Project Repositories** - projects without a workspace are handled as a single root module
- **Several Version Sources** - `[project] version`, Hatch version files and `[tool.poetry] version`
- **PEP 440 Versions** - semantic versions are written in the form Python packaging expects (`1.2.0-rc.1` becomes `1.2.0rc1`)
- **Dependency Detection** - cascade graph built from dependencies between workspace members
- **Format-Preserving Updates** - versions and internal dependency pins are edited in place, keeping comments and formatting
- **Lockfile Synchronization** - `uv.lock` and `poetry.lock` are refreshed after a bump
- **Auto-Detection** - automatically detected when `pyproject.toml` is present

## Installation

::: code-group

```bash [With Core]
npm install @versu/core @versu/plugin-python
```

```bash [With CLI]
npm install -g @versu/cli @versu/plugin-python
```

:::

Versu runs on Node.js, so a Python project needs Node in the job as well. With the [GitHub Action](/tools/github-action), the plugin still needs to be installed in the job before the action runs (e.g., `npm i -g @versu/plugin-python` as a workflow step) - the action ships only the core engine.

## Usage

Once installed, the plugin is discovered automatically (or list it explicitly in your [configuration file](/guide/config/configuration-file#plugins-optional)):

```javascript
// versu.config.js
export default {
  plugins: ["@versu/plugin-python"],
};
```

Then run Versu as usual:

```bash
versu run                   # adapter auto-detected
versu run --adapter python  # or forced explicitly
```

## Auto-Detection

The adapter activates when a `pyproject.toml` file is present in the repository root. When the repository also has a `package.json` or another build file, pass `--adapter python` so the right adapter handles it.

## Module Discovery

Workspace members are discovered from the `members` globs of `[tool.uv.workspace]` in the root `pyproject.toml`, minus its `exclude` globs. Only directories that contain a `pyproject.toml` become modules.

Module IDs are derived from each project's path in Gradle-style notation:

```text
my-monorepo/              → :          (root)
├── pyproject.toml
└── packages/
    ├── core/             → :packages:core
    │   └── pyproject.toml
    └── cli/              → :packages:cli
        └── pyproject.toml
```

Projects without a uv workspace are handled as a single root module. A virtual workspace root (one without a `[project]` table) is still the root module, with no version of its own.

## Version Sources

A module's version is read from, and written back to, the first of these that applies:

| Source | When |
| ------ | ---- |
| `[project] version` | The project declares a static version ([PEP 621](https://peps.python.org/pep-0621/)) |
| Hatch version file | `[project] dynamic` lists `version` and `[tool.hatch.version]` has a `path` |
| `[tool.poetry] version` | Poetry 1.x projects, or Poetry 2 projects that list `version` in `[project] dynamic` |

For Hatch, the version is located with Hatch's default pattern, which matches `__version__ = "1.2.0"` or `VERSION = "1.2.0"`. A project's own `pattern` is used instead when it sets one:

```toml
[project]
name = "acme"
dynamic = ["version"]

[tool.hatch.version]
path = "src/acme/__about__.py"
```

Modules whose version comes from somewhere else are still part of the dependency cascade, but their version is never written or tagged. This covers `hatch-vcs` (`source = "vcs"`), setuptools `attr:` and `file:` versions, and `setup.py` or `setup.cfg` projects.

## PEP 440 Versions

Versu computes semantic versions and tags releases with them. Python packaging needs [PEP 440](https://peps.python.org/pep-0440/) versions, so the plugin converts when it reads and writes:

| Versu (semver) | Written (PEP 440) |
| -------------- | ----------------- |
| `1.2.0` | `1.2.0` |
| `1.2.0-alpha.3` | `1.2.0a3` |
| `1.2.0-beta.0` | `1.2.0b0` |
| `1.2.0-rc.1` | `1.2.0rc1` |
| `1.2.0-dev.4` | `1.2.0.dev4` |
| `1.2.0-alpha.20261203.915.0` | `1.2.0a0.dev202612030915` |
| `1.2.0-dev.20261203.915.0` | `1.2.0.dev202612030915` |
| `1.2.0+build.5` | `1.2.0+build.5` |

Use a [pre-release identifier](/guide/config/prerelease) of `alpha`, `beta`, `rc` or `dev`. Other identifiers have no PEP 440 form, and the release fails. Tags keep the semantic version (for example `acme@1.2.0-rc.1`).

## Dependency Cascade

Dependencies between workspace members build the cascade graph: bumping a package also affects the packages that depend on it, at the level defined by your [cascade rules](/guide/concepts/dependency-cascade). Names are compared after [PEP 503](https://peps.python.org/pep-0503/#normalized-names) normalization, so `Acme_Core` and `acme-core` are the same package. Dependencies are read from:

- `[project] dependencies` and `[project.optional-dependencies]`
- `[dependency-groups]` ([PEP 735](https://peps.python.org/pep-0735/))
- `[tool.poetry.dependencies]`, `[tool.poetry.dev-dependencies]` and `[tool.poetry.group.<name>.dependencies]`

## Version Updates

When writing new versions, the plugin updates:

- the module's version, in whichever source it was read from, when the module declares one
- internal dependency pins pointing at renumbered workspace members, keeping the operator, extras and markers:

| Before | After (dependency bumped to `2.0.0`) |
| ------ | ------------------------------------ |
| `acme-core>=1.2.0` | `acme-core>=2.0.0` |
| `acme-core[fast]==1.2.0; python_version >= "3.10"` | `acme-core[fast]==2.0.0; python_version >= "3.10"` |
| `acme-core~=1.2` | `acme-core~=2.0` |
| Poetry `acme-core = "^1.2.0"` | `acme-core = "^2.0.0"` |

Requirements without a single concrete version are left untouched: bare names (the usual uv workspace style), `<` and `!=` clauses, compound and wildcard specifiers, and URL or path dependencies.

## Lockfile Synchronization

After a project changes, the plugin refreshes any lockfile that already exists:

| Lockfile | Command |
| -------- | ------- |
| `uv.lock` | `uv lock` |
| `poetry.lock` | `poetry lock` (Poetry 2), or `poetry lock --no-update` (Poetry 1.x) |

Both commands keep existing pins and only refresh what changed. Install uv or Poetry in the job to keep the lockfile in step: when the tool is missing, the plugin logs a warning and leaves the lockfile as it is.

## Limitations

- **Version format**: existing versions with an epoch (`1!2.0`), a post-release (`2.0.post1`) or more than three release segments (`1.2.3.4`) have no semantic version equivalent and fail detection
- **No snapshot support**: `--append-snapshot` has no effect - use [pre-release versions](/guide/config/prerelease) such as `dev` with timestamps instead
- **Workspaces**: only uv workspaces are discovered. Hatch and PDM workspaces are handled as a single project
- **Publishing is out of scope**: the plugin renumbers packages. Building and uploading to PyPI stays in your pipeline

## Next Steps

- [Plugins Overview](/tools/plugins) - All official plugins and how discovery works
- [Pre-release Versions](/guide/config/prerelease) - alpha/beta/rc flows
- [Agent Skill](/tools/agent-skill) - Let your coding agent write the release and PyPI publish workflows

---

Need help? Check the [FAQ](/faq) or open an [issue](https://github.com/versuhq/plugin-python/issues).
