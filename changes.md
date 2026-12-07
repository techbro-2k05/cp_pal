# Changes — CP Companion (cp_pal)

**Context documents:** [`docs/REQUIREMENTS.md`](docs/REQUIREMENTS.md) (scope, principles, acceptance criteria) and [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) (design, data model, ADRs, build order). This file records changes made against those documents; it does not duplicate their content.

---

## Patched fixes

### 1. Attempt history now returns newest-first (`src/data/repositories/attempts.ts`)

**Problem:** `listAttempts()` chained `.reverse().sortBy('occurredAt')`. In Dexie, `sortBy()` re-sorts the collection in ascending order, so the preceding `reverse()` was a no-op and attempts came back oldest-first — the wrong order for an attempt-history view.

**Fix:** Fetch rows with `toArray()`, then sort descending by `occurredAt` so the most recent attempt appears first.

**Alignment:** Supports REQUIREMENTS.md MVP acceptance criterion that the side panel shows per-problem attempt history; the UI displays attempts in the order users expect (latest on top).

### 2. Newly created platform attempt no longer reports a false verdict change (`src/data/repositories/attempts.ts`)

**Problem:** `upsertPlatformFields()` returned `verdictChangedToAc: fields.outcome === 'AC'` for a brand-new attempt. A newly inserted attempt has no previous verdict to change *from*, so this flag was semantically wrong — it could falsely signal a TESTING→OK transition on first insert.

**Fix:** Newly created platform attempts now return `verdictChangedToAc: false`. Only the upsert-of-existing path computes a real transition (`previousOutcome !== 'AC' && fields.outcome === 'AC'`).

**Alignment:** Supports ARCHITECTURE.md §6 (upsert is idempotent; verdict changes are detected by comparing stored vs. incoming outcome) and §10 (the upsert/verdict-change path is covered by tests — see `upsert.test.ts`).

### 3. Removed unreachable dead code (`src/background/sync-coordinator.ts`)

**Problem:** The sync loop had two consecutive `if` blocks that both break on `state.initialImportComplete && reachedKnownFinal`. The second block was unreachable because the first already breaks when `reachedKnownFinal` is true.

**Fix:** Removed the duplicate block. The single remaining condition at the end of each page handles `reachedKnownFinal`, initial-import cap, and `hasMore`/empty-page termination.

**Alignment:** Supports ARCHITECTURE.md §5 sync algorithm (persist cursor after each page; stop when reaching a stored final-verdict submission) and §9 (MV3 workers are ephemeral — each run does a few pages, saves the cursor, exits).

---

## Verification

- `npx tsc --noEmit` — clean, no type errors
- `npx vitest run` — 12/12 tests pass (5 test files)
- No changes to public API surfaces, schemas, or the Dexie version(1) store definition

---

## Suggested ideas (aligned with docs)

The following ideas are drawn from the open questions and P1 items in `docs/REQUIREMENTS.md` §10 and `docs/ARCHITECTURE.md` §14. They are listed here for awareness; none are required for the current patch.

### LeetCode proof-of-concept (REQUIREMENTS.md ADR-004)
- Verify which LeetCode data path actually works in a real browser: service-worker `fetch` with `credentials: 'omit'`, a narrow content-script path, or manual entry only.
- Current code treats LeetCode as metadata-only (`fetchMetadata: true`, `syncSubmissions: false`) — history import remains manual until the PoC confirms a viable path.

### Review scheduling (ARCHITECTURE.md §8, §14)
- The fixed ladder `[1, 3, 7, 14, 30, 60]` is isolated in `src/domain/reviews.ts`, making it easy to swap for FSRS or SM-2 once review history exists. Revisit intervals with real data.

### P1 features (REQUIREMENTS.md §4)
- Separate dashboard page with attempts, solved problems, recurring failure categories, and due reviews.
- Topic-level summaries using platform-provided tags (Codeforces) and user labels.
- Optional Chrome notifications, disabled by default.

### Minor polish
- `CurrentProblem.tsx` sends `FETCH_METADATA` for LeetCode on every problem change. Consider checking `metadataFetchedAt` on the existing problem record before refetching, to avoid redundant GraphQL calls.
- Consider adding `problemsetName` support in `parseCodeforces()` for nonstandard Codeforces problemset URLs (currently all Codeforces URLs produce `contest:<id>:<index>` keys).

---

## Change log

| Date | Change | File |
|------|--------|------|
| 2026-12-08 | `listAttempts` returns descending order | `src/data/repositories/attempts.ts` |
| 2026-12-08 | New platform attempt `verdictChangedToAc: false` | `src/data/repositories/attempts.ts` |
| 2026-12-08 | Removed unreachable break block | `src/background/sync-coordinator.ts` |
| 2026-12-08 | This changelog created | `changes.md` |