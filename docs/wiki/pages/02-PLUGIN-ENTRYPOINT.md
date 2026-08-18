<!-- m-wiki: type=top-level slug=02-PLUGIN-ENTRYPOINT topic=null base-sha=02bfb7fa5c6e generated-at=2026-08-18T00:00:00+00:00 sources=[affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetectorPlugin.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt] -->

> Generated 2026-08-18 at base-sha 02bfb7fa5c6e. Type: top-level. 2 sources.

# Plugin Entrypoint

`AffectedModuleDetectorPlugin` is the Gradle `Plugin<Project>` entry point. It must be applied to the **root project** only.

## Lifecycle sequence

```
apply(project)
  │
  ├─ require(project.isRoot)
  ├─ registerSubprojectConfiguration()   → adds AffectedTestConfiguration to every subproject
  ├─ registerMainConfiguration()         → adds AffectedModuleConfiguration to root
  │
  └─ project.gradle.projectsEvaluated {
        AffectedModuleDetector.configure(project)   ← builds git client, graph, tracker
        registerCustomTasks(project)                 ← user-defined AffectedModuleTaskType entries
        registerTestTasks(project)                   ← runAffectedUnitTests, runAffectedAndroidTests, assembleAffectedAndroidTests
        filterAndroidTests(project)                  ← onlyIf guard on connected tests
        filterJvmTests(project)                      ← onlyIf guard on Test tasks
        filterCustomTasks(project)                   ← onlyIf guard on custom tasks
     }
```

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetectorPlugin.kt:AffectedModuleDetectorPlugin`

## Task registration

### Built-in tasks

Three tasks are always registered regardless of configuration:

| Gradle command | `InternalTaskType` | Description |
|---|---|---|
| `runAffectedUnitTests` | `ANDROID_JVM_TEST` | Runs `testDebugUnitTest` on all affected modules (including JVM-only) |
| `runAffectedAndroidTests` | `ANDROID_TEST` | Runs `connectedDebugAndroidTest` on all affected modules |
| `assembleAffectedAndroidTests` | `ASSEMBLE_ANDROID_TEST` | Assembles but does not run Android tests; for device labs |

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/InternalTaskType.kt:3`

JVM-only modules (applying `java` or `kotlin` plugins) run `test` instead of `testDebugUnitTest` when `ANDROID_JVM_TEST` fires — the plugin detects these at the `withPlugin` call site and routes to `InternalTaskType.JVM_TEST` internally.

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetectorPlugin.kt:126`

### Custom tasks

Users declare custom tasks via `AffectedModuleConfiguration.customTasks`:

```groovy
affectedModuleDetector {
    customTasks = [
        new AffectedModuleConfiguration.CustomTask(
            "runLintByImpact",   // commandByImpact
            "lint",              // originalGradleCommand
            "Runs lint on affected modules."
        )
    ]
}
```

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleConfiguration.kt:AffectedModuleConfiguration`

Custom tasks are registered under group `"Affected Module Detector custom tasks"` and are guarded by `configureTaskGuard`.

## Plugin IDs scanned per subproject

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetectorPlugin.kt:277`

The plugin uses `project.pluginManager.withPlugin(pluginId)` to discover applicable tasks. Scanned IDs:

- `com.android.application`
- `com.android.library`
- `com.android.dynamic-feature`
- `java`
- `kotlin`

Modules applying none of these plugins are invisible to AMD's task wiring (though they may still appear in the dependency graph).

## `onlyIf` guard wiring

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetectorPlugin.kt:157`

The decision for each task path is:

```
pathOrNull == null              → false  (task doesn't exist in this module)
!isProjectEnabled(project)      → true   (AMD disabled; run everything)
else                            → AffectedModuleDetector.isProjectAffected(project)
```

Combined with `isProjectProvided(project)` (checks `affected_module_detector.modules` allowlist) and `!isExcludedModule(config, path)`, the final `onlyIf` is: **affected AND provided AND not excluded**.

## BuildService plumbing

`AffectedModuleDetector.configure()` registers an `AffectedModuleDetectorLoader` as a shared `BuildService`. This ensures only one detector instance exists per build, and the lazy `detector` val inside the service defers all git + graph work until first access at execution time.

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt:402`

## Sharp edges

- `registerSubprojectConfiguration` runs before `projectsEvaluated`, so every subproject has `AffectedTestConfiguration` available during configuration.
- `filterAndroidTests` and `filterJvmTests` run on `project.tasks.configureEach` / `withType`, which means they apply lazily — tasks registered after `projectsEvaluated` still get guarded.
- Configuration cache is disabled globally by `disableConfigCache(task)` for every registered AMD task.

## Related concepts

- [Overview](01-OVERVIEW.md)
- [Task type system](task-types/task-type-system.md)
- [Configuration](06-CONFIGURATION.md)

## Sources

- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetectorPlugin.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt`
