# Terraform Plan

## Purpose

This document defines the Terraform-based provisioning plan for `wikimedia-realtime-streaming-platform`.

Terraform is used to make the cloud infrastructure reproducible, reviewable, and easy to destroy after experiments.

## Provider

```text
Cloud provider : DigitalOcean
Region         : sgp1
Provisioning   : Terraform
```

## Terraform Goals

```text
Create a dedicated DigitalOcean project
Create a VPC in Singapore
Create SSH access
Create multi-node droplets
Create firewall rules
Attach resource tags
Output connection information
Support destroy-based cleanup
```

## Repository Structure

Recommended structure:

```text
wikimedia-realtime-streaming-platform/
├── infra/
│   └── terraform/
│       ├── main.tf
│       ├── providers.tf
│       ├── variables.tf
│       ├── outputs.tf
│       ├── project.tf
│       ├── vpc.tf
│       ├── ssh.tf
│       ├── firewall.tf
│       ├── droplets.tf
│       ├── cloud-init/
│       │   └── base.yaml
│       └── terraform.tfvars.example
├── scripts/
├── ansible/
├── docs/
└── README.md
```

## Resource Naming

Project prefix:

```text
wikimedia-streaming
```

Droplet names:

```text
wikimedia-kafka-1
wikimedia-kafka-2
wikimedia-kafka-3
wikimedia-spark-master
wikimedia-spark-worker-1
wikimedia-analytics-node
```

Tags:

```text
project:wikimedia-realtime-streaming-platform
owner:farid
environment:lab
managed-by:terraform
autodestroy:true
```

## Droplet Topology

Initial topology:

```text
kafka-1
kafka-2
kafka-3
spark-master
spark-worker-1
analytics-node
```

Suggested variables:

```hcl
region = "sgp1"

droplet_image = "ubuntu-24-04-x64"

kafka_size        = "s-2vcpu-4gb"
spark_master_size = "s-2vcpu-4gb"
spark_worker_size = "s-4vcpu-8gb"
analytics_size    = "s-4vcpu-8gb"
```

The exact size strings must be validated against DigitalOcean availability in `sgp1`.

## VPC

One VPC for the lab:

```text
Name   : wikimedia-streaming-vpc
Region : sgp1
```

All droplets should be attached to the same VPC so services communicate through private IPs.

## SSH Key

Terraform should reference an existing SSH public key or create/register one.

Recommended:

```text
Use a dedicated SSH key for this project.
Do not reuse sensitive personal keys if avoidable.
```

Example variable:

```hcl
ssh_public_key_path = "~/.ssh/wikimedia_streaming_lab.pub"
```

## Firewall Rules

### Inbound Rules

Public inbound:

```text
22/tcp    from trusted IP only
80/tcp    from anywhere or Cloudflare IPs
443/tcp   from anywhere or Cloudflare IPs
```

Temporary development inbound:

```text
3000/tcp  Grafana, only from trusted IP
8501/tcp  Streamlit, only from trusted IP
```

Internal-only inbound from VPC:

```text
9092/tcp  Kafka
7077/tcp  Spark master
8080/tcp  Spark UI
8081/tcp  Spark worker UI
8123/tcp  ClickHouse HTTP
9000/tcp  ClickHouse native
9090/tcp  Prometheus, if added
9100/tcp  Node exporter, if added
```

### Outbound Rules

Allow outbound:

```text
all tcp
all udp
icmp
```

This is needed for package installation, Docker image pulls, and Wikimedia EventStreams access.

## Cloud-Init

Cloud-init should perform only base setup.

Base setup:

```text
update apt packages
install basic utilities
install Docker
install Docker Compose plugin
install Java 17
install Python 3
create project directory
create non-root deploy user, optional
enable firewall tooling, optional
```

Avoid putting complex application deployment logic in Terraform. Terraform should provision infrastructure, not become the application deployment engine.

## Recommended Provisioning Split

```text
Terraform:
- cloud resources
- VPC
- firewall
- droplets
- SSH keys
- outputs

Ansible or shell scripts:
- Docker installation validation
- service configuration
- Kafka deployment
- Spark deployment
- ClickHouse deployment
- Grafana/Streamlit deployment
```

This separation keeps Terraform clean.

## Outputs

Terraform should output:

```text
kafka_private_ips
spark_master_private_ip
spark_worker_private_ips
analytics_private_ip
analytics_public_ip
grafana_url
streamlit_url
ssh_commands
```

Example:

```text
ssh root@<analytics_public_ip>
ssh root@<kafka_public_ip>
```

If only analytics node has public access, use it as a bastion.

## Domain Integration

Cloudflare-managed domain:

```text
faridwajdi.web.id
```

Planned records:

```text
grafana.faridwajdi.web.id  A  <analytics-node-public-ip>
stream.faridwajdi.web.id   A  <analytics-node-public-ip>
```

Terraform can manage Cloudflare DNS later, but initial version may keep DNS manual.

Future Terraform extension:

```text
Cloudflare provider
DNS records
TLS automation
```

## Terraform Workflow

Initialize:

```bash
cd infra/terraform
terraform init
```

Plan:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

Inspect output:

```bash
terraform output
```

Destroy:

```bash
terraform destroy
```

## Safety Rules

Before applying:

```text
Confirm selected region is sgp1
Confirm droplet sizes
Confirm SSH key is correct
Confirm trusted IP is correct
Confirm no expensive add-ons are enabled
Confirm backups are disabled unless intentionally needed
```

Before stopping work:

```text
Run terraform destroy if the lab is not needed
Verify all droplets are gone
Verify unattached volumes are gone
Verify snapshots are not created unintentionally
Check DigitalOcean billing/credits page
```

## State Management

Initial approach:

```text
local Terraform state
```

Do not commit:

```text
terraform.tfstate
terraform.tfstate.backup
.terraform/
terraform.tfvars
```

Commit:

```text
*.tf
terraform.tfvars.example
cloud-init templates
documentation
```

Future approach:

```text
remote state backend
```

For this student lab, local state is acceptable if handled carefully.

## Suggested .gitignore

```gitignore
# Terraform
.terraform/
*.tfstate
*.tfstate.*
terraform.tfvars
crash.log
crash.*.log

# SSH / secrets
*.pem
*.key
.env
```

Note: `.terraform.lock.hcl` may be committed in production-style Terraform projects to lock provider versions. For learning projects, either approach is acceptable, but be consistent.

## Implementation Milestones

```text
1. Create Terraform skeleton
2. Create provider and variables
3. Create VPC
4. Create SSH key integration
5. Create firewall
6. Create droplets
7. Output inventory
8. Validate SSH and private networking
9. Add setup scripts
10. Deploy services
11. Destroy and recreate from scratch
```

A successful Terraform phase means the whole cloud topology can be created and destroyed reliably.
