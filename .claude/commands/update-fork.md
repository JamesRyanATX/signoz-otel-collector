---
description: Safely rebase the multiple-database-names branch to a new upstream SigNoz version. Run as /update-fork <version> (e.g. /update-fork v0.3.4).
argument-hint: <version>
allowed-tools: Bash Read Grep
---

Safely update this fork to upstream SigNoz version `$ARGUMENTS`.

This repo is a personal fork of `SigNoz/signoz-otel-collector`. The `multiple-database-names` branch carries exactly one custom commit (`feat: support custom database names`) on top of `main`. This command rebases that commit onto a new upstream version tag.

## The 22 files our custom commit touches

These are the files to watch for upstream conflicts and for the impact assessment:

```
cmd/signozschemamigrator/main.go
cmd/signozschemamigrator/schema_migrator/column_operations.go
cmd/signozschemamigrator/schema_migrator/index_operations.go
cmd/signozschemamigrator/schema_migrator/manager.go
cmd/signozschemamigrator/schema_migrator/op.go
cmd/signozschemamigrator/schema_migrator/projection_operations.go
cmd/signozschemamigrator/schema_migrator/table.go
cmd/signozschemamigrator/schema_migrator/table_operations.go
exporter/clickhouselogsexporter/exporter.go
exporter/clickhouselogsexporter/exporter_test.go
exporter/clickhouselogsexporter/factory.go
exporter/clickhouselogsexporter/options.go
exporter/clickhousetracesexporter/clickhouse_exporter_v3_test.go
exporter/clickhousetracesexporter/factory.go
exporter/clickhousetracesexporter/options.go
exporter/metadataexporter/config.go
exporter/metadataexporter/config_test.go
exporter/metadataexporter/exporter.go
exporter/metadataexporter/factory.go
exporter/signozclickhousemeter/exporter.go
exporter/signozclickhousemeter/exporter_test.go
exporter/signozclickhousemetrics/factory.go
```

## Step 1 — Normalize version and derive names

Parse `$ARGUMENTS`:
- Strip leading `v` if present, then re-add it to normalize (e.g. both `0.3.4` and `v0.3.4` → `v0.3.4`)
- Versioned branch name: replace dots with dashes, prepend `multiple-database-names-` (e.g. `multiple-database-names-v0-3-4`)

Store these as `VERSION` and `VERSIONED_BRANCH` for the rest of the steps.

## Step 2 — Pre-flight checks

Run all of these before touching anything:

```bash
# Must be clean
git status --porcelain
```
Stop if there are any uncommitted changes. Ask the user to stash or commit first.

```bash
# Versioned branch must not already exist
git branch --list "$VERSIONED_BRANCH"
```
Stop if it exists — the update for this version may have already been done, or there's a naming collision.

```bash
# Confirm we're in the right repo
git remote get-url origin
```
Should contain `signoz-otel-collector`. Stop if not.

## Step 3 — Add upstream remote if missing

```bash
git remote get-url upstream 2>/dev/null || echo "MISSING"
```

If missing:
```bash
git remote add upstream git@github.com:SigNoz/signoz-otel-collector.git
```

## Step 4 — Fetch upstream and verify the tag

```bash
git fetch upstream --tags
```

```bash
git tag --list "$VERSION"
```

Stop with a clear error if the tag doesn't exist. List the 5 most recent tags to help the user find the right name:
```bash
git tag --sort=-version:refname | head -5
```

## Step 5 — Check if main needs updating

```bash
CURRENT_MAIN=$(git rev-parse main)
TARGET_SHA=$(git rev-parse "$VERSION")
echo "main is at: $CURRENT_MAIN"
echo "target tag is at: $TARGET_SHA"
git merge-base --is-ancestor "$TARGET_SHA" main && echo "ALREADY_AT_OR_AHEAD" || echo "NEEDS_UPDATE"
```

If main is already at or ahead of the target, skip steps 6–7 and go straight to step 8.

## Step 6 — Update main

Show the user what is about to happen:
```bash
echo "Resetting main: $(git rev-parse --short main) → $(git rev-parse --short $VERSION)"
echo "Commits being pulled in:"
git log --oneline main..$VERSION
```

**Pause here and confirm with the user before proceeding.** This is a force operation.

```bash
git checkout main
git reset --hard "$VERSION"
```

## Step 7 — Force push main

**Confirm with the user before running this.** This rewrites `origin/main`.

```bash
git push origin main --force
```

## Step 8 — Create versioned branch and rebase

```bash
git checkout -b "$VERSIONED_BRANCH" multiple-database-names
```

```bash
git rebase main
```

### If rebase conflicts occur

For each conflicted file, follow this process:

1. Read the conflicted file carefully
2. Understand what upstream changed (their side) vs what our custom commit added (our side)
3. Resolve by preserving our database name configurability — the core pattern is:
   - `DatabaseNames` struct and the 6 CLI flags in the schema migrator
   - `SetDatabase()` method threading through all `Operation` implementations
   - Per-exporter `*Database` config fields and `With*Database()` option functions
   - Extracting DB name from DSN as a fallback
4. If upstream added new SQL queries or operations with hardcoded database names in any of our 22 files, add the same configurable treatment our commit applies to the existing queries
5. Stage the resolved file and continue: `git add <file> && git rebase --continue`

If the rebase becomes too complex, run `git rebase --abort`, report exactly which files conflicted and why, and ask the user how to proceed.

## Step 9 — Assess upstream impact

After a successful rebase, run this analysis to determine if our feature needs any follow-up work:

```bash
# What did our rebased commit actually change?
git diff HEAD~1 HEAD -- \
  cmd/signozschemamigrator/main.go \
  cmd/signozschemamigrator/schema_migrator/column_operations.go \
  cmd/signozschemamigrator/schema_migrator/index_operations.go \
  cmd/signozschemamigrator/schema_migrator/manager.go \
  cmd/signozschemamigrator/schema_migrator/op.go \
  cmd/signozschemamigrator/schema_migrator/projection_operations.go \
  cmd/signozschemamigrator/schema_migrator/table.go \
  cmd/signozschemamigrator/schema_migrator/table_operations.go \
  exporter/clickhouselogsexporter/exporter.go \
  exporter/clickhouselogsexporter/factory.go \
  exporter/clickhouselogsexporter/options.go \
  exporter/clickhousetracesexporter/factory.go \
  exporter/clickhousetracesexporter/options.go \
  exporter/metadataexporter/config.go \
  exporter/metadataexporter/exporter.go \
  exporter/metadataexporter/factory.go \
  exporter/signozclickhousemeter/exporter.go \
  exporter/signozclickhousemetrics/factory.go
```

```bash
# What did upstream change in these same files between old main and new tag?
OLD_MAIN_SHA="<sha captured in step 5>"
git log --oneline "$OLD_MAIN_SHA".."$VERSION" -- \
  cmd/signozschemamigrator/ \
  exporter/clickhouselogsexporter/ \
  exporter/clickhousetracesexporter/ \
  exporter/metadataexporter/ \
  exporter/signozclickhousemeter/ \
  exporter/signozclickhousemetrics/
```

```bash
# Search for any new hardcoded database name references upstream may have added
git diff "$OLD_MAIN_SHA".."$VERSION" -- \
  cmd/signozschemamigrator/ exporter/ \
  | grep -E '^\+.*\b(signoz_logs|signoz_traces|signoz_metrics|signoz_metadata|signoz_analytics|signoz_meter)\b'
```

Report to the user:
- Which of the 22 files upstream also changed
- Whether any new hardcoded database name strings were introduced (if so, flag them as requiring extension of our feature)
- Whether any new `Operation` types were added to the schema migrator (they'd need `SetDatabase()` implemented)
- Overall verdict: **no action needed** vs **specific follow-up required**

## Step 10 — Build check

```bash
go build ./...
```

Fix any compilation errors before proceeding. If errors are in our custom code, resolve them. If errors are in upstream code on the new tag (unlikely), report to the user.

## Step 11 — Push versioned branch and hand off

```bash
git push origin "$VERSIONED_BRANCH"
```

Then print a summary and stop. Do **not** touch `multiple-database-names` — downstream builds should point to the new versioned branch directly.

Summary to print:
- Versioned branch ready: `$VERSIONED_BRANCH` (pushed to origin)
- `main` updated: old SHA → `$(git rev-parse --short $VERSION)`
- Number of upstream commits pulled in
- Any follow-up items identified in the assessment (step 9)
- Verification commands for the user to run:

```bash
git log --oneline "$VERSIONED_BRANCH" -5
go test -count=1 ./cmd/signozschemamigrator/... ./exporter/...
```
