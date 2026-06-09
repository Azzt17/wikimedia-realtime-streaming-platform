# Cloud Architecture Plan

## Project Name

`wikimedia-realtime-streaming-platform`

## Project Positioning

This project is a cloud-deployed, production-oriented, multi-node real-time streaming platform.

The main goal is not merely to analyze a dataset. The main goal is to design, deploy, observe, and benchmark a streaming infrastructure that can continuously ingest live events, buffer them through Kafka, process them with Spark, store them in ClickHouse, and expose operational and analytical insights through Grafana and Streamlit.

## Core Focus

```text
Primary focus   : infrastructure-first streaming platform
Secondary focus : real-time analytics and observability
Tertiary focus  : spike detection and forecasting
```

Safe project claim:

```text
A production-oriented cloud streaming analytics platform for live Wikimedia activity events.
```

Avoid claiming the platform is fully production-ready unless TLS, secret management, high-availability dashboards, backup, monitoring, alerting, and operational runbooks are implemented.

## Cloud Provider

```text
Provider : DigitalOcean
Region   : Singapore Datacenter 1
Slug     : sgp1
Domain   : faridwajdi.web.id
DNS      : Cloudflare
```

DigitalOcean is selected because this project primarily needs multi-node compute, private networking, predictable VM cost, and Terraform-based provisioning. Managed Kafka or managed Spark is intentionally avoided in the first version because the learning objective is to understand and operate the infrastructure directly.

## Data Source

### Wikimedia EventStreams

Primary stream:

```text
https://stream.wikimedia.org/v2/stream/recentchange
```

The platform consumes live Wikimedia recent change events. These events represent real public activity across Wikimedia projects such as Wikipedia, Wikidata, Commons, and other public Wikimedia wikis.

## Streaming Modes

The platform supports three operating modes.

### 1. Live Ingestion Mode

```text
Wikimedia EventStreams
        ↓
SSE Consumer
        ↓
Kafka
        ↓
Spark Structured Streaming
        ↓
ClickHouse
        ↓
Grafana / Streamlit
```

Purpose:

```text
Prove the platform can consume real live events continuously.
```

### 2. Capture Mode

```text
Wikimedia EventStreams
        ↓
SSE Consumer
        ↓
Kafka
        ↓
Raw archive writer
        ↓
Object/local storage
```

Purpose:

```text
Build a reusable event archive for deterministic replay and benchmark testing.
```

### 3. Replay / Stress-Test Mode

```text
Archived Wikimedia events
        ↓
Replay producer
        ↓
Kafka at controlled event rate
        ↓
Spark
        ↓
ClickHouse
```

Purpose:

```text
Benchmark infrastructure capacity at controlled rates such as 100, 1,000, 5,000, and 10,000 events per second.
```

This keeps the project focused on a single source while still enabling repeatable stress tests.

## High-Level Architecture

```text
                               ┌────────────────────────────┐
                               │ Wikimedia EventStreams      │
                               │ recentchange live stream    │
                               └──────────────┬─────────────┘
                                              │
                                              ▼
                               ┌────────────────────────────┐
                               │ Ingestion / Replay Node     │
                               │ SSE consumer + replay tool  │
                               └──────────────┬─────────────┘
                                              │
                                              ▼
                    ┌──────────────────────────────────────────────┐
                    │ Kafka Cluster                                │
                    │ kafka-1 + kafka-2 + kafka-3                  │
                    │ partitions, replication, buffering, replay    │
                    └──────────────┬───────────────────────────────┘
                                   │
                                   ▼
                    ┌──────────────────────────────────────────────┐
                    │ Spark Cluster                                │
                    │ spark-master + spark-worker-1                │
                    │ Structured Streaming, windows, latency, spike │
                    └──────────────┬───────────────────────────────┘
                                   │
                                   ▼
                    ┌──────────────────────────────────────────────┐
                    │ ClickHouse Analytics Storage                  │
                    │ raw events, aggregates, metrics, alerts       │
                    └──────────────┬───────────────────────────────┘
                                   │
                                   ▼
                    ┌──────────────────────────────────────────────┐
                    │ Visualization and Access Layer                │
                    │ Grafana + Streamlit + reverse proxy           │
                    └──────────────────────────────────────────────┘
```

## Node Topology

Initial multi-node topology:

```text
kafka-1          Kafka broker 1
kafka-2          Kafka broker 2
kafka-3          Kafka broker 3
spark-master     Spark master + ingestion/replay controller
spark-worker-1   Spark worker
analytics-node   ClickHouse + Grafana + Streamlit + reverse proxy
```

This topology is intentionally simple but scalable. It demonstrates distributed Kafka, separated stream processing, and separated analytics storage/dashboard.

## Suggested Droplet Classes

Initial development profile:

```text
kafka-1          2 vCPU / 4 GB RAM
kafka-2          2 vCPU / 4 GB RAM
kafka-3          2 vCPU / 4 GB RAM
spark-master     2 vCPU / 4 GB RAM
spark-worker-1   4 vCPU / 8 GB RAM
analytics-node   4 vCPU / 8 GB RAM
```

Benchmark profile:

```text
kafka-1          CPU-optimized 2 vCPU / 4 GB RAM
kafka-2          CPU-optimized 2 vCPU / 4 GB RAM
kafka-3          CPU-optimized 2 vCPU / 4 GB RAM
spark-master     2 vCPU / 4 GB RAM
spark-worker-1   CPU-optimized 4 vCPU / 8 GB RAM
analytics-node   General purpose 2 vCPU / 8 GB RAM or better
```

The exact sizes can be adjusted in Terraform variables.

## Network Design

DigitalOcean VPC:

```text
Region : sgp1
VPC    : wikimedia-streaming-vpc
```

All nodes should communicate over private networking.

Public access should be limited to:

```text
SSH              only from trusted IP
HTTP/HTTPS       reverse proxy on analytics-node
Grafana          preferably via subdomain and access control
Streamlit        preferably via subdomain and access control
```

Internal-only ports:

```text
Kafka            9092
Spark master     7077
Spark UI         8080 / 8081
ClickHouse HTTP  8123
ClickHouse TCP   9000
Prometheus       9090, if added
Node exporter    9100, if added
```

## Domain Plan

Managed by Cloudflare:

```text
grafana.faridwajdi.web.id    → analytics-node public IP
stream.faridwajdi.web.id     → analytics-node public IP
```

Optional later:

```text
status.faridwajdi.web.id     → monitoring page
```

Recommended access pattern:

```text
Cloudflare DNS
        ↓
analytics-node public IP
        ↓
Nginx / Caddy reverse proxy
        ↓
Grafana / Streamlit
```

## Kafka Design

Topic plan:

```text
wikimedia.recentchange.raw
wikimedia.recentchange.normalized
wikimedia.recentchange.deadletter
wikimedia.recentchange.replay
```

Initial topic configuration:

```text
partitions           : 6
replication factor   : 3
min.insync.replicas  : 2
producer acks        : all
compression          : zstd or snappy
```

Partitioning strategy:

```text
Primary key option : wiki:event_type
Alternative        : wiki
Reason             : wiki alone may create partition imbalance if large projects dominate.
```

## Spark Design

Spark is used as the main stream processing layer.

Responsibilities:

```text
Consume Kafka events
Parse JSON
Normalize event schema
Apply event-time processing
Handle late events with watermarking
Compute windowed aggregates
Calculate event latency
Detect spikes
Write processed results to ClickHouse
```

Initial Spark mode:

```text
Spark Standalone
Spark Structured Streaming
Kafka source connector
ClickHouse JDBC or HTTP write path
```

Processing jobs:

```text
job_recentchange_normalizer
job_activity_window_aggregation
job_latency_metrics
job_spike_detection
job_forecast_preparation
```

## ClickHouse Design

ClickHouse is the OLAP storage layer for dashboard and analytical queries.

Suggested databases:

```text
wikimedia
monitoring
```

Main tables:

```text
wikimedia.recentchange_raw
wikimedia.recentchange_normalized
wikimedia.activity_1min
wikimedia.activity_5min
wikimedia.activity_by_wiki_1min
wikimedia.activity_by_event_type_1min
wikimedia.latency_metrics_1min
wikimedia.spike_alerts
wikimedia.forecasts
```

Recommended table strategy:

```text
raw table          : append-only event storage
aggregate tables   : dashboard query acceleration
metrics tables     : latency, throughput, processing health
alert table        : spike detection result
forecast table     : optional activity volume prediction
```

## Event Schema

Normalized event schema:

```json
{
  "event_id": 123456789,
  "event_time": "2026-06-09T10:15:30Z",
  "ingest_time": "2026-06-09T10:15:31Z",
  "wiki": "enwiki",
  "server_name": "en.wikipedia.org",
  "event_type": "edit",
  "page_title": "Example Page",
  "namespace": 0,
  "user_name": "ExampleUser",
  "is_bot": false,
  "is_minor": true,
  "old_length": 1200,
  "new_length": 1240,
  "length_delta": 40
}
```

Additional internal fields:

```text
producer_id
source_stream
kafka_topic
kafka_partition
kafka_offset
processing_time
event_latency_ms
```

## Analytics and Insight Goals

Core insight:

```text
How active are Wikimedia projects in real time?
Which projects generate the most activity?
How much traffic is bot-generated?
Are there sudden spikes in edits?
How long does it take for events to move from source to dashboard?
Can the platform handle replayed event bursts?
```

Dashboard metrics:

```text
Events per second
Events per minute
Top wiki by activity
Top changed pages
Bot vs human ratio
Minor vs non-minor edit ratio
Event type distribution
Length delta distribution
Latency p50 / p95 / p99
Kafka consumer lag
Spark processing rate
ClickHouse insert rate
Spike alerts
Forecast vs actual activity volume
```

## Observability Plan

Minimum observability:

```text
Docker logs
Kafka topic offsets
Spark Structured Streaming progress logs
ClickHouse row count and insert rate
Grafana dashboard
```

Recommended observability:

```text
Prometheus
Node Exporter
Kafka Exporter
ClickHouse Exporter
Grafana infrastructure dashboard
```

Operational metrics:

```text
CPU usage
Memory usage
Disk usage
Network IO
Kafka broker health
Kafka consumer lag
Spark input rows per second
Spark processed rows per second
Spark batch duration
ClickHouse inserts per second
Dashboard query latency
```

## Benchmark Goals

Stress-test levels:

```text
Level 1: 100 events/sec
Purpose: correctness and pipeline validation

Level 2: 1,000 events/sec
Purpose: baseline stress test

Level 3: 5,000 events/sec
Purpose: bottleneck discovery

Level 4: 10,000 events/sec
Purpose: stretch goal
```

Benchmark evidence:

```text
producer throughput
Kafka broker stability
Kafka consumer lag
Spark processing throughput
Spark batch duration
ClickHouse insert rate
dashboard query latency
resource usage per node
```

## Implementation Phases

### Phase 0 — Planning

```text
Finalize architecture
Define Terraform module structure
Define event schema
Define topic configuration
Define benchmark targets
Define security and cost guardrails
```

### Phase 1 — Terraform Foundation

```text
Create DigitalOcean project
Create VPC in sgp1
Create SSH key resource
Create firewall rules
Create droplets
Create inventory output
Tag all resources
```

### Phase 2 — Base Provisioning

```text
Install Docker
Install Java
Install Python
Install monitoring agents
Prepare directories
Configure hostnames
Verify private networking
```

### Phase 3 — Kafka Cluster

```text
Deploy kafka-1, kafka-2, kafka-3
Configure cluster listeners
Create topics
Validate replication
Test producer and consumer
```

### Phase 4 — Wikimedia Live Ingestion

```text
Build SSE consumer
Normalize recentchange event
Produce to Kafka
Handle reconnect and backoff
Write parse errors to dead-letter topic
```

### Phase 5 — Spark Streaming

```text
Deploy Spark master and worker
Create Structured Streaming job
Read Kafka
Parse event JSON
Apply watermarking
Compute windowed aggregates
Write to ClickHouse
```

### Phase 6 — ClickHouse Storage

```text
Deploy ClickHouse
Create raw and aggregate tables
Validate inserts
Optimize ORDER BY and partitioning
Test query performance
```

### Phase 7 — Dashboards

```text
Deploy Grafana
Deploy Streamlit
Configure Cloudflare DNS
Configure reverse proxy
Create dashboard panels
```

### Phase 8 — Replay and Benchmark

```text
Capture live events
Replay archived events at controlled rates
Measure throughput
Measure latency
Measure bottlenecks
Document benchmark results
```

### Phase 9 — Final Documentation

```text
Architecture diagram
Terraform usage guide
Benchmark report
Security/cost guardrails
Demo checklist
Final README
```

## Non-Goals for Initial Version

```text
No Kubernetes
No managed Kafka
No managed Spark
No multi-region deployment
No full production SLA
No complex ML model first
No public Kafka endpoint
No public ClickHouse endpoint
```

## Final Deliverables

```text
Terraform infrastructure code
Ansible or setup scripts
Kafka cluster configuration
Spark Structured Streaming jobs
ClickHouse schema
Wikimedia ingestion consumer
Replay benchmark tool
Grafana dashboard
Streamlit dashboard
Benchmark report
Architecture documentation
Security and cost guardrails
Final README
```
