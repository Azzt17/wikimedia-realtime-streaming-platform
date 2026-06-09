# Security and Cost Guardrails

## Purpose

This document defines safety rules for running `wikimedia-realtime-streaming-platform` on DigitalOcean without accidental exposure or unnecessary credit usage.

The project is funded by available DigitalOcean credits and should be treated as an ephemeral cloud lab.

## Cost Model

The infrastructure should not run continuously.

Recommended operating pattern:

```text
terraform apply
run experiment
capture screenshots and metrics
terraform destroy
verify billing page
```

## Budget Policy

Initial budget target:

```text
Phase 1 budget target : <= $50
Available credit      : $205
Execution style       : short-lived benchmark sessions
```

Session limits:

```text
Development session : 2–4 hours
Benchmark session   : 1–2 hours
Idle cluster time   : avoid
```

## Resource Rules

Do:

```text
Use Terraform for all cloud resources
Tag every resource
Destroy resources after experiments
Use VPC private networking
Use only required droplet sizes
Start small, scale only during benchmark
Keep screenshots and metrics before destroying
```

Avoid:

```text
Unnecessary snapshots
Automatic backups unless intentionally enabled
Managed databases
Load balancers in MVP
Kubernetes in MVP
Idle droplets overnight
Large volumes without need
```

## Required Tags

All resources should include tags equivalent to:

```text
project:wikimedia-realtime-streaming-platform
owner:farid
environment:lab
managed-by:terraform
autodestroy:true
```

## Kill Switch

Every experiment must have a cleanup step.

Primary cleanup:

```bash
cd infra/terraform
terraform destroy
```

Post-destroy verification:

```text
Check DigitalOcean Droplets page
Check Volumes page
Check Snapshots page
Check Reserved IP page
Check Load Balancers page
Check Billing/Credits page
```

## Security Principles

This is a public cloud project. Default posture:

```text
deny by default
open only what is necessary
use private network for service-to-service traffic
do not expose Kafka publicly
do not expose ClickHouse publicly
do not expose Spark master publicly
protect dashboard access
```

## Public Access Policy

Allowed public services:

```text
SSH
HTTP/HTTPS to reverse proxy
```

Temporary development access:

```text
Grafana port 3000 only from trusted IP
Streamlit port 8501 only from trusted IP
```

Final preferred access:

```text
grafana.faridwajdi.web.id  → HTTPS reverse proxy → Grafana
stream.faridwajdi.web.id   → HTTPS reverse proxy → Streamlit
```

## Internal-Only Services

These should only be reachable within the VPC:

```text
Kafka broker ports
Spark master port
Spark worker UI
ClickHouse HTTP/native ports
Prometheus
Node exporters
Internal application ports
```

## SSH Policy

Recommended:

```text
SSH key only
No password login
Root login disabled after initial setup, if practical
Allow SSH only from trusted IP
Use a dedicated project SSH key
```

If using a bastion pattern:

```text
Only analytics-node or bastion has public SSH
Other nodes accessed through private IP
```

## Dashboard Security

Grafana:

```text
Change default admin password
Do not commit password to Git
Use environment variables or secrets file
Restrict public access during development
```

Streamlit:

```text
Do not expose sensitive debug data
Use reverse proxy access control if public
Avoid public write endpoints
```

Cloudflare:

```text
Use DNS proxy where appropriate
Consider Cloudflare Access later
Use HTTPS for public dashboard endpoints
```

## Secret Handling

Never commit:

```text
DigitalOcean API token
Cloudflare API token
SSH private keys
Grafana admin password
ClickHouse password
.env files
Terraform tfvars with secrets
```

Commit only examples:

```text
terraform.tfvars.example
.env.example
```

## Recommended .gitignore

```gitignore
# Secrets
.env
*.env
*.pem
*.key
id_rsa*
do_token*
cloudflare_token*

# Terraform
.terraform/
*.tfstate
*.tfstate.*
terraform.tfvars
crash.log
crash.*.log

# Data
data/archive/
data/raw/
data/replay/
*.jsonl
*.csv
*.parquet

# Python
__pycache__/
.venv/
venv/
```

## Data Policy

Wikimedia EventStreams is public data, but still handle it carefully.

Rules:

```text
Do not store unnecessary personal information beyond what the public event provides
Avoid displaying user_name prominently if not required
Focus dashboard on aggregate activity
Use raw event retention limits
```

Recommended retention:

```text
raw event archive       : short-term during benchmark
ClickHouse raw table    : limited retention for experiments
aggregate tables        : longer retention
```

## Retention Strategy

Initial ClickHouse retention:

```text
raw events       : 1–7 days
aggregates       : 30 days or more
benchmark runs   : keep
```

This prevents disk growth during repeated benchmark sessions.

## Failure Safety

Before benchmark:

```text
Check disk usage
Check memory usage
Check Kafka broker health
Check ClickHouse disk capacity
Check Spark worker memory
```

During benchmark:

```text
Stop test if disk usage exceeds safe threshold
Stop test if swap/memory pressure becomes severe
Stop test if Kafka lag grows uncontrollably
Stop test if ClickHouse insert failures occur repeatedly
```

After benchmark:

```text
Stop producer
Wait for lag to drain
Export metrics
Destroy or stop resources
```

## Cloudflare DNS Plan

Domain:

```text
faridwajdi.web.id
```

Subdomains:

```text
grafana.faridwajdi.web.id
stream.faridwajdi.web.id
```

DNS records:

```text
Type: A
Name: grafana
Value: analytics-node public IP

Type: A
Name: stream
Value: analytics-node public IP
```

Optional later:

```text
Use Cloudflare Access for authentication
Use Cloudflare proxied DNS
Use TLS termination
```

## Production-Oriented Claim Boundary

Safe claims:

```text
multi-node
cloud-deployed
Terraform-provisioned
streaming infrastructure
observable
benchmarkable
production-oriented
```

Avoid claims:

```text
fully production-ready
enterprise-grade
internet-scale
high availability guaranteed
secure by default
```

## Final Safety Checklist

Before `terraform apply`:

```text
DigitalOcean token is loaded securely
Region is sgp1
Droplet sizes are intentional
Trusted IP is correct
Backups are disabled unless intended
No add-ons are selected unintentionally
Budget target is understood
```

Before ending the day:

```text
Commit code
Push repo
Export benchmark notes
Download screenshots
Run terraform destroy if not needed
Verify DigitalOcean resources are gone
Check credits/billing page
```
