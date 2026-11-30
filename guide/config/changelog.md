# Changelog Generation

Learn how to customize Versu's changelog generation.

## Basic Configuration

Versu uses [conventional-changelog-writer] under the hood to generate changelogs based on your commit history. Changelog generation will pick up all commits since the last release and format them according to the rules defined in your configuration.

You can customize both the generation of the root changelog and the module changelogs (if you're using a monorepo setup) by providing specific configurations for each.

::: code-group

```javascript [versu.config.js]
export default {
  // Other configuration options
  changelog: {
    // Changelog configuration options
    root: {
      // Root changelog configuration (optional)
      context: { /* */ }, // TemplateContext<Commit> (1)
      options: { /* */ }, // Options<Commit> (2)
    },
    module: {
      // Module changelog configuration (optional)
      context: { /* */ }, // TemplateContext<Commit> (1)
      options: { /* */ }, // Options<Commit> (2)
    },
  },
};
```

:::

<sup>1</sup> The `context` property allows you to provide additional information about the commits being processed. This can include details about the commit types, scopes, and any other relevant metadata that can be used to customize the changelog output.

<sup>2</sup> The `options` property allows you to specify various options for how the changelog is generated. This can include settings for how commit messages are formatted, how sections are organized, and any other customization options provided by the underlying changelog generation library.

## Grouping Commits

As an example lets imagine you want to group commits in your changelog by their type (e.g., features, bug fixes, etc.). You can achieve this by customizing the `context` and `options` properties in your `changelog` configuration.

::: code-group

```javascript [versu.config.js]
function commitGroupsSort(a, b) {
    const order = [
        "✨ Features",
        "🐛 Bug Fixes",
        "📝 Documentation",
        "⚡️ Performance",
        "♻️ Refactor",
        "🎨 Styling",
        "✅ Testing",
        "🤖 Build",
        "🔁 CI",
        "📦 Chores",
        "⏪ Revert",
        "❓ Other",
    ];
    return order.indexOf(a.title || "") - order.indexOf(b.title || "");
};

function transform(commit, context) {
    const typeMap = {
        feat: "✨ Features",
        fix: "🐛 Bug Fixes",
        docs: "📝 Documentation",
        perf: "⚡️ Performance",
        refactor: "♻️ Refactor",
        style: "🎨 Styling",
        test: "✅ Testing",
        build: "🤖 Build",
        ci: "🔁 CI",
        chore: "📦 Chores",
        revert: "⏪ Revert",
    };

    // 1. Create a shallow copy so we don't mutate the original
    const modifiedCommit = {...commit};

    // 2. Skip commits without a type (e.g., merge commits)
    if (!modifiedCommit.type) return null;

    /**
     * 3. Map the type to a human-friendly title with an emoji,
     * defaulting to "Other" if unknown
     */
    modifiedCommit.type = typeMap[modifiedCommit.type] || "❓ Other";

    return modifiedCommit;
};

const options = {
    // How to group the commits (mapped in transform)
    groupBy: "type",
    // The order sections appear in the changelog
    commitGroupsSort,
    // Transform raw commit data into the new format
    transform,
};

export default {
  // Other configuration options
  changelog: {
    root: {
      options,
    },
    module: {
      options,
    },
  },
};
```

:::

## Changelog Format

Output format is fully customizable with render functions: plain JavaScript functions that receive the template context and return text. You can provide your own function for the overall changelog structure, as well as for the header, the footer and individual commit entries. This allows you to create a changelog that matches your project's style and requirements.

As an example lets say we want to use a variant of the [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) format with the emojis and grouping from the previous example.

For that we need to define four functions:

- **Header** (`headerPartial`): renders the changelog header.
- **Footer** (`footerPartial`): renders the changelog footer.
- **Commit** (`commitPartial`): renders an individual commit entry.
- **Main** (`template`): renders the overall changelog structure.

Each function receives the template context (the variables Versu and [conventional-changelog-writer] provide, see [Template Variables](/guide/config/release#template-variables)); `commitPartial` also receives the commit to render. The main template calls the partials through the context (`context.headerPartial(context)`, ...), so the partials you configure, or Versu's defaults, are the ones used.

### Header

The header contains the initial part of the Keep a Changelog format.

::: code-group

```javascript [versu.config.js]
function headerPartial() {
  return `# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).`;
}
```

:::

### Footer

The footer contains just a note about the changelog being generated by Versu.

::: code-group

```javascript [versu.config.js]
function footerPartial() {
  return `---
*Generated by versu*`;
}
```

:::

### Commit

The commit partial defines how individual commits are displayed in the changelog. In this case, we want to show the commit subject and scope (if available) following Keep a Changelog's style.

::: code-group

```javascript [versu.config.js]
function commitPartial(context, commit) {
  const scope = commit.scope ? ` (${commit.scope})` : "";
  return `- ${commit.subject}${scope}`;
}
```

:::

### Main Template

The main template defines the overall structure of the changelog, including how versions and sections are organized.

::: code-group

```javascript [versu.config.js]
function versionHeading(context) {
  const { version, previousTag, currentTag, linkCompare, repoUrl, date } = context;
  if (version) {
    return linkCompare
      ? `## [${version}](${repoUrl}/compare/${previousTag}...${currentTag}) - ${date}`
      : `## [${version}](${repoUrl}/releases/tag/${currentTag}) - ${date}`;
  }
  return previousTag
    ? `## [Unreleased](${repoUrl}/compare/${previousTag}...HEAD) - ${date}`
    : "## Unreleased";
}

function template(context) {
  const { prepend, prependPlaceholder, commitGroups = [] } = context;

  const sections = commitGroups.map((group) =>
    [
      `### ${group.title}`,
      group.commits
        .map((commit) => context.commitPartial(context, commit))
        .join("\n"),
    ].join("\n\n"),
  );

  return [
    prepend && context.headerPartial(context),
    prepend && prependPlaceholder,
    versionHeading(context),
    ...sections,
    prepend && context.footerPartial(context),
  ]
    .filter(Boolean)
    .join("\n\n");
}
```

:::

Note that the header, the placeholder and the footer are only rendered when this is a new changelog rather than an update to an existing one, which is what the `prepend` variable tells.

Variables like `previousTag`, `currentTag`, `prepend` are provided by Versu during the changelog generation process, allowing you to create dynamic and informative changelogs.

In addition `prependPlaceholder` is a special variable that needs to be set in your context in order for Versu to know where to insert the new changelog content when updating an existing changelog file.

The rendered text is trimmed and ends with a single newline, so you don't need to manage leading or trailing blank lines.

### Putting It All Together

With the functions above in your `versu.config.js`, reference them in the options:

::: code-group

```javascript [versu.config.js]
// headerPartial, footerPartial, commitPartial, template,
// commitGroupsSort and transform as defined above

const context = {
  prependPlaceholder: "<!-- versu-changelog-placeholder -->",
};

const options = {
  // How to group the commits (mapped in transform)
  groupBy: "type",
  // The order sections appear in the changelog
  commitGroupsSort,
  // Transform raw commit data into the new format
  transform,
  // Render functions
  template,
  headerPartial,
  footerPartial,
  commitPartial,
};

export default {
  // Other configuration options
  changelog: {
    root: {
      context,
      options,
    },
    module: {
      context,
      options,
    },
  },
};
```

:::

Your configuration is deep-merged with Versu's defaults, so you only need to set the functions you want to change: setting just `commitPartial` keeps Versu's default main template, header and footer. The default main templates render the commits as a list, so a `commitPartial` used with them returns the entry text without a bullet, e.g. `(context, commit) => commit.subject`.

For more details on the available options and context, refer to the [conventional-changelog-writer documentation][conventional-changelog-writer].

### Example Output

Let's see the configuration in action on the running example from [Multi-Module Projects](/guide/concepts/multi-module): the `my-monorepo` workspace with the `common`, `auth`, `api`, `web` and `mobile` modules.

We will pick right after `common` receives a new feature (`feat: add shared validation helper`) and is released as `2.4.0`. Since `common` was already released before (as `2.3.1`), the version heading links a comparison between the two release tags. The generated `packages/common/CHANGELOG.md` would look like this:

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- versu-changelog-placeholder -->

## [2.4.0](https://github.com/my-org/my-monorepo/compare/common@2.3.1...common@2.4.0) - 2026-07-11

### ✨ Features

- add shared validation helper

---
*Generated by versu*

```

The other modules (`auth`, `api`, `web` and `mobile`) get the same treatment in their own `CHANGELOG.md` files as their versions cascade - see [Dependency Cascade](/guide/concepts/dependency-cascade).

## Next Steps

- [Release Notes](/guide/config/release) - The release notes counterpart
- [Pre-release Versions](/guide/config/prerelease) - Pre-release setup
- [Configuration File](/guide/config/configuration-file) - Full config reference
- [Examples](/examples/basic-setup) - Real examples

---

Ready to customize your release notes? Check out the [Release Notes](/guide/config/release) guide!

[conventional-changelog-writer]: https://github.com/conventional-changelog/conventional-changelog/tree/master/packages/conventional-changelog-writer