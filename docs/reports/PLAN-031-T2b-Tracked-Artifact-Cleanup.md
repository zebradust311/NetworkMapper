# Status

Investigation Complete

Implementation: Completed

Production Code Modified: No

ADR Required: No

Recommended Next Sprint:
PLAN-031 Phase 1a, once the owner decides the outstanding proposals
(P1, P3–P12). T2 clearance follows review and integration of this change.

---

## Summary

Implements the owner-approved cleanup amendment to issue #11
(PLAN-031-T2b; [amendment](https://github.com/zebradust311/NetworkMapper/issues/11#issuecomment-7748498877)).
It carries out the disposition recommended by the accepted audit,
[PLAN-031-T2-Tracked-Generated-Artifacts-Audit.md](PLAN-031-T2-Tracked-Generated-Artifacts-Audit.md).
The audit's findings are not changed here.

1. **Removed from tracking, index only**, using `git rm --cached`:
   `test_results.txt`, `review.diff` and `review.patch`. No file was
   deleted from disk, and no forced or broad cleanup command was used.
2. **Root-anchored ignore rules** were added to `.gitignore`:
   `/review.diff`, `/review.patch` and `/diff.md`. The existing
   `test_results.txt` rule (`.gitignore:47`) is unchanged.
3. **OPS-001 allow-list:** inspected for compatibility; no edit (see
   below).

Baseline: `main` at `223631afcc8d897e1ca427abf64ece5f00858d81` (PR #12
merge). Work was done on `task/issue-11-t2-artifact-cleanup` in an
isolated worktree. The primary checkout was neither modified nor updated.

## Files Changed

| Path | Change |
|---|---|
| `test_results.txt` | Removed from the index (blob `3f933a1`); file kept on disk |
| `review.diff` | Removed from the index (blob `039d5cd`); file kept on disk |
| `review.patch` | Removed from the index (blob `56f950e`); file kept on disk |
| `.gitignore` | +5 lines: a comment, a blank line and the three root-anchored rules |
| `docs/reports/PLAN-031-T2b-Tracked-Artifact-Cleanup.md` | This report |

No other path changed. All three files remain in history and can be
recovered with `git show 223631a:<path>`.

## Validation Performed

All results are Claude-reported, not independently verified. They were run
on the Windows development workstation with Python 3.13.

### Preservation of local copies

Non-secret metadata was recorded before and after the change: the first
16 hex digits of SHA-256, the git blob ID, the size and the modification
time. No contents were published.

| Checkout | Path | State | Before = after |
|---|---|---|---|
| Primary (`task/scanner-network-context-plan`, `f2d9b19`) | `review.diff` | Modified local copy (blob `f7cf8fb`, 160,474 B) | Identical |
| Primary | `diff.md` | Untracked (blob `4b4a513`, 58,793 B) | Identical |
| Primary | `review.patch`, `test_results.txt` | Clean tracked copies (blobs `56f950e`, `3f933a1`) | Identical |
| Cleanup worktree | all three untracked paths | Still on disk after `git rm --cached`; now reported as ignored (`!!`) | Identical, including modification time |

### Tracking and ignore checks

| Check | Result |
|---|---|
| Staged change list | Exactly `M .gitignore`, `D review.diff`, `D review.patch`, `D test_results.txt` (the report is a separate commit) |
| `git ls-files` for the four root paths | None tracked |
| `git check-ignore -v --no-index` on the root paths | `review.diff` → `.gitignore:50`, `review.patch` → `:51`, `diff.md` → `:52`, `test_results.txt` → `:47` |
| The same names in subdirectories (`docs/review.diff`, `tests/review.patch`, `docs/diff.md`, `sub/dir/diff.md`) | Not ignored |
| Similar root names (`review.diff.bak.txt`, `review.md`, `diff.txt`, `review.diffs`) | Not ignored |
| Tracked files matched by any ignore rule (`git ls-files -ci --exclude-standard`) | None |

### Full validation

`python -m devtools validate --all` in the cleanup worktree: **PASS**.
882/882 tests; the Enterprise, Homelab and Small Office benchmarks all
PASS. The working tree was clean afterwards, with no generated changes.

### Behavior of other checkouts on update (simulated)

A disposable clone in a scratch directory, outside the repository, was set
up like the primary checkout: a modified `review.diff`, clean
`review.patch` and `test_results.txt`, and an untracked `diff.md`. It
contained only synthetic edits. The clone was then moved to the cleanup
commit:

| Local state of a formerly tracked file | What happens on update |
|---|---|
| **Modified** (like the primary checkout's `review.diff`) | Git **refuses** the update ("Your local changes … would be overwritten by checkout"). Nothing is lost, but the update is blocked |
| **Clean** (like the primary checkout's `review.patch` and `test_results.txt`) | Git **deletes the file from disk**. It remains recoverable from history |
| Untracked `diff.md` | Unaffected; now reported as ignored |

The clone was deleted afterwards.

## OPS-001 Compatibility

[OPS-001](../plans/OPS-001-SNMP-Enabled-Production-Evidence-Collection.md)
is closed and kept as a historical record. Its pre-flight (`:193`,
`:205-209`) allows only `review.diff` and `diff.md` outside the pinned
paths. It builds that list from
`git status --porcelain --untracked-files=all`, which does not list ignored
files.
- After this change, both paths are ignored and no longer appear in that
  output. The allow-list entries become redundant but remain harmless: the
  check still passes.
- `review.patch` and `test_results.txt` were never listed, because they
  were clean tracked files, and still are not.
- Its step 4 check that every local operational location is gitignored is
  unaffected.

**No edit is needed. None was made** (none is authorized).

## Known Issues

- **Updating other checkouts.** Any checkout that moves to a commit that
  includes this change (by merge, pull, checkout or rebase) behaves as in
  the simulation. For the primary checkout specifically:
  - its modified `review.diff` blocks the update;
  - its clean `review.patch` and `test_results.txt` would be deleted from
    disk.

  **Before updating it, copy those three files aside, and afterwards
  restore and verify them against the hashes above.** The modified
  `review.diff` also has to be set aside before git will update. This
  report does not update the primary checkout; doing so is left for a
  separately confirmed step.
- **`test_results.txt` rule is not root-anchored.** The pre-existing
  rule ignores that name in every directory. It was left unchanged, as the
  amendment directs.
- **History is not rewritten.** The removed files, including the earlier
  `review.patch` revision in `0113be8`, remain in history. As the audit
  states, the audit does not certify history as sanitized.

## Next Recommended Sprint

Independent review of this change at its exact head, then the owner's
integration decision. T2 is cleared only after integration. PLAN-031
Phase 1a is next once the owner decides its proposals.
