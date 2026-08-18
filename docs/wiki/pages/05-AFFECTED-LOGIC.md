<!-- m-wiki: type=top-level slug=05-AFFECTED-LOGIC topic=null base-sha=02bfb7fa5c6e generated-at=2026-08-18T00:00:00+00:00 sources=[affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt] -->

> Generated 2026-08-18 at base-sha 02bfb7fa5c6e. Type: top-level. 1 source.

# Affected Logic

`AffectedModuleDetectorImpl` is the real detector implementation. It orchestrates `ProjectGraph`, `DependencyTracker`, and the git-changed files to produce the final set of affected modules, taking into account the requested `ProjectSubset`, unknown file handling, `buildAllWhenNoProjectsChanged`, and the module exclusion/allowlist filters.

## findAffectedProjects — decision flow

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt:AffectedModuleDetectorImpl`

```
1. changedFilesProvider.getOrNull()
      null?  → return allProjects  (git unavailable → fail-open)

2. For each changed file:
      affectsAllModules(file)?  → return allProjects
      findContainingProject(file) → changedProjects  OR  unknownFiles

3. If !ignoreUnknownProjects && unknownFiles not empty:
      (handled inside findChangedProjects — returns allProjects early)

4. buildAllWhenNoProjectsChanged && changedProjects.isEmpty && unknownFiles.isEmpty
      → buildAll = true

5. if buildAll && subset != CHANGED_PROJECTS → return allProjects

6. return based on subset:
      ALL_AFFECTED_PROJECTS  → changedProjects + dependentProjects
      CHANGED_PROJECTS       → changedProjects
      DEPENDENT_PROJECTS     → dependentProjects
```

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt:611`

## shouldInclude gate

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt:510`

```kotlin
val isProjectAffected  = affectedProjects.contains(project)
val isProjectProvided  = isProjectProvided2(project)  // modules allowlist
val isModuleExcludedByName   = config.excludedModules.contains(project.path) || ...substringAfter(':')
val isModuleExcludedByRegex  = config.excludedModules.any { project.path.matches(it.toRegex()) }
val isNotModuleExcluded      = !(isModuleExcludedByName || isModuleExcludedByRegex)

return isProjectAffected && isProjectProvided && isNotModuleExcluded
```

Three independent gates must all pass. Exclusion by regex means a pattern like `":feature:.*"` can exclude an entire feature namespace.

## affectsAllModules — root-level change detection

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt:648`

Files matching any prefix in `AffectedModuleConfiguration.pathsAffectingAllModules` trigger a full build. Common entries: `"buildSrc/"`, `"gradle/"`, root `"build.gradle"`. The file path is normalized from git-relative to project-relative via `toPathSections()` before the prefix check.

Requires `baseDir` to be set (the configuration setter enforces this).

## unknownFiles handling

Files that don't map to any module via `ProjectGraph.findContainingProject()` are accumulated in `unknownFiles`. By default (`ignoreUnknownProjects=false`), any unknown file causes `findChangedProjects()` to return `allProjects` immediately. Setting `ignoreUnknownProjects=true` (wired internally) skips this fallback and discards unknown files.

## buildAllWhenNoProjectsChanged

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleConfiguration.kt:AffectedModuleConfiguration`

Default: `true`. When the diff is empty (no changed files, no unknown files), AMD returns all projects so that "no changes detected" doesn't silently skip all tests. Can be set to `false` if you want AMD to produce an empty set on a clean diff.

## isProjectProvided2 — modules allowlist

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt:525`

If `-Paffected_module_detector.modules=:a,:b` is passed, only those exact module paths can ever pass `shouldInclude`. Modules outside the allowlist are treated as not provided, even if the graph marks them as affected.

This is distinct from `AffectedModuleDetector.isProjectProvided(project)` (the static companion method used by the plugin) which reads from the configuration extension — both ultimately consult the same modules set.

## Lazy evaluation

All three computed sets (`changedProjects`, `dependentProjects`, `affectedProjects`) are `by lazy`. They are computed at most once and cached. The first call to `shouldInclude()` or `getAllAffectedProjects()` triggers the chain.

## Sharp edges

- `CHANGED_PROJECTS` subset short-circuits `findAffectedProjects()` early — it returns `changedProjects` directly without running `buildAll` logic. So `buildAllWhenNoProjectsChanged` has no effect under `CHANGED_PROJECTS`.
- `dependentProjects` calls `findAllDependents` for each path in `changedProjects` separately — if a module appears multiple times in `changedProjects` (unlikely but possible), its dependents are still deduped via the result set.
- The `NONE` subset variant in `getSubset()` is used for display/reporting purposes (e.g. the test config generator), not for `shouldInclude()` gating.

## Related concepts

- [Module graph](04-MODULE-GRAPH.md)
- [Configuration — excluded modules](configuration/excluded-modules.md)
- [Overview](01-OVERVIEW.md)

## Sources

- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt`
