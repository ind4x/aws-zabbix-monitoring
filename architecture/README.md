# Cloud Architecture and Network Design

AWS infrastructure documentation for the centralized Zabbix monitoring deployment, covering the VPC layout, security group rules, and EC2 instance sizing.

## VPC Topology

All monitoring components run inside a single AWS Virtual Private Cloud:

- **VPC name**: `Fellah-Youssef-VPC-Projet-Zabbix`
- **CIDR block**: `10.0.0.0/16`
- **Subnet type**: Public (enables direct administrative access and package downloads during provisioning)
- **Region**: `us-east-1` (N. Virginia)

## Security Group Rules

Inbound traffic is filtered at the instance level:

| Protocol | Port | Source | Purpose |
| --- | --- | --- | --- |
| TCP | 80 / 443 | Any | Zabbix Web Interface (HTTP/HTTPS) |
| TCP | 10050 | VPC / Any | Zabbix Agent (passive checks) |
| TCP | 10051 | VPC / Any | Zabbix Server / Traps (active checks) |
| TCP | 22 | Admin IP | SSH access (Linux instances) |
| TCP | 3389 | Admin IP | RDP access (Windows instance) |

## EC2 Instances

| Role | Instance Type | OS / Workload |
| --- | --- | --- |
| Zabbix Server | `t2.medium` | Ubuntu hosting Docker and the Zabbix stack (Server, Web UI, MySQL) |
| Linux Client | `t3.micro` | Ubuntu 22.04 running `zabbix-agent` |
| Windows Client | `t3.medium` | Windows Server 2022 running the Zabbix Windows agent |

## Diagrams and Screenshots

- [`security-schema.png`](security-schema.png): Network and security group diagram.
- [`screenshots/aws_ec2_instances.png`](screenshots/aws_ec2_instances.png): Provisioned EC2 instances.
- [`screenshots/config_security_groups.png`](screenshots/config_security_groups.png): Security group configuration.
- [`screenshots/schema_vpc_topology.png.png`](screenshots/schema_vpc_topology.png.png): VPC topology view.
