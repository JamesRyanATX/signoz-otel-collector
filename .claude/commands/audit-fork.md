---
description: Audit the custom "configurable database names" feature on a versioned branch. Run as /audit-fork <version> (e.g. /audit-fork v0.144.3).
argument-hint: <version>
allowed-tools: Bash Read
---

Audit the `multiple-database-names` fork at version `$ARGUMENTS`. Run **every check before reporting** — do not stop at first failure. Collect all results, then emit the final report table at the end.

## Argument parsing

Normalize the version:
- Strip leading `v` if absent, re-add it (so `0.144.3` and `v0.144.3` both → `v0.144.3`)
- Branch name: replace `.` with `-`, prepend `multiple-database-names-` → e.g. `multiple-database-names-v0-144-3`
- Path suffix: same dot→dash form → e.g. `v0-144-3`

Store as `VERSION`, `VERSIONED_BRANCH`, and `WORKTREE_PATH=/tmp/signoz-audit-<path-suffix>`.

---

## Step 1 — Create worktree

```bash
git worktree add "$WORKTREE_PATH" "$VERSIONED_BRANCH"
```

**Pass:** exits 0.
**Fail:** branch not found. List available versioned branches and stop — do not run further checks.

```bash
git branch --list "multiple-database-names-*"
```

**All subsequent checks run inside the worktree** (`cd "$WORKTREE_PATH"` before each bash block, or prefix every path with `$WORKTREE_PATH/`).

The cleanup command `git worktree remove --force "$WORKTREE_PATH"` runs at the end regardless of results.

---

## Step 2 — Check A: Operation interface completeness

**Goal:** Every struct implementing `Operation` must have `SetDatabase(string) Operation`. Use `ToSQL() string` as a proxy for "implements Operation."

```bash
# All types with ToSQL() string (excluding test files)
grep -rn "^func (" "$WORKTREE_PATH/cmd/signozschemamigrator/schema_migrator/" \
  --include="*.go" | grep -v "_test.go" | grep "ToSQL() string" \
  | grep -oP "(?<=func \()[A-Za-z]+" | sort -u
```

```bash
# All types with SetDatabase(string) Operation (excluding test files)
grep -rn "^func (" "$WORKTREE_PATH/cmd/signozschemamigrator/schema_migrator/" \
  --include="*.go" | grep -v "_test.go" | grep "SetDatabase(string) Operation" \
  | grep -oP "(?<=func \()[A-Za-z]+" | sort -u
```

Cross-reference: any type in the first list but not the second is a candidate. Ignore these known non-`Operation` helpers (they have `ToSQL` for their own purposes):
`Column`, `Index`, `Projection`, `MergeTree`, `ReplacingMergeTree`, `AggregatingMergeTree`, `SummingMergeTree`, `Distributed`, `TableSetting`, `TableSettings`

**PASS:** All non-ignored types in the `ToSQL` list also appear in the `SetDatabase` list.
**FAIL:** Report each missing type and its file location.

---

## Step 3 — Checks B1–B5: Manager wiring

**B1 — `WithDatabaseNames` option function exists:**
```bash
grep -n "^func WithDatabaseNames" "$WORKTREE_PATH/cmd/signozschemamigrator/schema_migrator/manager.go"
```
PASS: line found. FAIL: missing.

**B2 — `WithDatabaseNames` in sync handler:**
```bash
grep -c "WithDatabaseNames" "$WORKTREE_PATH/cmd/signozschemamigrator/main.go"
```
Then verify each occurrence is inside a `RunE` body (not just a declaration):
```bash
grep -n -B 20 "WithDatabaseNames" "$WORKTREE_PATH/cmd/signozschemamigrator/main.go" \
  | grep -E "Use:|WithDatabaseNames"
```
PASS: found inside the `sync` subcommand handler. FAIL: absent.

**B3 — `WithDatabaseNames` in async handler:**
Same check as B2 — PASS: also found inside the `async` subcommand handler. FAIL: absent in async.

Shortcut: if `grep -c` from B2 returns exactly 2 and both appearances are in `RunE` function bodies (confirmed by context), both B2 and B3 pass.

**B4 — `RunOperation` calls `SetDatabase` before `ToSQL`:**
```bash
grep -n "operation\.SetDatabase\|operation\.ToSQL\|sql = operation" \
  "$WORKTREE_PATH/cmd/signozschemamigrator/schema_migrator/manager.go" \
  | grep -v "//"
```
PASS: the `SetDatabase` line number is lower than the `ToSQL` line number within the `RunOperation` function.
Note: `RunOperationWithoutUpdate` intentionally skips `SetDatabase` (it's used for squashed migrations where the operation already has the correct database baked in from the migration file). Do not flag this as a failure.

**B5 — `Signoz*DB` constants and `Databases` var:**
```bash
grep -n "SignozLogsDB\|SignozMetricsDB\|SignozTracesDB\|SignozMetadataDB\|SignozAnalyticsDB\|SignozMeterDB\|^var Databases" \
  "$WORKTREE_PATH/cmd/signozschemamigrator/schema_migrator/manager.go"
```
PASS: all 6 constants and the `Databases` var are found.
FAIL: report which ones are missing.

---

## Step 4 — Check C: DefaultDatabaseNames uses constants

**Goal:** `DefaultDatabaseNames()` should reference `SignozLogsDB` etc., not re-hardcode `"signoz_logs"` etc. Re-hardcoding creates silent drift if a constant is renamed.

```bash
awk '/^func DefaultDatabaseNames/,/^}/' \
  "$WORKTREE_PATH/cmd/signozschemamigrator/schema_migrator/manager.go"
```

Detect raw strings inside the function:
```bash
awk '/^func DefaultDatabaseNames/,/^}/' \
  "$WORKTREE_PATH/cmd/signozschemamigrator/schema_migrator/manager.go" \
  | grep '"signoz_'
```

**PASS:** no output — the function uses the `Signoz*DB` constants.
**FAIL:** raw strings found. Report each field that is hardcoded. Mark as `*` (known pre-existing gap, not a rebase regression) and recommend replacing with constants.

---

## Step 5 — Check D1: clickhouselogsexporter

**D1a — DSN extraction in factory.go:**
```bash
grep -n "Auth\.Database\|logsDatabase\|databaseName\b" \
  "$WORKTREE_PATH/exporter/clickhouselogsexporter/factory.go"
```
PASS: `options.Auth.Database` is checked and `logsDatabase` is assigned from it (with fallback to the `databaseName` const).

**D1b — SQL uses extracted field:**
```bash
grep -n "e\.logsDatabase\|logsDatabase" \
  "$WORKTREE_PATH/exporter/clickhouselogsexporter/exporter.go" | head -20
```
PASS: `e.logsDatabase` appears in `INSERT INTO`, `PrepareBatch`, or `fmt.Sprintf` SQL-building contexts.

**D1c — UsageCollector receives extracted value:**
```bash
grep -n "WithNewUsageCollector\|logsDatabase" \
  "$WORKTREE_PATH/exporter/clickhouselogsexporter/factory.go"
```
PASS: `WithNewUsageCollector(id, client, logsDatabase)` — third argument is the extracted variable, not a hardcoded string.

---

## Step 6 — Check D2: clickhousetracesexporter

**D2a — DSN extraction in factory.go:**
```bash
grep -n "Auth\.Database\|traceDatabase\|defaultTraceDatabase" \
  "$WORKTREE_PATH/exporter/clickhousetracesexporter/factory.go"
```
PASS: `options.Auth.Database` checked, `traceDatabase` assigned from it with fallback to `defaultTraceDatabase`.

**D2b — SQL uses field in writer.go:**
```bash
grep -n "w\.traceDatabase\|traceDatabase" \
  "$WORKTREE_PATH/exporter/clickhousetracesexporter/writer.go" | head -15
```
PASS: `w.traceDatabase` used in `fmt.Sprintf` or `PrepareBatch` calls that build SQL.

**D2c — UsageCollector receives field:**
```bash
grep -n "WithNewUsageCollector\|traceDatabase" \
  "$WORKTREE_PATH/exporter/clickhousetracesexporter/factory.go"
```
PASS: `traceDatabase` (not a hardcoded string) passed as the database argument.

---

## Step 7 — Check D3: signozclickhousemetrics

**D3a — DSN extraction in factory.go:**
```bash
grep -n "connOptions\|Auth\.Database\|chCfg\.Database" \
  "$WORKTREE_PATH/exporter/signozclickhousemetrics/factory.go"
```
PASS: `connOptions.Auth.Database` checked, `chCfg.Database` overwritten when non-empty.

**D3b — SQL uses field in exporter.go:**
```bash
grep -n "cfg\.Database\|chExporter\.cfg\.Database" \
  "$WORKTREE_PATH/exporter/signozclickhousemetrics/exporter.go" | head -10
```
PASS: field appears in SQL template formatting calls (`fmt.Sprintf`).

**D3c — UsageCollector receives field:**
```bash
grep -n "NewUsageCollector\|chCfg\.Database" \
  "$WORKTREE_PATH/exporter/signozclickhousemetrics/factory.go"
```
PASS: `chCfg.Database` (not a hardcoded string) passed to `NewUsageCollector`.

---

## Step 8 — Check D4: signozclickhousemeter

**D4a — DSN extraction in exporter.go:**
```bash
grep -n "connOptions\|Auth\.Database\|cfg\.Database" \
  "$WORKTREE_PATH/exporter/signozclickhousemeter/exporter.go" | head -10
```
PASS: `connOptions.Auth.Database` checked, `cfg.Database` overwritten when non-empty.

**D4b — SQL uses field:**
```bash
grep -n "cfg\.Database\|samplesSQLTmpl\|samplesSQL" \
  "$WORKTREE_PATH/exporter/signozclickhousemeter/exporter.go"
```
PASS: `fmt.Sprintf(samplesSQLTmpl, cfg.Database, ...)` — `cfg.Database` is the database argument.

Note: this exporter has no UsageCollector — that is expected and not a failure.

---

## Step 9 — Check D5: metadataexporter

metadataexporter uses explicit config fields rather than DSN extraction.

**D5a — Config fields declared:**
```bash
grep -n "TracesDatabase\|LogsDatabase\|MetricsDatabase" \
  "$WORKTREE_PATH/exporter/metadataexporter/config.go"
```
PASS: all three fields declared with `mapstructure` tags.

**D5b — Defaults set in factory.go:**
```bash
grep -n "TracesDatabase\|LogsDatabase\|MetricsDatabase" \
  "$WORKTREE_PATH/exporter/metadataexporter/factory.go"
```
PASS: all three assigned in `createDefaultConfig`. (Hardcoded defaults here are acceptable — they're the default-value location, not SQL-building code.)

**D5c — DSN-based fallback for TracesDatabase:**
```bash
grep -n "Auth\.Database\|TracesDatabase" \
  "$WORKTREE_PATH/exporter/metadataexporter/exporter.go" | head -10
```
PASS: a conditional check like `opts.Auth.Database != "" && cfg.TracesDatabase == "signoz_traces"` is present, providing DSN-based override when the default hasn't been explicitly changed.

---

## Step 10 — Check D6: No rogue hardcoded database strings

**Goal:** Find database name strings in production exporter code that appear in SQL-execution paths rather than in default-value declarations.

```bash
grep -rn \
  '"signoz_logs\|"signoz_traces\|"signoz_metrics\|"signoz_metadata\|"signoz_analytics\|"signoz_meter' \
  "$WORKTREE_PATH/exporter/" \
  --include="*.go" | grep -v "_test.go"
```

For each hit, determine whether it is:
- **Acceptable:** inside a `const` or `var` block used only as a default config value, inside `createDefaultConfig`, or in a comment.
- **Flag:** the const/var it assigns is referenced in `PrepareBatch`, `fmt.Sprintf` for SQL, or direct query execution.

To detect the "const used in SQL" pattern, for each flagged const/var name, check whether it appears in SQL-execution lines:
```bash
# Example for a flagged const named FOO:
grep -n "FOO\|PrepareBatch\|fmt\.Sprintf" "$WORKTREE_PATH/exporter/<file>.go" | head -20
```

**Known pre-existing gaps** (mark as `*` in the report — these are NOT regressions from the rebase):
- `exporter/metadataexporter/exporter.go`: `insertStmtQuery = "INSERT INTO signoz_metadata.distributed_attributes_metadata"` — used directly in `PrepareBatch`; bypasses `cfg.MetricsDatabase`.
- `exporter/metadataexporter/json_writer.go`: `distributedTagAttrsV2Table = "signoz_logs.distributed_tag_attributes_v2"` — used directly in `PrepareBatch`; bypasses `cfg.LogsDatabase`.

Report any NEW occurrences (beyond these two known ones) as a rebase regression — upstream may have added new SQL consts with hardcoded database names.

**PASS:** Only the two known pre-existing gaps found (or none).
**FAIL (regression):** Additional SQL-path hardcodes found beyond the known two.

---

## Step 11 — Check E: Build

```bash
cd "$WORKTREE_PATH" && go build ./... 2>&1
```

**PASS:** exits 0, no output.
**FAIL:** compiler errors. If errors are in files touched by the custom commit (files in `cmd/signozschemamigrator/` or `exporter/`), flag as a fork regression. If errors are in unrelated upstream files, note separately.

---

## Step 12 — Check F: Tests

```bash
cd "$WORKTREE_PATH" && go test -count=1 ./cmd/signozschemamigrator/... ./exporter/... 2>&1
```

Allow up to 5 minutes. 

**PASS:** exits 0, all packages print `ok`.
**SKIP:** exits non-zero but all failures are `connection refused`, `context deadline exceeded`, or `dial tcp ... connect: connection refused` — ClickHouse not available; mark as SKIP.
**FAIL:** any `FAIL` line that is not attributable to a missing ClickHouse connection. Report failing package and test names.

---

## Step 13 — Cleanup worktree

Always run this, even if earlier steps failed:

```bash
git worktree remove --force "$WORKTREE_PATH"
```

---

## Step 14 — Final report

Print the structured report. Use the exact format below. For `*` items, add a `NOTES` entry explaining they are pre-existing gaps, not regressions.

```
AUDIT REPORT — <VERSIONED_BRANCH>
================================================

CHECK                                              RESULT
─────────────────────────────────────────────────  ──────
A  Operation interface completeness               PASS/FAIL
B1 WithDatabaseNames option exists                PASS/FAIL
B2 WithDatabaseNames in sync handler              PASS/FAIL
B3 WithDatabaseNames in async handler             PASS/FAIL
B4 RunOperation: SetDatabase before ToSQL         PASS/FAIL
B5 Signoz*DB constants + Databases var            PASS/FAIL
C  DefaultDatabaseNames uses constants            PASS/FAIL *
D1 clickhouselogsexporter wired                   PASS/FAIL
D2 clickhousetracesexporter wired                 PASS/FAIL
D3 signozclickhousemetrics wired                  PASS/FAIL
D4 signozclickhousemeter wired                    PASS/FAIL
D5 metadataexporter config fields                 PASS/FAIL
D6 No rogue hardcoded database strings            PASS/FAIL *
E  go build ./...                                 PASS/FAIL
F  go test ./cmd/signozschemamigrator/...         PASS/FAIL
F  go test ./exporter/...                         PASS/FAIL/SKIP
─────────────────────────────────────────────────  ──────
OVERALL                                           PASS/FAIL

FAILURES
────────
<For each FAIL: check code — file:line — finding — recommended fix>

NOTES
─────
* C  DefaultDatabaseNames() uses raw strings instead of Signoz*DB constants.
     Pre-existing gap. Fix: replace each "signoz_*" literal with its constant.
* D6 metadataexporter/exporter.go:33 and json_writer.go:25 use hardcoded
     database names in SQL execution paths. Pre-existing gap. Not a rebase
     regression unless new occurrences were found beyond these two.
```

**OVERALL is PASS** if all checks pass or fail only on `*`-marked known gaps. **OVERALL is FAIL** if any non-`*` check fails, the build breaks, or new rogue hardcodes were introduced by the rebase.
