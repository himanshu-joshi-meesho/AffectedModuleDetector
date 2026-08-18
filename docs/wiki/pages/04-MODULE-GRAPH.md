<!-- m-wiki: type=top-level slug=04-MODULE-GRAPH topic=null base-sha=02bfb7fa5c6e generated-at=2026-08-18T00:00:00+00:00 sources=[affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/ProjectGraph.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/DependencyTracker.kt] -->

> Generated 2026-08-18 at base-sha 02bfb7fa5c6e. Type: top-level. 2 sources.

# Module Graph

Two data structures power AMD's ability to map changed files onto Gradle modules and then find all transitively affected modules: `ProjectGraph` (a trie over filesystem paths) and `DependencyTracker` (a reverse dependency map over Gradle configurations).

## ProjectGraph — file path → module lookup

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/ProjectGraph.kt:ProjectGraph`

`ProjectGraph` is initialized once at `projectsEvaluated` time with the root `Project`. It builds a trie where each node represents one directory segment and leaf nodes hold a `ProjectPath`.

### Trie construction

```
root
 └── affectedmoduledetector   → ProjectPath(":affectedmoduledetector")
 └── sample
      └── sample-app          → ProjectPath(":sample:sample-app")
      └── sample-core         → ProjectPath(":sample:sample-core")
      └── ...
```

For each subproject, the code computes:

```kotlin
val relativePath = it.projectDir.canonicalFile.toRelativeString(rootProjectDir)
val sections = relativePath.split(File.separatorChar)
val realSections = sections.filter { it != ".." }  // strip upward traversal
val leaf = realSections.fold(rootNode) { left, right -> left.getOrCreateNode(right) }
leaf.projectPath = it.projectPath
```

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/ProjectGraph.kt:ProjectGraph`

Canonical paths (`canonicalFile`) are used throughout to handle symlinks and platform-specific separators.

### Lookup

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/ProjectGraph.kt:findContainingProject`

`findContainingProject(filePath)` splits the file path by separator and descends the trie greedily. When no child node exists for the next segment, the current node's `projectPath` is returned. This means a file deep inside a module returns the module's path, and a file at an unknown location returns `null` (triggering "unknown file" handling in `AffectedModuleDetectorImpl`).

### allProjects

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/ProjectGraph.kt:73`

A lazy set populated by walking every node in the trie. Used as the "return everything" fallback when unknown files are detected or when AMD is disabled.

## DependencyTracker — reverse dependency traversal

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/DependencyTracker.kt:DependencyTracker`

`DependencyTracker` builds an inverted dependency map: for each `ProjectDependency` on any configuration of any subproject, it records `dependency → {projects that declare it}`. This is the set of "reverse edges" — given a changed module, who depends on it?

### Construction

```kotlin
rootProject.subprojects.forEach { project ->
    project.configurations.forEach { config ->
        config.dependencies.filterIsInstance<ProjectDependency>().forEach {
            result.getOrPut(ProjectPath(it.path)) { mutableSetOf() }.add(project.projectPath)
        }
    }
}
```

After the standard configuration scan, dynamic-feature module edges are added via `dynamicFeaturePaths()` — see [DFM support](dfm-support/dynamic-feature-modules.md).

### findAllDependents

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/DependencyTracker.kt:findAllDependents`

A recursive DFS over the reverse-dependency map. Visited nodes are tracked to avoid infinite cycles:

```kotlin
fun addAllDependents(projectPath: ProjectPath) {
    if (result.add(projectPath)) {          // set.add returns false if already present
        dependentList[projectPath]?.forEach(::addAllDependents)
    }
}
```

The starting project itself is removed from the result set at the end — a module is not its own dependent.

## How they fit together in AffectedModuleDetectorImpl

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/AffectedModuleDetector.kt:AffectedModuleDetectorImpl`

```
changedFiles (from git)
   │
   ▼
projectGraph.findContainingProject(filePath)
   ├── found    → changedProjects.add(containingProject)
   └── null     → unknownFiles.add(filePath)
                        │
                        └─► if !ignoreUnknownProjects → return allProjects

changedProjects
   │
   ▼
dependencyTracker.findAllDependents(path)  [for each path in changedProjects]
   │
   ▼
dependentProjects
```

## Sharp edges

- `ProjectGraph` uses `getSupportRootFolder()` (= `project.rootDir`) as the trie root. If `AffectedModuleConfiguration.baseDir` is set, `AffectedModuleDetectorImpl` normalizes git paths relative to that base before lookup.
- Modules whose `projectDir` is outside `rootProjectDir` (common in composite builds) produce `".."` segments that are stripped by `realSections`. This means such modules match at the root node and could shadow inner modules — usually not a problem in practice but worth knowing.
- `DependencyTracker.dependentList` is a lazy `Map` — it's only built the first time `findAllDependents` is called. Subsequent calls reuse it.

## Related concepts

- [DFM support](dfm-support/dynamic-feature-modules.md)
- [Affected logic](05-AFFECTED-LOGIC.md)
- [Changed file detection](03-CHANGED-FILE-DETECTION.md)

## Sources

- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/ProjectGraph.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/DependencyTracker.kt`
