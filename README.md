# AWS Zabbix Monitoring Infrastructure

Centralized Zabbix 6.4 monitoring deployed on Amazon Web Services (AWS). A single Ubuntu EC2 host runs the Zabbix server, Apache web frontend, and MySQL 8.0 database in Docker Compose, collecting telemetry from Ubuntu Linux and Windows Server EC2 nodes inside a dedicated `10.0.0.0/16` VPC (`us-east-1`).

## Topology

```text
AWS VPC (10.0.0.0/16, us-east-1)
│
├── Monitoring Host (Ubuntu EC2, Docker Compose)
│     ├── zabbix-web     (zabbix/zabbix-web-apache-mysql:ubuntu-6.4-latest, :80 -> 8080, :443 -> 8443)
│     ├── zabbix-server  (zabbix/zabbix-server-mysql:ubuntu-6.4-latest, :10051)
│     └── zabbix-db      (mysql:8.0, volume ./zbx_db_data)
│               ^                    ^
│               │ TCP 10050 / 10051  │ TCP 10050 / 10051
│               │                    │
├── Linux Target (Ubuntu 22.04 EC2, zabbix-agent)
└── Windows Target (Windows Server EC2, zabbix-agent)
```

AWS Security Groups restrict agent traffic to TCP ports `10050` (server-to-agent passive checks) and `10051` (agent-to-server active checks), while exposing HTTP/HTTPS (`80`/`443`) for the web console.

## Repository Contents

| Directory | Contents |
| :--- | :--- |
| [zabbix-server/](zabbix-server/README.md) | `docker-compose.yml` and split environment files (`.env_db_mysql`, `.env_srv`, `.env_web`) |
| [agents/](agents/README.md) | `linux/install_agent.sh`, `linux/zabbix_agentd.conf`, and `windows/zabbix_agentd.conf` |
| [architecture/](architecture/README.md) | VPC topology diagram, security group matrix, and AWS console screenshots |
| [report/](report/README.md) | Final report ([PDF](report/Cloud_Monitoring_Report_Fellah_Youssef.pdf)) and LaTeX source (`report/sources/main.tex`) |

## Deploying the Stack

### 1. Start the Zabbix Server on EC2

Prerequisites: an Ubuntu EC2 instance with Docker and Docker Compose installed, and Security Group rules allowing ports `80`, `443`, and `10051`.

```bash
ssh -i key.pem ubuntu@<MONITORING_EC2_IP>
git clone git@github.com:ind4x/aws-zabbix-monitoring.git
cd aws-zabbix-monitoring/zabbix-server
docker compose up -d
docker ps
```

Review and update the credentials in `.env_db_mysql`, `.env_srv`, and `.env_web` before exposing the instance.

### 2. Enroll Target Nodes

**Ubuntu 22.04:** copy and run `agents/linux/install_agent.sh`, which installs the Zabbix 6.4 repository and `zabbix-agent` package and enables the `systemd` service:

```bash
chmod +x agents/linux/install_agent.sh
sudo ./agents/linux/install_agent.sh
```

Then update `/etc/zabbix/zabbix_agentd.conf` (using `agents/linux/zabbix_agentd.conf` as reference) with `Server=<ZABBIX_SERVER_IP>`, `ServerActive=<ZABBIX_SERVER_IP>`, and `Hostname=<NODE_NAME>`, and restart `zabbix-agent`.

**Windows Server:** install the Zabbix Agent MSI, apply `agents/windows/zabbix_agentd.conf` with the monitoring server's IP and host name, and allow inbound TCP port `10050` in the Windows firewall and AWS Security Group.

## Web Console Access

- **URL:** `http://<MONITORING_EC2_PUBLIC_IP>`
- **Default credentials:** `Admin` / `zabbix` (change immediately after first login)

## License

MIT. See [LICENSE](LICENSE).

## Author

Youssef Fellah ([ind4x](https://github.com/ind4x))

## Collaborators

This is a solo repository with no other collaborators. Issues and pull requests are welcome.
