<!-- m-wiki: type=top-level slug=06-CONFIGURATION topic=null base-sha=02bfb7fa5c6e generated-at=2026-08-18T00:00:00+00:00 sources=[affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleConfiguration.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedTestConfiguration.kt] -->

> Generated 2026-08-18 at base-sha 02bfb7fa5c6e. Type: top-level. 2 sources.

# Configuration

AMD exposes two configuration extensions. `AffectedModuleConfiguration` is applied to the root project and controls global behavior. `AffectedTestConfiguration` is applied to each subproject and lets individual modules override which task variants AMD runs for them.

## AffectedModuleConfiguration (root project)

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleConfiguration.kt:AffectedModuleConfiguration`

Extension name: `affectedModuleDetector`

| Property | Type | Default | Description |
|---|---|---|---|
| `compareFrom` | `String` | `"PreviousCommit"` | CommitShaProvider strategy. One of: `PreviousCommit`, `ForkCommit`, `SpecifiedBranchCommit`, `SpecifiedBranchCommitMergeBase`, `SpecifiedRawCommitSha` |
| `specifiedBranch` | `String?` | `null` | Required when `compareFrom` is `SpecifiedBranchCommit` or `SpecifiedBranchCommitMergeBase` |
| `specifiedRawCommitSha` | `String?` | `null` | Required when `compareFrom` is `SpecifiedRawCommitSha` |
| `baseDir` | `String?` | `null` | Base directory for path normalization; required when using `pathsAffectingAllModules` |
| `pathsAffectingAllModules` | `Set<String>` | `emptySet()` | File/folder prefixes that trigger a full build when changed. Requires `baseDir` |
| `logFolder` | `String?` | `null` | Directory for the AMD log file. Defaults to `rootProject.rootDir` |
| `logFilename` | `String` | `"affected_module_detector.log"` | Log file name |
| `customTasks` | `Set<CustomTask>` | `emptySet()` | Extra Gradle tasks to register and guard with AMD |
| `excludedModules` | `Set<String>` | `emptySet()` | Module paths or name fragments excluded from AMD even if affected. Supports regex |
| `ignoredFiles` | `Set<String>` | `emptySet()` | Regex patterns; changed files matching any pattern are excluded before project graph lookup |
| `includeUncommitted` | `Boolean` | `true` | Whether uncommitted (staged/unstaged) changes count as "changed" |
| `buildAllWhenNoProjectsChanged` | `Boolean` | `true` | Return all projects when the diff is empty, preventing silent test-skipping |
| `top` | `String` | `"HEAD"` | Upper bound of the git range; only meaningful when `includeUncommitted=false` |

### Validation rules enforced at setter time

- `pathsAffectingAllModules` setter requires `baseDir` to be non-null; each path must exist on disk.
- `compareFrom` setter validates against the known strategy list.
- `specifiedBranch` is required for branch-based strategies.
- `specifiedRawCommitSha` is required for `SpecifiedRawCommitSha`.
- `top` setter requires `includeUncommitted=false`.

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleConfiguration.kt:87`

### CustomTask

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleConfiguration.kt:AffectedModuleConfiguration`

`AffectedModuleConfiguration.CustomTask` is a data class implementing `AffectedModuleTaskType`:

| Field | Description |
|---|---|
| `commandByImpact` | The new Gradle task name (e.g. `runLintByImpact`) |
| `originalGradleCommand` | The per-module Gradle task to depend on (e.g. `lint`) |
| `taskDescription` | Human-readable description |

## AffectedTestConfiguration (per subproject)

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedTestConfiguration.kt:9`

Extension name: `affectedTestConfiguration`

| Property | Type | Default | Description |
|---|---|---|---|
| `assembleAndroidTestTask` | `String?` | `"assembleDebugAndroidTest"` | Task used by `assembleAffectedAndroidTests` |
| `runAndroidTestTask` | `String?` | `"connectedDebugAndroidTest"` | Task used by `runAffectedAndroidTests` |
| `jvmTestTask` | `String?` | `"testDebugUnitTest"` | Task used by `runAffectedUnitTests` for Android modules |

Setting any of these to `null` causes AMD to skip that task entirely for the module. Setting a custom string (e.g. `jvmTestTask = "testReleaseUnitTest"`) overrides the default variant.

### JVM-only module override

When `jvmTestTask` remains at its default (`"testDebugUnitTest"`) and the module applies the `java` or `kotlin` plugin (not Android), the plugin routes to `AffectedTestConfiguration.DEFAULT_NON_ANDROID_JVM_TEST_TASK` (`"test"`) instead of the Android-specific task.

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetectorPlugin.kt:126`

## Typical root-project configuration

```groovy
affectedModuleDetector {
    baseDir = "${project.rootDir}"
    pathsAffectingAllModules = ["buildSrc/", "gradle/"]
    logFolder = "${project.rootDir}/build/reports"
    compareFrom = "SpecifiedBranchCommitMergeBase"
    specifiedBranch = "main"
    excludedModules = ["sample-app"]
    ignoredFiles = [".*\\.md"]
}
```

## Related concepts

- [Excluded modules and ignored files](configuration/excluded-modules.md)
- [Affected logic](05-AFFECTED-LOGIC.md)
- [Plugin entrypoint](02-PLUGIN-ENTRYPOINT.md)

## Sources

- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleConfiguration.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedTestConfiguration.kt`
