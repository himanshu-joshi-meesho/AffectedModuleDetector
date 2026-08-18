<!-- m-wiki: type=top-level slug=01-OVERVIEW topic=null base-sha=02bfb7fa5c6e generated-at=2026-08-18T00:00:00+00:00 sources=[affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetectorPlugin.kt,README.md] -->

> Generated 2026-08-18 at base-sha 02bfb7fa5c6e. Type: top-level. 3 sources.

# Overview

AffectedModuleDetector (AMD) is a Gradle plugin for Android/Kotlin multi-module projects that answers one question at build time: **which modules actually need to be built or tested given what changed in git?**

## TL;DR

- AMD compares the current working tree (or a specified commit range) against a base commit SHA.
- It maps changed files onto Gradle modules using a trie-based project graph.
- It then walks the dependency graph to find every module that *depends on* a changed module.
- Gradle tasks for untouched modules are skipped via `task.onlyIf`, cutting CI time proportionally to how many modules are unchanged.

## Mental model

```
Git diff (changed files)
         │
         ▼
  ProjectGraph.findContainingProject()   ←──  trie over subproject dirs
         │
         ▼
   changedProjects  ──►  DependencyTracker.findAllDependents()
                                   │
                                   ▼
                          dependentProjects
                                   │
                           ┌───────┴──────┐
                           │  subset arg  │
                           └───────┬──────┘
                    ALL_AFFECTED / CHANGED / DEPENDENT
                                   │
                                   ▼
                  task.onlyIf { detector.shouldInclude(project) }
```

## Project subsets

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt:63`

| Subset | Gradle arg | What it runs |
|---|---|---|
| `ALL_AFFECTED_PROJECTS` | (default) | Changed modules + every module that depends on them |
| `CHANGED_PROJECTS` | `-Paffected_module_detector.changedProjects` | Only modules with directly changed files |
| `DEPENDENT_PROJECTS` | `-Paffected_module_detector.dependentProjects` | Only downstream dependents, not the changed module itself |
| `NONE` | — | Internal sentinel for modules outside the diff |

## Key Gradle properties

| Property | Effect |
|---|---|
| `affected_module_detector.enable` | Master switch; AMD is a no-op unless present and not `"false"` |
| `affected_module_detector.changedProjects` | Selects CHANGED_PROJECTS subset |
| `affected_module_detector.dependentProjects` | Selects DEPENDENT_PROJECTS subset |
| `affected_module_detector.modules` | Comma-delimited allowlist of module paths; only those modules can ever be included |

## Code reference table

| Symbol | Role |
|---|---|
| `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt:91` | Abstract base class + public API surface + `configure()` factory |
| `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt:AffectedModuleDetectorImpl` | Real implementation; owns `findAffectedProjects()` |
| `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt:402` | Gradle `BuildService` that holds the detector as a lazy val |
| `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetectorPlugin.kt:AffectedModuleDetectorPlugin` | Plugin entry point; wires everything at `projectsEvaluated` |
| `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/ProjectGraph.kt:ProjectGraph` | Trie-based module lookup by file path |
| `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/DependencyTracker.kt:DependencyTracker` | Reverse-dependency graph traversal |
| `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/GitClient.kt:77` | Executes git commands; delegates SHA lookup to `CommitShaProvider` |

## Sharp edges

- AMD must be applied only to the **root project**; applying it to a subproject throws immediately (`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetectorPlugin.kt:AffectedModuleDetectorPlugin`).
- `AffectedModuleDetector.configure()` (and therefore `shouldInclude()`) cannot be called before `projectsEvaluated` fires — it throws `GradleException` if accessed too early.
- When any file outside a recognized module is changed (e.g. root `build.gradle`, `buildSrc/`), AMD falls back to returning **all projects** unless `ignoreUnknownProjects=true`.
- Configuration caching is explicitly disabled (`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetectorPlugin.kt:151`) because AMD's result depends on mutable git state.

## Related concepts

- [Plugin entrypoint](02-PLUGIN-ENTRYPOINT.md)
- [Changed file detection](03-CHANGED-FILE-DETECTION.md)
- [Module graph](04-MODULE-GRAPH.md)
- [Affected logic](05-AFFECTED-LOGIC.md)
- [Configuration](06-CONFIGURATION.md)

## Sources

- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetectorPlugin.kt`
- `README.md`
