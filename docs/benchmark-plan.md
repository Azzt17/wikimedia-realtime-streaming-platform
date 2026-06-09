# Benchmark Plan

## Purpose

This benchmark plan defines how to test the streaming platform under controlled load.

The project uses Wikimedia EventStreams as the only data source. For stress testing, live Wikimedia events are captured and replayed at controlled rates.

## Benchmark Principle

The project must separate two concerns:

```text
Live mode     : proves real continuous ingestion
Replay mode   : proves controlled infrastructure capacity
```

Live mode depends on real Wikimedia activity rate. Replay mode controls event rate and is used for stress testing.

## Benchmark Architecture

```text
Captured Wikimedia events
        ↓
Replay producer
        ↓
Kafka topic
        ↓
Spark Structured Streaming
        ↓
ClickHouse
        ↓
Grafana / metrics dashboard
```

## Benchmark Levels

### Level 0 — Smoke Test

```text
Rate      : 10 events/sec
Duration  : 5 minutes
Purpose   : validate end-to-end correctness
```

Success criteria:

```text
No producer crash
No Kafka error
Spark job processes events
ClickHouse receives rows
Dashboard shows updates
```

### Level 1 — Correctness Test

```text
Rate      : 100 events/sec
Duration  : 10 minutes
Purpose   : validate stable pipeline behavior
```

Success criteria:

```text
No sustained consumer lag
No data parsing failure above acceptable threshold
No ClickHouse insert failure
Spark batch duration stays below trigger interval
```

### Level 2 — Baseline Stress Test

```text
Rate      : 1,000 events/sec
Duration  : 15–30 minutes
Purpose   : validate baseline multi-node capability
```

Success criteria:

```text
Kafka remains stable
Spark keeps up or lag remains bounded
ClickHouse insert rate remains stable
Dashboard remains queryable
No node runs out of memory
```

### Level 3 — Bottleneck Discovery Test

```text
Rate      : 5,000 events/sec
Duration  : 10–20 minutes
Purpose   : identify bottleneck
```

Expected bottlenecks:

```text
producer CPU
Kafka broker disk/network
Spark batch duration
ClickHouse insert throughput
analytics-node memory
dashboard query latency
```

### Level 4 — Stretch Test

```text
Rate      : 10,000 events/sec
Duration  : 5–10 minutes
Purpose   : optional stretch goal
```

This level is not mandatory for MVP. It is useful only after Level 2 and Level 3 are stable.

## Metrics to Capture

### Producer Metrics

```text
configured target events/sec
actual events/sec
send success count
send failure count
average send latency
p95 send latency
producer CPU and memory
```

### Kafka Metrics

```text
topic partitions
replication factor
under-replicated partitions
broker CPU
broker memory
broker disk usage
broker network IO
consumer lag
bytes in per second
messages in per second
```

### Spark Metrics

```text
input rows per second
processed rows per second
batch duration
processing time
scheduling delay
state store size, if used
watermark delay
failed micro-batches
```

### ClickHouse Metrics

```text
rows inserted per second
raw table row count
aggregate table row count
insert latency
query latency
disk usage
memory usage
parts count
```

### End-to-End Metrics

```text
event_time to ingest_time latency
ingest_time to processed_time latency
processed_time to dashboard availability latency
p50 latency
p95 latency
p99 latency
```

## Benchmark Tables

Recommended ClickHouse tables:

```text
wikimedia.benchmark_runs
wikimedia.benchmark_metrics_1min
wikimedia.producer_metrics
wikimedia.pipeline_latency_1min
```

Example benchmark run fields:

```text
run_id
started_at
ended_at
target_events_per_sec
actual_events_per_sec
duration_seconds
kafka_partitions
spark_workers
clickhouse_node_size
status
notes
```

## Benchmark Run Naming

Use structured names:

```text
smoke-10eps-5min
correctness-100eps-10min
baseline-1000eps-30min
bottleneck-5000eps-15min
stretch-10000eps-5min
```

## Replay Producer Requirements

The replay producer should support:

```text
--input-path
--topic
--bootstrap-servers
--rate
--duration
--loop
--compression
--producer-id
--run-id
```

Example:

```bash
python producer/replay.py \
  --input-path data/archive/recentchange.jsonl \
  --topic wikimedia.recentchange.raw \
  --rate 1000 \
  --duration 1800 \
  --run-id baseline-1000eps-30min
```

## Live Capture Requirements

The live capture process should write events as JSONL:

```text
data/archive/YYYY-MM-DD/recentchange-HH.jsonl
```

Each event should include:

```text
original Wikimedia event payload
captured_at
source_stream
capture_id
```

This allows deterministic replay later.

## Benchmark Procedure

### Before Run

```text
Confirm Terraform resources are running
Confirm Kafka brokers are healthy
Confirm Spark job is running
Confirm ClickHouse is accepting writes
Confirm Grafana dashboard is reachable
Confirm disk space is enough
Create benchmark run ID
Record initial resource usage
```

### During Run

```text
Start replay producer
Monitor Kafka lag
Monitor Spark throughput
Monitor ClickHouse inserts
Monitor CPU/RAM/disk/network
Take screenshots
Record anomalies
```

### After Run

```text
Stop producer
Wait until lag drains
Record final row counts
Export metrics
Capture Grafana screenshots
Write benchmark notes
Stop or destroy infrastructure
```

## Success Criteria for MVP

MVP benchmark success:

```text
100 events/sec stable
1,000 events/sec stable for at least 15 minutes
Grafana shows live updates
Spark writes aggregates to ClickHouse
ClickHouse dashboard queries remain responsive
Benchmark report documents bottleneck and result
```

Stretch benchmark success:

```text
5,000 events/sec tested
bottleneck identified clearly
resource metrics captured
recommendation written
```

## Benchmark Report Structure

```text
Benchmark goal
Infrastructure topology
Droplet sizes
Kafka configuration
Spark configuration
ClickHouse configuration
Test rate and duration
Observed throughput
Observed latency
Consumer lag behavior
Resource usage
Failure or bottleneck
Screenshot evidence
Conclusion
Next improvement
```

## Anti-Overclaim Rule

Do not claim:

```text
production-ready at internet scale
unlimited scalability
enterprise-grade reliability
real Wikimedia internal traffic processing
```

Safe claim:

```text
The platform demonstrates a reproducible, multi-node, cloud-deployed streaming architecture that can ingest, process, store, observe, and benchmark live event streams using Kafka, Spark, and ClickHouse.
```
