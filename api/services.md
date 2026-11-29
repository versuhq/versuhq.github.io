# Services

The `@versu/core` package exposes a set of services and interfaces that power the versioning pipeline. The main entry point is the [`Versu`](#versu) class, which orchestrates the whole process. The remaining interfaces are the extension points implemented by adapter plugins.

## Versu

Runs releases for one repository: loads configuration, resolves the adapter, discovers modules, analyzes commits, calculates and applies version bumps, generates changelogs and release notes, and commits, tags and pushes the results.

```typescript
import { Versu } from "@versu/core";

const versu = new Versu({ repoRoot: "." });

// One shot
const result = await versu.release({ tagVersionPrefix: "v" });

// Two stages, with your own steps in between
const prepared = await versu.prepare({ tagVersionPrefix: "v" });
await regenerateSources(prepared.changedModules);
await prepared.finalize({ pushChanges: true });

// Second stage in another process
const resumed = await versu.resume();
await resumed.finalize();
```

The constructor takes only what every stage shares, `{ repoRoot }`. Each method takes the options that stage uses, so you can't pass a git option to `prepare()` or a naming option to `finalize()`. Every option is optional; the defaults are exported as `DEFAULT_PREPARE_OPTIONS` and `DEFAULT_FINALIZE_OPTIONS`. Each call is an independent release, so one `Versu` can run several in a row.

| Method | Options | Returns |
| ------ | ------- | ------- |
| `release(options?)` | [`ReleaseOptions`](#releaseoptions) | `Promise<ReleaseResult>` |
| `prepare(options?)` | [`PrepareOptions`](#prepareoptions) | `Promise<PreparedRelease>` |
| `resume(options?)` | [`ResumeOptions`](#resumeoptions) | `Promise<PreparedRelease>` |

::: warning
Unless `dryRun` is enabled, `release()` and `prepare()` require a clean git working directory and throw an error otherwise.

If the release commit can't be created or pushed, finalizing throws before creating any tags, so tags never point at the wrong commit or at a commit the remote doesn't have.
:::

### PrepareOptions

Used by `prepare()`. They decide what gets written, so prepare saves the naming ones in the release state for finalize to reuse.

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `dryRun` | `boolean` | `false` | Compute everything but write no files and save no state. |
| `stateFile` | `string` | `<git dir>/versu/release-state.json` | Where to save the release state, resolved against `repoRoot`. |
| `adapter` | `string` | auto-detected | Adapter to use (e.g., `gradle`). |
| `fromRef` | `string` | each module's last tag | Git reference to analyze commits from. |
| `provider` | `string` | auto-detected | Version control provider for changelog links (e.g., `github`). |
| `prereleaseMode` | `boolean` | `false` | Generate pre-release versions. |
| `prereleaseId` | `string` | `"alpha"` | Pre-release identifier (e.g., `alpha`, `beta`, `rc`). |
| `bumpUnchanged` | `boolean` | `false` | In pre-release mode, bump modules without changes too. |
| `addBuildMetadata` | `boolean` | `false` | Add build metadata with the short commit SHA. |
| `timestampVersions` | `boolean` | `false` | Use timestamp-based pre-release identifiers. |
| `appendSnapshot` | `boolean` | `false` | Add a `-SNAPSHOT` suffix, if the adapter supports it. |
| `generateChangelog` | `boolean` | `true` | Generate or update changelogs. |
| `changelogFilename` | `string` | `"CHANGELOG.md"` | Changelog filename. |
| `generateReleaseNotes` | `boolean` | `true` | Generate release notes. |
| `releaseNotesFilename` | `string` | `"RELEASE.md"` | Release notes filename. |
| `tagVersionPrefix` | `string` | `""` | Prefix for tag versions (e.g., `v`). |
| `stripModulePrefix` | `boolean` | `false` | Leave the module name out of tags (single-module projects). |

### ResumeOptions

Used by `resume()`, which only reads the state file. Everything else comes from the state.

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `stateFile` | `string` | `<git dir>/versu/release-state.json` | Where prepare saved the release state. |
| `dryRun` | `boolean` | `false` | With no saved state, warn and return an empty release instead of throwing. |

### FinalizeOptions

Used by `PreparedRelease.finalize()`. Only git behaviour; naming always comes from the prepared release.

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `dryRun` | `boolean` | the prepared release's | Run the checks and log what would be committed and tagged, without changing anything. A release prepared in dry-run can only be finalized in dry-run. |
| `pushChanges` | `boolean` | `true` | Commit and push the release. Without it, no tags are created either. |
| `createTags` | `boolean` | `true` | Create and push tags. |
| `sequentialTagPush` | `boolean` | `false` | Push tags one by one instead of all at once. |
| `commitReleaseNotes` | `boolean` | `false` | Include release notes in the release commit. |

### ReleaseOptions

Used by `release()`: all `PrepareOptions` except `stateFile` (a one-shot release keeps the state in memory), plus all `FinalizeOptions`. `dryRun` applies to both stages.

### ReleaseResult

`release()` and `PreparedRelease.finalize()` resolve to a `ReleaseResult`:

| Property | Type | Description |
| -------- | ---- | ----------- |
| `bumped` | `boolean` | Whether any module version was updated. |
| `discoveredModules` | `Module[]` | All modules discovered in the repository. |
| `changedModules` | `ModuleChangeResult[]` | Modules whose version changed, with `id`, `from` and `to`. |
| `createdTags` | `CreatedTagResult[]` | Git tags created for the new versions. |
| `changelogPaths` | `ChangesRendererResult[]` | Paths of the generated changelog files. |
| `releaseNotesPaths` | `ChangesRendererResult[]` | Paths of the generated release notes files. |

See the [Core Package](/api/core) page for a complete usage example.

### PreparedRelease

A release moves through two states: prepared, then finalized. `release()` goes through both in one call; `prepare()` and `resume()` stop after the first (see [Two-Stage Release](/guide/advanced/two-stage-release)). They resolve to a `PreparedRelease`, which is the only way to finalize a release, and you can't construct one yourself.

| Member | Type | Description |
| ------ | ---- | ----------- |
| `bumped` | `boolean` | Whether any module version was updated. |
| `discoveredModules` | `readonly Module[]` | All modules discovered in the repository. |
| `changedModules` | `readonly ModuleChangeResult[]` | Modules whose version changed. |
| `changelogPaths` | `readonly ChangesRendererResult[]` | Paths of the generated changelog files. |
| `releaseNotesPaths` | `readonly ChangesRendererResult[]` | Paths of the generated release notes files. |
| `state` | `ReleaseState` | The full release state, as saved to the state file. |
| `stateFile` | `string \| null` | Where the state was saved, or `null` when it wasn't (dry-run, or inside `release()`). |
| `finalized` | `boolean` | `true` once `finalize()` has succeeded. |
| `finalize(options?)` | `Promise<ReleaseResult>` | Verifies, commits, pushes and tags, using [`FinalizeOptions`](#finalizeoptions). |

How `finalize()` behaves:

- **It checks first.** It throws, without committing anything, when HEAD moved since prepare or when a changed module's version on disk no longer matches the plan.
- **A failed attempt can be retried.** After a failure the release stays prepared, so you can fix the problem and call `finalize()` again.
- **It runs once.** After it succeeds, calling it again throws.

`resume()` throws when there is no release state. In dry-run mode it returns an empty release whose `finalize()` does nothing.

The CLI exposes these stages as subcommands (`versu run full`, `versu run prepare`, `versu run finalize`), and the GitHub Action as its `mode` input (`full`, `prepare`, `finalize`). Both go through `runReleaseStage({ mode, ...options })`, which you can call from code too. Its options are a union keyed by `mode`, so each mode accepts only its own stage's options: `ReleaseOptions` for `full`, `PrepareOptions` for `prepare`, and `ResumeOptions` plus `FinalizeOptions` for `finalize`.

## ModuleRegistry

Read-only registry of the modules discovered in the repository, with O(1) lookup by module ID.

```typescript
interface ModuleRegistry {
  getModuleIds(): string[];
  getModule(moduleId: string): Module;
  hasModule(moduleId: string): boolean;
  getModules(): ReadonlyMap<string, Module>;
}
```

`getModule` throws an error if the module ID does not exist; use `hasModule` to check first. Module IDs follow Gradle-style notation (`:` for the root, `:core`, `:lib:utils`).

## Adapter Extension Points

The following interfaces are implemented by adapter plugins to teach Versu how to work with a specific build system. See [Custom Adapters](/guide/advanced/adapters) for a full walkthrough.

### AdapterIdentifier

Identifies whether an adapter can handle a project, typically by checking for build-system-specific files (e.g., `build.gradle`, `pom.xml`, `package.json`).

```typescript
interface AdapterIdentifier {
  /** Adapter metadata with ID and capabilities. */
  readonly metadata: AdapterMetadata;

  /** Returns true if this adapter can handle the project. */
  accept(projectRoot: string): Promise<boolean>;
}
```

`AdapterMetadata` carries the adapter `id` and its `capabilities` (currently `supportsSnapshots`, which controls whether `--append-snapshot` is honored).

### AdapterIdentifierFactory

Creates an `AdapterIdentifier` instance for a given adapter ID. Provided by plugins through their [adapter contract](/guide/advanced/plugins).

```typescript
interface AdapterIdentifierFactory {
  readonly id: string;

  create(): Promise<AdapterIdentifier>;
}
```

### ModuleSystemFactory

Abstract factory that creates the build-system-specific components. Each adapter provides its own implementation.

```typescript
interface ModuleSystemFactory {
  /** Creates a module detector for discovering modules. */
  createDetector(outputFile: string): Promise<ModuleDetector>;

  /** Creates a strategy for writing versions to build files. */
  createVersionUpdateStrategy(
    moduleRegistry: ModuleRegistry,
  ): Promise<VersionUpdateStrategy>;
}
```

### ModuleDetector

Detects all modules in a repository and returns a structured `ProjectInformation` object.

```typescript
interface ModuleDetector {
  /** Absolute path to the repository root. */
  readonly repoRoot: string;

  /** Detects all modules in the repository. */
  detect(): Promise<ProjectInformation>;
}
```

### VersionUpdateStrategy

Writes the calculated versions back to the build system's configuration files (e.g., `gradle.properties`, `pom.xml`, `package.json`).

```typescript
interface VersionUpdateStrategy {
  /** Writes version updates for multiple modules. */
  writeVersionUpdates(moduleVersions: Map<string, string>): Promise<void>;
}
```

## Project Information Helpers

Utilities for working with the `project-information.json` file that describes a project's module structure (used by the manual adapter and by adapters that generate it during detection):

```typescript
import {
  getProjectInformationPath,
  readRawProjectInformation,
  getProjectInformationFromRawData,
} from "@versu/core";
```

- `getProjectInformationPath(configDirectory)` - Resolves the path to `project-information.json` inside the `.versu` config directory.
- `readRawProjectInformation(configDirectory)` - Reads and parses the file into a `RawProjectInformation` object.
- `getProjectInformationFromRawData(raw)` - Converts raw data into a structured `ProjectInformation` (parses versions, builds the module map and finds the root module). Throws if no root module is present.

## Plugin Manager

The `pluginManager` export provides programmatic plugin management (the same operations exposed by [`versu plugin`](/tools/cli#plugin-management) CLI commands):

```typescript
import { pluginManager } from "@versu/core";

await pluginManager.list();
await pluginManager.install("@versu/plugin-gradle", true /* global */);
await pluginManager.uninstall("@versu/plugin-gradle", true /* global */);
```

## Next Steps

- [Types](/api/types) - Type definitions used by these services
- [Utilities](/api/utilities) - Git, semver and file helpers
- [Custom Adapters](/guide/advanced/adapters) - Implement these interfaces

---

Questions? Check the [GitHub Discussions](https://github.com/versuhq/versu/discussions).
