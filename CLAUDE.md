# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

**Build:**
```bash
make build                  # build for host arch
make amd64                  # build for linux/amd64
make arm64                  # build for linux/arm64
make build-all              # build both architectures
```

**Docker images:**
```bash
make build-signoz-collector              # local single-platform Docker image
make build-and-push-signoz-collector     # multi-arch build + push
make build-signoz-schema-migrator        # schema migrator image
make build-and-push-signoz-schema-migrator
```

**Test:**
```bash
go test -count=1 -v -race -cover ./...   # full test suite
go test -v -run TestFunctionName ./path/to/package/  # single test
```

**Format:**
```bash
gofmt -e -s -l -w .
```

**Lint:**
```bash
make install-tools          # installs golangci-lint@v1.42.0
make lint
```

**Code generation** (after modifying `metadata.yaml` in any component):
```bash
go generate ./...           # regenerates internal/metadata/ from metadata.yaml
```

**Run locally:**
```bash
go run cmd/signozotelcollector/main.go --config ./config/default-config.yaml
```

**Schema migrator:**
```bash
# Blocking migrations (run before collector starts)
go run cmd/signozschemamigrator/main.go sync --dsn "tcp://localhost:9000"

# Non-blocking background migrations
go run cmd/signozschemamigrator/main.go async --dsn "tcp://localhost:9000"
```

## Architecture

This is a **custom OpenTelemetry Collector distribution** for the SigNoz observability platform. It wraps the upstream `go.opentelemetry.io/collector` framework and adds SigNoz-specific components that write telemetry into **ClickHouse**. Requires Go 1.23.

**Two binaries:**
- `cmd/signozotelcollector/` — the collector itself
- `cmd/signozschemamigrator/` — ClickHouse schema migration tool

**Startup flow:**
`main.go` → `signozcol.WrappedCollector` (wraps `otelcol.Collector`) → `service.Service` → either `opamp.SimpleClient` (standalone) or `opamp.ServerClient` (OpAMP remote-managed mode, enabled via `--manager-config` flag).

**`components/components.go`** is the central registry — it instantiates all receiver, processor, exporter, connector, and extension factories (both upstream contrib and SigNoz-custom). `CoreComponents()` is a subset used by the in-process simulator.

### Key Custom Components

| Path | Type | Purpose |
|------|------|---------|
| `exporter/clickhouselogsexporter/` | Exporter | Writes OTLP logs to ClickHouse (`logs_v2` + resource/attribute tables) |
| `exporter/clickhousetracesexporter/` | Exporter | Writes OTLP traces to ClickHouse |
| `exporter/signozclickhousemetrics/` | Exporter | Writes metrics to ClickHouse |
| `exporter/signozclickhousemeter/` | Exporter | Per-tenant usage metering to ClickHouse |
| `exporter/signozkafkaexporter/` | Exporter | Kafka exporter (SigNoz fork) |
| `exporter/metadataexporter/` | Exporter | Exports metadata to SigNoz |
| `processor/signozlogspipelineprocessor/` | Processor | Log transformation using Stanza operators (forked from `logstransform` processor in otel-collector-contrib) |
| `processor/signozspanmetricsprocessor/` | Processor | Generates RED metrics from spans |
| `processor/signoztailsampler/` | Processor | Tail-based trace sampling |
| `processor/signoztransformprocessor/` | Processor | Extended transform processor |
| `receiver/httplogreceiver/` | Receiver | HTTP log ingestion |
| `receiver/signozkafkareceiver/` | Receiver | Kafka receiver (SigNoz fork) |
| `receiver/clickhousesystemtablesreceiver/` | Receiver | ClickHouse system tables → metrics |
| `connectors/signozmeterconnector/` | Connector | Usage metering telemetry |
| `pkg/collectorsimulator/` | Library | In-process collector for dry-running pipeline configs |

### Component Structure Convention

Every custom component follows the upstream OTel pattern:
- `factory.go` — `NewFactory()` returning the typed factory
- `config.go` — `Config` struct implementing `component.Config` with a `Validate() error` method
- `metadata.yaml` — component type name, stability level, signal support
- `internal/metadata/` — Go code generated from `metadata.yaml` via `//go:generate mdatagen metadata.yaml` in `doc.go`

### Schema Migrator

The migrator uses two modes (`sync`/`async`) to allow blocking vs. background DDL operations. Each migration implements the `Operation` interface (`cmd/signozschemamigrator/schema_migrator/op.go`) with flags for `IsMutation()`, `IsIdempotent()`, `IsLightweight()`, and `ShouldWaitForDistributionQueue()`. Key flags (all support env var override):

- `--dsn` — ClickHouse connection string (required)
- `--replication` — enable replication mode
- `--cluster-name` — distributed cluster name
- `--clickhouse-trace-database`, `--clickhouse-log-database`, `--clickhouse-metrics-database` — per-database name overrides

### Notable Implementation Details

- **SigNoz-forked dependencies** via `go.mod` `replace` directives: `ch-go` → `SigNoz/ch-go` (dd-sketch support), `clickhouse-go/v2` → `SigNoz/clickhouse-go/v2`, `grok` → `signoz/grok`, `ksuid` → `signoz/ksuid`.
- **ClickHouse tables** use `distributed_` prefix for cluster mode; exporters contain TTL-cached attribute key deduplication to avoid redundant inserts.
- **OpAMP** integration (`opamp/`) allows a remote server to push config updates; the collector restarts itself when new config arrives via `WrappedCollector`. Agent ID is auto-generated as a ULID if not provided in the manager config.
- **Collector Simulator** (`pkg/collectorsimulator/`) spins up a complete in-memory OTel pipeline (in-memory receiver + real processors + in-memory exporter) to test log pipeline configs without a real backend.
- **Usage tracking** in `usage/` and `signozclickhousemeter` implements per-tenant telemetry volume accounting using OpenCensus stats/views tagged with tenant and exporter IDs.
