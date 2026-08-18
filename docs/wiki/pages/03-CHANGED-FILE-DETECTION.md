<!-- m-wiki: type=top-level slug=03-CHANGED-FILE-DETECTION topic=null base-sha=02bfb7fa5c6e generated-at=2026-08-18T00:00:00+00:00 sources=[affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/GitClient.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/CommitShaProvider.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/ForkCommit.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedBranchCommit.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedBranchCommitMergeBase.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/PreviousCommit.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedRawCommitSha.kt] -->

> Generated 2026-08-18 at base-sha 02bfb7fa5c6e. Type: top-level. 7 sources.

# Changed File Detection

AMD determines which files changed by running `git diff --name-only` between the current state and a configurable base commit SHA. The file list feeds into the module graph to produce `changedProjects`.

## Architecture

```
AffectedModuleConfiguration.compareFrom
           │
           ▼
  CommitShaProviderConfiguration
           │
           ▼
  GitClientImpl.findChangedFiles()
           │  returns Provider<List<String>> (Configuration Cache compatible)
           ▼
  GitChangedFilesSource (ValueSource)
           │  calls getSha() → CommitShaProvider.get(commandRunner)
           ▼
  git diff --name-only -M95 <sha>
           │
           ▼
  ignoredFiles filter (regex match)
           │
           ▼
  List<String> (relative paths from git root)
```

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/GitClient.kt:77`
`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/GitClient.kt:176`

## The git command

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/GitClient.kt:118`

```
git --no-pager diff --name-only -M95 <sha>          # includeUncommitted=true (default)
git --no-pager diff --name-only -M95 <top>..<sha>   # includeUncommitted=false
```

The `-M95` flag tells git to detect file renames with ≥95% similarity, preventing a moved file from appearing as a fresh add.

## CommitShaProvider strategies

`AffectedModuleConfiguration.compareFrom` selects the strategy. Default: `PreviousCommit`.

| Strategy | Class | How it finds the base SHA |
|---|---|---|
| `PreviousCommit` | `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/PreviousCommit.kt:PreviousCommit` | `git rev-parse HEAD^` — the immediate parent commit |
| `ForkCommit` | `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/ForkCommit.kt:ForkCommit` | `git merge-base <current> <parentBranch>` where parent branch is found via `git show-branch -a` |
| `SpecifiedBranchCommit` | `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedBranchCommit.kt:SpecifiedBranchCommit` | `git rev-parse <specifiedBranch>` — tip of the named branch |
| `SpecifiedBranchCommitMergeBase` | `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedBranchCommitMergeBase.kt:SpecifiedBranchCommitMergeBase` | `git merge-base HEAD <specifiedBranch>` — the divergence point |
| `SpecifiedRawCommitSha` | `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedRawCommitSha.kt:SpecifiedRawCommitSha` | Uses `AffectedModuleConfiguration.specifiedRawCommitSha` verbatim |

See [commit sha strategies](commitshaproviders/commit-sha-strategies.md) for detail on each strategy's use case.

## Configuration Cache compatibility

`findChangedFiles()` returns a `Provider<List<String>>` backed by `GitChangedFilesSource`, a Gradle `ValueSource`. This makes the file list a tracked input rather than an imperative side-effect, satisfying Configuration Cache requirements.

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/GitClient.kt:176`

The actual git command runs lazily inside `obtain()` — not during the configuration phase.

## ignoredFiles filter

`AffectedModuleConfiguration.ignoredFiles` is a `Set<String>` of regex patterns. After fetching the file list, each file path is tested against every pattern via `String.matches(regex)`. Files matching any pattern are excluded before the project graph lookup.

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/GitClient.kt:176`

## Path normalization

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/util/File.kt`

Git returns paths relative to the git root, but Gradle's project graph is relative to `baseDir` (or `rootProjectDir`). `toPathSections()` normalizes git-relative paths to project-relative paths before the `ProjectGraph` lookup.

## Sharp edges

- `ForkCommit` relies on `git show-branch -a` to find the parent branch — this can be unreliable on shallow clones or when many branches share the same merge base.
- `SpecifiedBranchCommit` and `SpecifiedBranchCommitMergeBase` require `specifiedBranch` to be set; the configuration setter enforces this at configuration time.
- If `changedFilesProvider.getOrNull()` returns null (e.g. git is unavailable), AMD falls back to returning **all projects** — fail-open behavior.
- `FileLogger` is `@Transient` in `AffectedModuleDetectorLoader.Parameters` because `Provider<List<String>>` is serialized for the BuildService; loggers are not serializable.

## Related concepts

- [Commit SHA strategies](commitshaproviders/commit-sha-strategies.md)
- [Module graph](04-MODULE-GRAPH.md)
- [Configuration](06-CONFIGURATION.md)

## Sources

- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/GitClient.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/CommitShaProvider.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/ForkCommit.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedBranchCommit.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedBranchCommitMergeBase.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/PreviousCommit.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedRawCommitSha.kt`
