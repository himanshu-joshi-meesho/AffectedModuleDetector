<!-- m-wiki: type=concept slug=dynamic-feature-modules topic=dfm-support base-sha=02bfb7fa5c6e generated-at=2026-08-18T00:00:00+00:00 sources=[affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/DependencyTracker.kt] -->

> Generated 2026-08-18 at base-sha 02bfb7fa5c6e. Type: concept. 1 source.

# Dynamic Feature Modules (DFM)

Android Dynamic Feature Modules declare their relationship to the base application via `android.dynamicFeatures` in the AGP DSL. This is not a standard Gradle `ProjectDependency`, so it is invisible to the configuration scan that `DependencyTracker` performs by default. AMD adds explicit graph edges for DFMs via reflection.

## The gap without DFM support

Without special handling, a change to a DFM would not bubble up to mark the base `app` module as a dependent, and a change to the base `app` module would not propagate to any DFM. This underestimates the blast radius for DFM-based architectures.

## Implementation

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/DependencyTracker.kt:68`

After the standard configuration scan loop, `DependencyTracker` calls `dynamicFeaturePaths(project, logger)` for every subproject:

```kotlin
private fun dynamicFeaturePaths(project: Project, logger: Logger?): Set<String> {
    val android = project.extensions.findByName("android") ?: return emptySet()
    val raw = runCatching {
        android.javaClass.methods
            .firstOrNull { it.name == "getDynamicFeatures" && it.parameterCount == 0 }
            ?.invoke(android)
    }.getOrElse { e ->
        logger?.warn("DependencyTracker: getDynamicFeatures reflection failed on ${project.path}; ...")
        null
    }
    if (raw !is Collection<*>) return emptySet()
    return raw.filterIsInstance<String>().mapTo(linkedSetOf()) {
        if (it.startsWith(":")) it else ":$it"
    }
}
```

For each DFM path returned, both reverse edges are added to `dependentList`:

1. `DFM → base app` (DFM path maps to the app as a dependent) — means: change a DFM, the app is also considered affected.
2. `base app → DFM` (app path maps to DFMs as dependents) — means: change the app, all DFMs are also considered affected.

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/DependencyTracker.kt:DependencyTracker`

## Why reflection

`android.dynamicFeatures` is exposed as `getDynamicFeatures()` on `ApplicationExtension` (AGP's `LibraryExtension` and `DynamicFeatureExtension` do not have this method). Accessing it directly would introduce a compile-time AGP API dependency. Reflection lets AMD call it safely only when the method is present, without requiring a specific AGP version.

The `runCatching { }.getOrElse { }` wrapping means reflection failures (wrong AGP version, obfuscated class, etc.) produce only a warning, never a build failure. DFM edges are absent in that case, but the build continues.

## Limitation

`getDynamicFeatures()` returns project paths as declared in the app's `build.gradle`. If a DFM path starts without `:` (unusual but possible), the code normalizes it by prepending `:`. AMD does not validate that each returned path actually corresponds to a known Gradle subproject — an unknown DFM path would silently add an edge for a module that `ProjectGraph` doesn't know about.

## Related concepts

- [Module graph](../04-MODULE-GRAPH.md)
- [Affected logic](../05-AFFECTED-LOGIC.md)

## Sources

- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/DependencyTracker.kt`
