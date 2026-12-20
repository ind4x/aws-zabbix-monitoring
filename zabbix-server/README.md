# Zabbix Server Stack (Docker)

Docker Compose configuration for running the central Zabbix 6.4 monitoring server, Apache web frontend, and MySQL 8.0 database on an AWS EC2 instance.

## Services

Defined in [`docker-compose.yml`](docker-compose.yml):

| Service | Image | Ports | Persistent Volume |
| --- | --- | --- | --- |
| `zabbix-db` | `mysql:8.0` | Internal | `./zbx_db_data:/var/lib/mysql` |
| `zabbix-server` | `zabbix/zabbix-server-mysql:ubuntu-6.4-latest` | `10051:10051` | `./zbx_snmptraps:/var/lib/zabbix/snmptraps` |
| `zabbix-web` | `zabbix/zabbix-web-apache-mysql:ubuntu-6.4-latest` | `80:8080`, `443:8443` | None |

## Environment Files

Service settings are separated into three environment files:

- [`.env_db_mysql`](.env_db_mysql): MySQL database name, user, and passwords.
- [`.env_srv`](.env_srv): Zabbix server tuning (`ZBX_CACHESIZE`, `ZBX_STARTPOLLERS`).
- [`.env_web`](.env_web): Web interface settings (`ZBX_SERVER_HOST`, `ZBX_SERVER_PORT`, `ZBX_SERVER_NAME`, `PHP_TZ`).

Update the placeholder passwords in `.env_db_mysql` before exposing the stack on a public instance.

## Deployment

Install Docker and Docker Compose on Ubuntu, then launch the stack from this directory:

```bash
sudo apt update && sudo apt install docker.io docker-compose -y
docker-compose up -d
```

Verify that all three containers are running:

```bash
docker ps
```

## Web Interface Access

- **URL**: `http://<AWS_PUBLIC_IP>:80`
- **Default login**: `Admin` / `zabbix`
