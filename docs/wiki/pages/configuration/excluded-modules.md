<!-- m-wiki: type=concept slug=excluded-modules topic=configuration base-sha=02bfb7fa5c6e generated-at=2026-08-18T00:00:00+00:00 sources=[affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleConfiguration.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt] -->

> Generated 2026-08-18 at base-sha 02bfb7fa5c6e. Type: concept. 2 sources.

# Excluded Modules and Ignored Files

AMD provides two independent filters to suppress modules or files from the change detection pipeline: `excludedModules` and `ignoredFiles`.

## excludedModules

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleConfiguration.kt:AffectedModuleConfiguration`

A `Set<String>` declared on `AffectedModuleConfiguration`. Modules whose path matches any entry are excluded from `shouldInclude()` even if the dependency graph marks them as affected.

The check in `AffectedModuleDetectorImpl.shouldInclude()`:

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt:510`

```kotlin
val isModuleExcludedByName  = config.excludedModules.contains(project.path)
                           || config.excludedModules.contains(project.path.substringAfter(':'))
val isModuleExcludedByRegex = config.excludedModules.any { project.path.matches(it.toRegex()) }
```

Two matching modes:
1. **Exact name match** — the entry equals either the full Gradle path (`:sample:sample-app`) or the path after stripping the first `:` (`sample:sample-app` or just `sample-app` for root-level modules).
2. **Regex match** — the entry is treated as a regex pattern against the full path. This allows patterns like `":sample:.*"` to exclude an entire group.

### Use case

Sample apps, internal tooling modules, or legacy modules that should always be skipped regardless of the diff:

```groovy
affectedModuleDetector {
    excludedModules = ["sample-app", ":tools:code-generator"]
}
```

### Does not affect graph traversal

Exclusion is applied only at the final `shouldInclude()` gate — not during `DependencyTracker.findAllDependents()`. An excluded module still appears as a "dependent" of its dependencies in the graph; it's just filtered out before tasks are enabled.

## ignoredFiles

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleConfiguration.kt:AffectedModuleConfiguration`

A `Set<String>` of regex patterns applied to the raw git-changed file list. Files matching any pattern are removed before the `ProjectGraph` lookup.

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/GitClient.kt:176`

```kotlin
parameters.ignoredFiles.orNull
    .orEmpty()
    .map { it.toRegex() }
    .foldRight(changedFiles) { ignoredFileRegex, fileList ->
        fileList.filterNot { it.matches(ignoredFileRegex) }
    }
```

Each pattern is compiled to a `Regex` and tested via `String.matches()`, which requires a full-string match (equivalent to `^...$` anchoring). Use `".*\\.md"` to ignore all Markdown files rather than just `"\\.md"`.

### Use case

Documentation files, generated code, or test fixture data that should never trigger a module rebuild:

```groovy
affectedModuleDetector {
    ignoredFiles = [".*\\.md", ".*CHANGELOG.*", "docs/.*"]
}
```

### Difference from excludedModules

`ignoredFiles` operates before the project graph — an ignored file never maps to any module. `excludedModules` operates after the graph — the module is identified but explicitly skipped.

## Related concepts

- [Affected logic](../05-AFFECTED-LOGIC.md)
- [Configuration](../06-CONFIGURATION.md)

## Sources

- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleConfiguration.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt`
