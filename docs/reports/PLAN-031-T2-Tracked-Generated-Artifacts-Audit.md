# Status

Investigation Complete

Implementation: Not Started (audit only; no artifact changed)

Production Code Modified: No

ADR Required: No

Recommended Next Sprint:
PLAN-031-T2b – Untrack the three audited artifacts (owner disposition
required first; see Decisions Requested)

---

## Executive Summary

PLAN-031 §2.3 (T2; issue #11) asked whether the three generated files
tracked at the repository root are appropriate repository and reviewer
context: `test_results.txt`, `review.diff` and `review.patch`.

All three are **stale generated snapshots committed into the
repository**; the operator's intent in committing them is unknown:
- `review.diff` and `review.patch` are copies of review diffs. Every change
  in them is already in git history through the commits they were made
  from.
- `test_results.txt` is an obsolete unit-test log. It records 66 tests and
  one error; the suite now has 882 tests (Claude-reported, issue #9).

None of the four checks below found credentials, user-profile paths,
email addresses or URLs. The only network identifiers are 15
private-range IPv4 tokens and one MAC-like token in `review.patch`. Every
one of them also appears elsewhere in the current tree, mostly in
`tests/`. These are pattern-based checks of the current versions only;
they are not a sanitization certificate.

**Recommendation for all three: remove from tracking** (keep any local
copy), and add ignore rules so review snapshots are not re-added. Until
the owner decides, all three stay excluded from AI review context, as
PLAN-031 §2.3 already requires. History rewriting is **not** recommended.

## Investigation

### Baseline and versions examined

- Repository revision: `main` at
  `65ad942667cc51dcad2b24611a5813eb728d5fc3`, the integration recorded on
  issue #11. Examined from a clean worktree.
- Committed blobs examined, via `git show 65ad942:<path>`:

| File | Blob | Size | Encoding | Lines |
|---|---|---|---|---|
| `test_results.txt` | `3f933a1` | 23,466 B | UTF-16 LE with BOM, CRLF | 196 |
| `review.diff` | `039d5cd` | 3,296 B | UTF-16 LE with BOM, CRLF | 51 |
| `review.patch` | `56f950e` | 44,066 B | UTF-8 | 1,012 |

- The earlier committed revision of `review.patch` (in `0113be8`) and all
  other history were **not** content-audited.

### Method

1. Metadata and history: `git ls-files -s`, `git log --follow`,
   `git check-ignore -v --no-index`, `git log -S` on `.gitignore`.
2. References: `git grep` across tracked files for the three names.
3. Content checks. Scratch scripts outside the repository decoded each
   blob in memory and printed **counts and structure only**, never matched
   values, for these categories:
   - credential keywords and token prefixes (password, secret, token,
     community, API key, private-key headers, common cloud and GitHub
     token prefixes);
   - IPv4 addresses, classified as documentation, private, special or
     public;
   - MAC-like strings, email addresses and user-profile paths;
   - URL hosts, long hex strings and long base64-like strings.
4. Provenance of the diffs. For each file section, I checked that the
   before and after blob IDs on its `index` line exist in the object
   database. I then compared the section's changed lines with
   `git diff <pre> <post>` regenerated from those blobs, and traced the
   commit that first introduced each after-version
   (`git log --find-object`).
5. Local working copies in the main checkout: metadata only (size,
   modification time, blob hash, number and top-level directories of
   their diff sections, and whether their after-versions exist in the
   object database).

No artifact content was executed. No test suite, network operation or
tool installation was performed, and no file other than this report was
created in the repository.

## Findings

Labels: **[Verified]** established from repository data;
**[Deduction]** inferred from verified facts; **[Reported]** stated in an
earlier report and not re-checked; **[Unknown]**.

### `test_results.txt`

| Aspect | Finding |
|---|---|
| Introduced | `034bc28` (2026-07-22, CLASS-007) inside a 16-file commit; never modified since **[Verified]** |
| Ignore rule | Matched by `.gitignore:47` (`test_results.txt`), which `35a1021` (ACC-001) added on 2026-07-23, the day **after** the file was committed. Ignore rules do not untrack tracked files, which is why it remains **[Verified]** |
| Content | A unittest console log: 66 tests, `FAILED (errors=1)`, one traceback in a CSV-export test **[Verified]**. STAB-001 later fixed that long-standing CSV-export failure **[Reported]**. The current suite has 882 tests **[Reported (Claude, issue #9)]** |
| Generation | UTF-16 LE with BOM and CRLF, which is consistent with Windows PowerShell 5.1 `>` redirection **[Deduction]** |
| Hygiene | No credential keywords, IP or MAC addresses, emails, user-profile paths or URLs. The 125 long tokens are Python identifiers (123) and separator lines (2). Both traceback file references are under the repository directory **[Verified]** |
| Other effects | VER-025 reports that its non-UTF-8 encoding breaks bare `pytest` collection **[Reported]** |
| References | `.gitignore`; ARCH-031, PLAN-031, VER-025; the draft `docs/development/Documentation-Hierarchy.md` |
| Risk as context | **Misleading**: it presents a failing test status that is months obsolete |

### `review.diff`

| Aspect | Finding |
|---|---|
| Introduced | `a787a3b` (2026-07-29, KNOW-001), a single-file commit; never modified since **[Verified]** |
| Ignore rule | None matches **[Verified]** |
| Content | A unified diff of 2 files (`ROADMAP.md`, `docs/architecture/README.md`), +22/−0. Both after-versions were first committed in `0c5116a` (2026-07-28, KNOW-001), the day before the snapshot was committed **[Verified]** |
| Fidelity | The `docs/architecture/README.md` section matches the regenerated diff exactly. The `ROADMAP.md` section matches only after reversing a code-page 437 decoding of UTF-8 in 2 lines (non-ASCII punctuation garbled) **[Verified]**. The snapshot was therefore captured through a console with the OEM code page and saved as UTF-16 **[Deduction]** |
| Hygiene | No sensitive categories found. Every changed line exists in committed history **[Verified]** |
| Generation | Produced for a review of the KNOW-001 change, then committed separately **[Deduction]**. The operator's intent is **[Unknown]** |
| References | Many plans and reports since PLAN-RULE-006 record it as a "pre-existing, unrelated" modified file. OPS-001's planned pre-flight allow-lists it by name |
| Risk as context | **Misleading and redundant**: a stale, partly corrupted copy of history |

### `review.patch`

| Aspect | Finding |
|---|---|
| Introduced | `0113be8` (2026-08-03, FEAT-003D), with 9 file sections. Replaced in `525395d` (2026-08-12, RULE-003) by the current version **[Verified]** |
| Ignore rule | None matches **[Verified]** |
| Content | A unified diff of 3 files (the REPORT-001 report, `networkmapper/exporters/markdown_exporter.py`, `tests/test_markdown_exporter.py`), +892/−25. All after-versions were first committed in `8f9151c` (2026-08-06, REPORT-001) **[Verified]** |
| Fidelity | All three sections match the diffs regenerated from in-history blobs exactly **[Verified]** |
| Hygiene | No credential keywords, emails, user-profile paths or URLs. 15 IPv4 tokens (14 distinct), all private-range; 1 MAC-like token. All 14 addresses and the MAC also appear elsewhere in the current tree (12 of the addresses in `tests/`); within the patch they occur only in the REPORT-001 report and the Markdown exporter tests **[Verified]**. This is consistent with test-fixture origin **[Deduction]**. It does not establish that no value was ever copied from a real site; that origin is **[Unknown]** and outside this audit |
| Generation | A review snapshot of the REPORT-001 change, later included in the unrelated RULE-003 commit **[Deduction]**. The operator's intent is **[Unknown]** |
| References | ARCH-031, PLAN-031 and the draft documentation-hierarchy investigation only |
| Risk as context | **Misleading and redundant**: an unrelated change inside a RULE-003 commit, duplicating history |

### Local working copies (main checkout, not committed)

These are distinct from the committed versions above and were not
modified.

| Path | State | Metadata |
|---|---|---|
| `review.diff` | Modified (working blob `f7cf8fb` ≠ committed `039d5cd`) | 160,474 B; last modified 2026-10-06; a different snapshot, with 5 diff sections (docs, networkmapper, tests) whose after-versions all exist in history |
| `diff.md` | Untracked | 58,793 B; last modified 2026-09-29; 7 diff sections (devtools, docs, networkmapper, tests) whose after-versions all exist in history |

Their contents were not hygiene-scanned. The local `review.diff` differs
from the tracked version and is a later snapshot **[Verified: blob hash and
modification date]**. How it is currently generated, and whether it is
still regenerated, is **[Unknown]**.

## Recommendations

| Artifact | Recommendation | Rationale |
|---|---|---|
| `test_results.txt` | **Remove from tracking.** Already covered by `.gitignore:47`, so nothing more is needed to keep it out | Obsolete and misleading; reportedly breaks bare pytest collection; no content worth keeping |
| `review.diff` | **Remove from tracking**, keeping the local working copy (`git rm --cached`), and **add an ignore rule** | Duplicates history and is partly corrupted. The local copy is a different, later snapshot: a plain `git rm` would delete it, and without an ignore rule it would show as untracked and could be re-added |
| `review.patch` | **Remove from tracking** and **add an ignore rule** | Duplicates history; it is an unrelated change committed inside RULE-003 |
| All three, until disposed | **Exclude from review context** (already PLAN-031 §2.3) | Their content is stale and could mislead an AI reviewer about the current state |

Suggested convention for the follow-up: write review snapshots to an
ignored location (`output/` is already ignored) or ignore the root-level
names `review.diff`, `review.patch` and `diff.md`. The follow-up should
also check OPS-001's planned pre-flight allow-list, which names
`review.diff` and `diff.md`. It remains valid for untracked ignored files,
but should be confirmed.

**History:** removing a file from tracking does not purge it from history.
None of the inspected current versions contained a sensitive category, so
rewriting history is not recommended. The earlier `review.patch` revision
(`0113be8`) and other history were not audited. Neither this audit nor the
recommended removal certifies the rest of the repository, or its
history, as sanitized; the "no sensitive category found" result is bounded
to the three inspected blobs and the method above.

## Risks

- The pattern checks cannot detect every identifier, for example
  hostnames or customer names that match no pattern. A clean result is not
  proof of absence.
- If the follow-up uses `git rm` instead of `git rm --cached`, the local
  `review.diff` working copy is lost.
- Without ignore rules, generated snapshots can be committed again.

## Assumptions

- `main` at `65ad942` is the revision of interest, as recorded on issue
  #11.
- The private-range addresses in `review.patch` are treated as test
  fixtures because the same values appear in the current `tests/`. That
  is consistent with fixture origin, but it does not establish that no
  value was copied from a real site; their origin was not established.

## Decisions Requested (Myles)

1. **Disposition** of each artifact: remove from tracking (recommended),
   retain, or retain but exclude from review context.
2. **Ignore rules** for `review.diff`, `review.patch` and `diff.md`, or a
   convention moving review snapshots under `output/`. This is a
   `.gitignore` change for the follow-up task.
3. **History**: confirm that no history rewrite is wanted.

T2 is **not cleared** for CL1 context or OA1 enablement until these
dispositions are made and carried out. Independent review of this report
is pending.

## Sanitization

This report contains no artifact excerpts, credential values, network
identifiers or user names. It names only repository paths, commit and
blob IDs, counts and categories.
