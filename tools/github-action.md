# GitHub Action

Versu GitHub Action automates versioning in your CI/CD pipeline.

## Basic Usage

Add to your GitHub Actions workflow:

```yaml
- uses: versuhq/versu@v5
```

## Inputs

| Input | Description | Required | Default |
| ------- | ------------- | ---------- | --------- |
| `prerelease-mode` | Enable prerelease mode for generating pre-release versions. | No | `false` |
| `prerelease-id` | Custom identifier for pre-release versions (e.g., `alpha`, `beta`). | No | `alpha` |
| `bump-unchanged` | Bump version even if there are no changes since the last release. | No | `false` |
| `add-build-metadata` | Add build metadata to the version (e.g., `1.0.0+build.123`). | No | `false` |
| `timestamp-versions` | Use timestamp-based pre-release identifiers (e.g., `1.1.0-alpha.20240101.1234.0`). Requires `prerelease-mode`. | No | `false` |
| `append-snapshot` | Append `-SNAPSHOT` to the version (e.g., `1.0.0-SNAPSHOT`). | No | `false` |
| `create-tags` | Automatically create Git tags for the new version. | No | `true` |
| `generate-changelog` | Generate a changelog based on commits since the last version. | No | `true` |
| `generate-release-notes` | Generate release notes summarizing all changes. | No | `true` |
| `push-changes` | Push version changes and tags to the remote repository. | No | `true` |
| `dry-run` | Run the action without making any changes (for testing). | No | `false` |
| `commit-release-notes` | Whether to commit generated release notes. | No | `false` |
| `adapter` | Specify a custom adapter for versioning. | No | (none) |
| `changelog-filename` | Filename for generated changelog. | No | `CHANGELOG.md` |
| `release-notes-filename` | Filename for generated release notes. | No | `RELEASE.md` |
| `strip-module-prefix` | Strip the module name from tags when the project has a single module. | No | `false` |
| `tag-version-prefix` | Prefix to add to tag versions (e.g., `v`). | No | (empty) |
| `mode` | `full` does everything in one step. `prepare` writes versions, changelogs and release notes without any git operations; `finalize` then commits, pushes and tags. See [Two-Stage Release](/guide/advanced/two-stage-release). | No | `full` |
| `state-file` | Release state file shared by `prepare` and `finalize`. | No | `.git/versu/release-state.json` |
| `create-releases` | Create a GitHub release for each created tag (`full` and `finalize` modes). See [GitHub Releases and Publishing](#github-releases-and-publishing). | No | `false` |
| `exclude-from-release` | Module names that get no GitHub release, separated by commas or newlines. Their tags are still created. | No | (empty) |
| `github-token` | Token used to create GitHub releases. Use a personal access token or GitHub App token for releases that trigger workflows. | No | The workflow's `GITHUB_TOKEN` |

## Outputs

| Output | Description |
| -------- | ------------- |
| `bumped` | Indicates whether a version bump was performed (`true` or `false`). |
| `discovered-modules` | A JSON array of every module found in the repository. |
| `changed-modules` | A JSON array of modules that were changed and had their versions bumped, with `id`, `name`, `from`, `to`, `bumpType` and `tagName`. |
| `created-tags` | A JSON array of Git tags that were created during the versioning process. |
| `changelog-paths` | A JSON array of file paths where changelogs were generated or updated. |
| `release-notes-paths` | A JSON array of file paths where release notes were generated. |
| `state-file` | Path of the saved release state (`prepare` mode only; empty in dry-run). |
| `created-releases` | A JSON array of `{ moduleId, tag, url }` of the GitHub releases created (with `create-releases`). |

## Examples

### Basic Release Workflow

```yaml
name: Release

on:
  push:
    branches:
      - main

permissions:
  contents: write # Required to push commits and tags

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v7
        with:
          fetch-depth: 0  # Full history for commit analysis

      #### Setup Project Requirements ########

      # Add any additional setup steps here
      # such as installing dependencies or
      # configuring the environment.

      #######################################
      
      - name: Setup Node
        uses: actions/setup-node@v7
        with:
          node-version: 24

      # Install Plugin for your project type (e.g., Gradle, etc.)
      - name: Install Versu Gradle Plugin
        run: npm i -g @versu/plugin-gradle

      - name: Run Versu
        uses: versuhq/versu@v5

      # Note: The above step will automatically
      # create tags and push changes by default.

      # Tags pushed with GITHUB_TOKEN don't trigger
      # other workflows. To create GitHub releases or
      # publish to a package registry, see
      # GitHub Releases and Publishing below.
```

### GitHub Releases and Publishing

The action can create a GitHub release for each tag it creates:

```yaml
permissions:
  contents: write # Push commits and tags, create releases

# ...

      - name: Run Versu
        uses: versuhq/versu@v5
        with:
          create-releases: true
```

Each release is named after its tag, with the module's release notes as the body, or GitHub's generated notes when there are none. To skip modules, list their names in `exclude-from-release`. Releases are created in `full` and `finalize` modes, after the tags are pushed; a dry run only logs them. If a release fails, the action still attempts the rest, sets `created-releases`, and then fails, listing what went wrong.

To publish, trigger a workflow from the tags or the releases, with `on: push: tags` or `on: release`. GitHub doesn't trigger workflows for tags pushed, or releases created, with the default `GITHUB_TOKEN`, so the release job needs a personal access token or a GitHub App token (with `contents: write`):

- **Tag pushes**: pass the token to `actions/checkout` (`token:`). The action pushes with the checkout's credentials, one tag at a time and dependencies first, so each tag gets its own push event.
- **Releases**: pass the token as `github-token`.

```yaml [.github/workflows/release.yml]
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
          token: ${{ secrets.RELEASE_TOKEN }}

      # ...

      - name: Run Versu
        uses: versuhq/versu@v5
        with:
          create-releases: true
```

```yaml [.github/workflows/publish.yml]
name: Publish

on:
  push:
    tags:
      - "v*"

jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write # npm trusted publishing
    steps:
      - uses: actions/checkout@v7 # checks out the tag

      - uses: actions/setup-node@v7
        with:
          node-version: 24
          registry-url: "https://registry.npmjs.org"

      - run: npm ci
      - run: npm publish --access public
```

The job authenticates with npm through [trusted publishing](https://docs.npmjs.com/trusted-publishers), so it needs no token: add the repository and `publish.yml` as a trusted publisher of the package on npmjs.com.

In a monorepo, each module's tag triggers its own run; filter the tags (`"@acme/core@*"`) and derive the package from `github.ref_name`. Runs for different tags run in parallel, so their order isn't guaranteed.

### Development Workflow

```yaml
name: Development

on:
  pull_request:
    branches:
      - develop

jobs:
  development:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v7
        with:
          # Full history for commit analysis
          fetch-depth: 0

      #### Setup Project Requirements ########

      # Add any additional setup steps here
      # such as installing dependencies or
      # configuring the environment.

      #######################################
      
      - name: Setup Node
        uses: actions/setup-node@v7
        with:
          node-version: 24

      # Install Plugin for your project type (e.g., Gradle, etc.)
      - name: Install Versu Gradle Plugin
        run: npm i -g @versu/plugin-gradle

      - name: Run Versu in Development Mode
        uses: versuhq/versu@v5
        with:
          bump-unchanged: true
          append-snapshot: true
          create-tags: false
          push-changes: false
          generate-changelog: false

      # Add any additional steps here, such as
      # building the project, running tests, etc.
```

## Troubleshooting

### Action Not Found

Make sure you're using the correct action name:

```yaml
uses: versuhq/versu@v5  # Correct
uses: versu@v5           # Wrong
```

### No Fetch Depth

Always include full history:

```yaml
- uses: actions/checkout@v7
  with:
    fetch-depth: 0  # Important!
```

### Permission Issues

Ensure workflow has necessary permissions:

```yaml
permissions:
  contents: write
```

## Next Steps

- [CLI Tool](/tools/cli) - Local versioning
- [Configuration](/guide/config/configuration-file) - Customize behavior

---

Questions? Check [GitHub Discussions](https://github.com/versuhq/versu/discussions) or open an [issue](https://github.com/versuhq/versu/issues).
