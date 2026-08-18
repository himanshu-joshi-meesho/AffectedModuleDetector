<!-- m-wiki: type=concept slug=commit-sha-strategies topic=commitshaproviders base-sha=02bfb7fa5c6e generated-at=2026-08-18T00:00:00+00:00 sources=[affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/CommitShaProvider.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/PreviousCommit.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/ForkCommit.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedBranchCommit.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedBranchCommitMergeBase.kt,affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedRawCommitSha.kt] -->

> Generated 2026-08-18 at base-sha 02bfb7fa5c6e. Type: concept. 6 sources.

# Commit SHA Strategies

Each `CommitShaProvider` implementation produces a single base commit SHA. That SHA is passed to `git diff --name-only -M95 <sha>` to produce the changed-file list.

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/CommitShaProvider.kt:CommitShaProvider`

## Strategy comparison

| Strategy | `compareFrom` value | Best for | Git command |
|---|---|---|---|
| `PreviousCommit` | `"PreviousCommit"` | Per-commit CI, feature branch builds | `git rev-parse HEAD^` |
| `ForkCommit` | `"ForkCommit"` | Finding the exact fork point from a parent branch | `git merge-base <current> <parentBranch>` |
| `SpecifiedBranchCommit` | `"SpecifiedBranchCommit"` | "All changes since branch tip" (e.g. since `main`) | `git rev-parse <branch>` |
| `SpecifiedBranchCommitMergeBase` | `"SpecifiedBranchCommitMergeBase"` | PR diff — changes introduced by this branch over `main` | `git merge-base HEAD <branch>` |
| `SpecifiedRawCommitSha` | `"SpecifiedRawCommitSha"` | Replay a specific historical diff or pipeline hand-off | uses `specifiedRawCommitSha` verbatim |

## PreviousCommit

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/PreviousCommit.kt:PreviousCommit`

Runs `git rev-parse HEAD^`. Produces the parent of the current HEAD. In a standard linear branch history this is the commit before the most recent one.

Limitation: on the very first commit in a repo `HEAD^` fails. Also gives poor results in merge-commit–heavy workflows — it only looks one commit back.

## ForkCommit

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/ForkCommit.kt:ForkCommit`

1. Gets the current branch name via `git rev-parse --abbrev-ref HEAD`.
2. Lists all branches via `git show-branch -a` and finds the first entry that is not the current branch but contains `"*"` (marking it as a branch tip).
3. Extracts the branch name from the `[...]` notation and strips `~N` / `^N` suffixes.
4. Runs `git merge-base <current> <parentBranch>`.

This can be fragile on CI when `git show-branch -a` returns many branches — the "first non-current branch with `*`" heuristic may not always pick the right parent. Prefer `SpecifiedBranchCommitMergeBase` for deterministic CI behavior.

## SpecifiedBranchCommit

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedBranchCommit.kt:SpecifiedBranchCommit`

Runs `git rev-parse <specifiedBranch>`. Returns the tip commit SHA of the named branch. The diff then covers everything between that branch tip and the current working tree — including commits on both branches since they diverged. Useful when you want "everything changed vs the current state of main".

## SpecifiedBranchCommitMergeBase

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedBranchCommitMergeBase.kt:SpecifiedBranchCommitMergeBase`

Runs `git merge-base HEAD <specifiedBranch>`. This finds the common ancestor of the current HEAD and the target branch — the exact point where this branch diverged. The diff covers only commits introduced by this branch, not unrelated commits on the target branch. This is the most useful strategy for PR-based CI workflows.

## SpecifiedRawCommitSha

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedRawCommitSha.kt:SpecifiedRawCommitSha`

Uses `AffectedModuleConfiguration.specifiedRawCommitSha` verbatim as the base SHA without any git command. Useful when a previous CI stage computes the SHA and passes it as a parameter.

## Configuration

`affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/CommitShaProvider.kt:11`

`CommitShaProviderConfiguration` is a `Serializable` data class that carries the strategy selection and all supporting fields across Gradle's configuration cache boundary:

```kotlin
data class CommitShaProviderConfiguration(
    val type: String,
    val specifiedBranch: String? = null,
    val specifiedSha: String? = null,
    val top: Sha,
    val includeUncommitted: Boolean
)
```

## Related concepts

- [Changed file detection](../03-CHANGED-FILE-DETECTION.md)
- [Configuration](../06-CONFIGURATION.md)

## Sources

- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/CommitShaProvider.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/PreviousCommit.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/ForkCommit.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedBranchCommit.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedBranchCommitMergeBase.kt`
- `affectedmoduledetector/src/main/kotlin/com/dropbox/affectedmoduledetector/commitshaproviders/SpecifiedRawCommitSha.kt`
