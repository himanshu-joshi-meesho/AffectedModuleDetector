<!-- m-wiki: type=concept slug=task-type-system topic=task-types base-sha=02bfb7fa5c6e generated-at=2026-08-18T00:00:00+00:00 sources=[affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleTaskType.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/InternalTaskType.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedTestConfiguration.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleConfiguration.kt] -->

> Generated 2026-08-18 at base-sha 02bfb7fa5c6e. Type: concept. 4 sources.

# Task Type System

AMD's task system is built around the `AffectedModuleTaskType` interface. The plugin ships three built-in types (`InternalTaskType`) and allows users to declare arbitrary custom types via `AffectedModuleConfiguration.customTasks`.

## AffectedModuleTaskType interface

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleTaskType.kt:AffectedModuleTaskType`

```kotlin
interface AffectedModuleTaskType : Serializable {
    val commandByImpact: String       // the aggregate root-level Gradle task name
    val originalGradleCommand: String // the per-module task to depend on
    val taskDescription: String
}
```

Every task type produces one root-level aggregate task named `commandByImpact`. That task depends on `:<module>:<originalGradleCommand>` for each affected module — it doesn't run anything directly, it just collects dependencies.

## InternalTaskType

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/InternalTaskType.kt:3`

| Enum value | `commandByImpact` | `originalGradleCommand` |
|---|---|---|
| `ANDROID_JVM_TEST` | `runAffectedUnitTests` | `testDebugUnitTest` |
| `ANDROID_TEST` | `runAffectedAndroidTests` | `connectedDebugAndroidTest` |
| `ASSEMBLE_ANDROID_TEST` | `assembleAffectedAndroidTests` | `assembleDebugAndroidTest` |
| `JVM_TEST` | `""` (not registered) | `test` |

`JVM_TEST` is an internal-only type — it's never registered as a root task. It's used as the routing target for JVM-only modules (`java` / `kotlin` plugin) inside `registerInternalTask` when `ANDROID_JVM_TEST` is being processed.

## AffectedTestConfiguration task overrides

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedTestConfiguration.kt:9`

Per-subproject overrides let individual modules substitute their own variant:

```groovy
// In a subproject's build.gradle:
affectedTestConfiguration {
    jvmTestTask = "testReleaseUnitTest"
    assembleAndroidTestTask = "assembleDevDebugAndroidTest"
}
```

Setting a field to `null` causes AMD to skip wiring that task type for the module entirely.

## Custom task registration

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleConfiguration.kt:AffectedModuleConfiguration`

Custom tasks are declared in the root `affectedModuleDetector` block:

```groovy
affectedModuleDetector {
    customTasks = [
        new AffectedModuleConfiguration.CustomTask(
            "runDetektByImpact",
            "detekt",
            "Runs Detekt on affected modules."
        )
    ]
}
```

`registerCustomTasks()` in the plugin registers a root-level `runDetektByImpact` task that depends on `:module:detekt` for every affected module applying a known plugin ID.

## Related concepts

- [Plugin entrypoint](../02-PLUGIN-ENTRYPOINT.md)
- [Configuration](../06-CONFIGURATION.md)

## Sources

- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleTaskType.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/InternalTaskType.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedTestConfiguration.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleConfiguration.kt`
