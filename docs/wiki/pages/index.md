# AffectedModuleDetector Wiki

<!-- m-wiki: type=index generated-at=2026-08-18T00:00:00+00:00 base-sha=02bfb7fa5c6e -->

> Generated 2026-08-18 at base-sha 02bfb7fa5c6e.

A Gradle plugin that identifies the minimum set of Android/Kotlin modules to build or test based on git changes and the project dependency graph.

## Top-level pages

| Page | Summary |
|---|---|
| [01 — Overview](01-OVERVIEW.md) | What AMD is, ProjectSubset enum, key Gradle properties, sharp edges |
| [02 — Plugin Entrypoint](02-PLUGIN-ENTRYPOINT.md) | Plugin lifecycle, task registration, BuildService plumbing |
| [03 — Changed File Detection](03-CHANGED-FILE-DETECTION.md) | GitClient, ValueSource, CommitShaProvider strategies, ignoredFiles |
| [04 — Module Graph](04-MODULE-GRAPH.md) | ProjectGraph trie, DependencyTracker reverse map, findAllDependents |
| [05 — Affected Logic](05-AFFECTED-LOGIC.md) | AffectedModuleDetectorImpl, subset selection, unknownFiles, shouldInclude gate |
| [06 — Configuration](06-CONFIGURATION.md) | AffectedModuleConfiguration + AffectedTestConfiguration full reference |

## Concept pages

### commitshaproviders (1 page)

- [Commit SHA Strategies](commitshaproviders/commit-sha-strategies.md) — PreviousCommit, ForkCommit, SpecifiedBranch*, SpecifiedRawCommitSha — when to use each strategy

### task-types (1 page)

- [Task Type System](task-types/task-type-system.md) — AffectedModuleTaskType interface, InternalTaskType enum, custom task registration

### dfm-support (1 page)

- [Dynamic Feature Modules](dfm-support/dynamic-feature-modules.md) — DFM graph edge injection via getDynamicFeatures reflection

### configuration (1 page)

- [Excluded Modules and Ignored Files](configuration/excluded-modules.md) — excludedModules (name + regex), ignoredFiles (full-string regex), how they differ

## Suggested reading path

1. [Overview](01-OVERVIEW.md) — understand the problem and mental model
2. [Plugin Entrypoint](02-PLUGIN-ENTRYPOINT.md) — see how it wires into Gradle
3. [Changed File Detection](03-CHANGED-FILE-DETECTION.md) + [Commit SHA Strategies](commitshaproviders/commit-sha-strategies.md) — understand the git side
4. [Module Graph](04-MODULE-GRAPH.md) — understand the trie + reverse-dep map
5. [Affected Logic](05-AFFECTED-LOGIC.md) — the decision algorithm
6. [Configuration](06-CONFIGURATION.md) — all knobs

## Unexplored topics

- `util/OsQuirks.kt` — OS-specific path and line ending normalization helpers
- `FileLogger` — Gradle-compatible file logger used for debug output
- Sample app (`sample/`) — standalone Gradle project demonstrating plugin usage
