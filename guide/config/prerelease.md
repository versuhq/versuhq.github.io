# Pre-release Versions

Learn how to generate pre-release versions with Versu.

## Pre-release what?

Pre-release versions indicate unstable releases for testing before the official version:

- `1.0.0-alpha` - Early development version
- `1.0.0-beta` - Feature-complete but untested version  
- `1.0.0-rc.1` - Release candidate, nearly ready
- `2.0.0-preview` - Custom pre-release tag

## Enabling Pre-release

Pre-release mode can be enabled via CLI:

```bash
versu run --prerelease-mode # default tag is 'alpha'
versu run --prerelease-mode --prerelease-id beta
versu run --prerelease-mode --prerelease-id rc
```

## Pre-release Tags

### Standard Tags

| Tag | Meaning | Use Case |
| ----- | --------- | ---------- |
| `alpha` | Early development | Internal testing |
| `beta` | Feature-complete | External testing |
| `rc` | Release candidate | Pre-release testing |
| `preview` | Preview release | Demo purposes |

### Custom Tags

You can provide any custom tag with `--prerelease-id`:

```bash
versu run --prerelease-mode --prerelease-id custom
```

## Pre-release Workflow

In pre-release mode, commit types map to pre-release bump types instead of stable ones. With the default configuration:

| Commit | Stable mode | Pre-release mode |
| ------ | ----------- | ---------------- |
| `feat: ...` | `1.2.3` → `1.3.0` | `1.2.3` → `1.3.0-alpha.0` |
| `fix: ...` | `1.2.3` → `1.2.4` | `1.2.3` → `1.2.4-alpha.0` |
| `feat!: ...` | `1.2.3` → `2.0.0` | `1.2.3` → `2.0.0-alpha.0` |

A typical cycle looks like this:

1. **Develop** - during development, run with `--prerelease-mode` (usually in CI on a development or feature branch) to publish testable versions like `1.3.0-alpha.0`. Add `--timestamp-versions` to make every build unique and sortable.
2. **Stabilize** - switch the identifier as quality increases: `--prerelease-id beta`, then `--prerelease-id rc`.
3. **Release** - run without `--prerelease-mode`. Versu calculates the final version from the commits since the last stable release (e.g., `1.3.0`), tags it and generates changelogs.

::: info
Pre-release versions are treated as **temporary versions**: by default Versu skips git tag creation for them (see [Tagging Pre-releases](#tagging-pre-releases)), and the baseline for commit analysis is always the last *stable* tag. That's why each pre-release run recalculates from the full set of changes since the last release - and why promoting to stable "just works". Snapshot versions (`--append-snapshot`) are never tagged. If the adapter doesn't support snapshots, no `-SNAPSHOT` suffix is added, so the version is a normal release and is tagged as usual.
:::

Running pre-release mode again raises the counter (`1.3.0-alpha.0` → `1.3.0-alpha.1`), since the previous pre-release already carries the changes since the last stable release. The core version only moves when a later change needs a bigger bump, such as a breaking change (`1.3.0-alpha.1` → `2.0.0-alpha.0`).

A version never goes backwards. Identifiers sort alphabetically, so `alpha`, `beta` and `rc` follow each other. Switching back to an earlier one for the same version, such as `rc` to `beta`, would give a lower version than the one already out, so Versu fails the run instead. Pick custom identifiers that sort in the order you use them.

Besides `--prerelease-id`, two more flags only take effect in pre-release mode (they are silently ignored otherwise):

- `--bump-unchanged` - also bumps modules with no detected changes, so every module of a monorepo gets a pre-release version.
- `--timestamp-versions` - see [Timestamp Versions](#timestamp-versions) below.

## Tagging Pre-releases

To tag pre-release versions, for example to publish release candidates as GitHub pre-releases, add `--tag-prereleases` (`tag-prereleases: true` in the GitHub Action):

```bash
versu run --prerelease-mode --prerelease-id rc --tag-prereleases
```

Each run then tags its version: `v1.3.0-rc.0`, `v1.3.0-rc.1`, and so on. A run with no new changes since the last tagged pre-release creates no new one, unless you pass `--bump-unchanged`. Switching identifiers, such as `beta` to `rc`, still creates one. Pre-release tags are never used as the baseline for commit analysis, so the stable release that follows still covers every change since the last stable release. With `create-releases`, the GitHub Action marks their GitHub releases as pre-releases.

A tagged pre-release's changelog entry and release notes list only what's new since the previous tagged pre-release, with a compare link from it. The stable release lists everything since the last stable release, for those who skipped the pre-releases:

| Version | Lists | Compare link |
| --- | --- | --- |
| `1.3.0-rc.0` | Changes since `1.2.0` | `v1.2.0...v1.3.0-rc.0` |
| `1.3.0-rc.1` | Changes since `1.3.0-rc.0` | `v1.3.0-rc.0...v1.3.0-rc.1` |
| `1.3.0` | Changes since `1.2.0` | `v1.2.0...v1.3.0` |

Pre-releases without tags have no previous pre-release to start from, so each one lists everything since the last stable release.

Snapshot versions are never tagged, even with `--tag-prereleases`. Turn the option on only in workflows that make real release candidates. On feature branches, two branches can reach the same pre-release version, and the second run then fails because its tag already exists.

## Configuration Options

Every mapping in the `versioning` section of the [configuration file](/guide/config/configuration-file) has a `prerelease` counterpart, controlling the bump used while in pre-release mode (`premajor`, `preminor`, `prepatch`, `prerelease` or `none`):

::: code-group

```javascript [versu.config.js]
export default {
  versioning: {
    breakingChange: {
      stable: "major",
      prerelease: "premajor",
    },
    unknownCommitType: {
      stable: "patch",
      prerelease: "prepatch",
    },
    commitTypes: {
      feat: {
        stable: "minor",
        prerelease: "preminor",
      },
      fix: {
        stable: "patch",
        prerelease: "prepatch",
      },
    },
    cascadeRules: {
      // How pre-release bumps cascade to dependent modules
      prerelease: {
        premajor: "premajor",
        preminor: "preminor",
        prepatch: "prepatch",
        prerelease: "prerelease",
      },
    },
  },
};
```

:::

The `prerelease` bump type increments only the pre-release counter (`1.3.0-alpha.0` → `1.3.0-alpha.1`), while `premajor`/`preminor`/`prepatch` first bump the core version.

### Metadata

You can add the short SHA of the commit the run builds from as build metadata. Every version the run changes gets the same one:

```bash
versu run --add-build-metadata
```

Unlike the flags above, `--add-build-metadata` is not tied to pre-release mode - it appends the metadata to whichever version is produced:

| Mode | Result |
| --- | --- |
| Stable | `1.3.0+abc1234` |
| Pre-release | `1.3.0-alpha.0+abc1234` |

Build metadata (everything after `+`) does not affect version precedence - it's informational only, ideal for tracing a build back to its commit. Only versions that change get the metadata. Modules without changes keep their version as it is, so a run with nothing to release changes nothing.

Build metadata can't be combined with `--append-snapshot` when the adapter supports snapshots (e.g., Gradle and Maven). A snapshot is the latest build of its version, and each published snapshot build is already unique.

### Timestamp Versions

With `--timestamp-versions`, the pre-release identifier is extended with a UTC timestamp in the form `{id}.{YYYYMMDD}.{HHMM}`:

```bash
versu run --prerelease-mode --prerelease-id alpha --timestamp-versions
```

Result: `1.1.0-alpha.20260710.1430.0`

The trailing `.0` is the pre-release counter, which semver adds to every pre-release identifier, timestamped or not. A new run usually has a new timestamp, so it starts again at `.0`. A second run in the same minute gets `.1`.

The time has no leading zero, so 09:15 gives `915` and midnight gives `0` (`1.1.0-alpha.20260710.915.0`). Semver doesn't allow leading zeros in numeric identifiers, and compares them as numbers, so the order still follows the clock.

Timestamped identifiers are unique and sort chronologically, which makes them a good fit for continuous pre-release publishing (e.g., nightly or per-merge builds) where plain `alpha.0` counters would collide across runs.

Python projects get these versions in [PEP 440](https://peps.python.org/pep-0440/) form, with the timestamp as the dev number: `1.1.0-dev.20260710.1430.0` is written as `1.1.0.dev202607101430`, and `1.1.0-alpha.20260710.1430.0` as `1.1.0a0.dev202607101430`. PEP 440 has no place for a `dev` counter, so a second tagged `dev` run in the same minute fails. See the [Python plugin](/tools/python-plugin#pep-440-versions).

::: warning
`--timestamp-versions` has no effect unless `--prerelease-mode` is enabled.
:::

## Best Practices

### ✅ Do's

- Use alpha for development
- Use beta for feature-complete
- Use rc for pre-production
- Document what changed in pre-release
- Get feedback from pre-release testers

### ❌ Don'ts

- Skip testing pre-releases
- Leave pre-releases indefinitely
- Mix multiple pre-release tags in same release cycle
- Publish pre-release as stable

## Troubleshooting

### No tags were created for my pre-release

By default, pre-release (and snapshot) versions are temporary versions, so tag creation and push are skipped. Add `--tag-prereleases` to tag pre-release versions (see [Tagging Pre-releases](#tagging-pre-releases)). Snapshot versions are never tagged.

### `--timestamp-versions` or `--bump-unchanged` seem to have no effect

Both options only apply in pre-release mode - combine them with `--prerelease-mode`.

### The version only went from `alpha.0` to `alpha.1`

On a repeated pre-release run, that's expected: the previous pre-release already carries the changes since the last stable release, so only the counter moves (see [Pre-release Workflow](#pre-release-workflow)). On the first pre-release after a stable release, it's a `prerelease` bump. If you expected the core version to move too, check the `prerelease` mapping of the relevant commit type in your `versioning` configuration (e.g., `preminor` for `feat`).

### `--append-snapshot` didn't add `-SNAPSHOT`

The snapshot suffix is only applied when the resolved adapter supports snapshots (e.g., Gradle and Maven support snapshots, Node and Python don't).

## Next Steps

- [Configuration File](/guide/config/configuration-file) - Full configuration
- [Changelog](/guide/config/changelog) - Changelog generation
- [GitHub Action](/tools/github-action) - Automated CI/CD

---

Ready to automate everything? Check the [GitHub Action Documentation](/tools/github-action)!
