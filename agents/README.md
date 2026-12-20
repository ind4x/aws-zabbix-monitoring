# Zabbix Monitoring Agents

Configuration files and setup tooling for connecting target Linux and Windows AWS EC2 instances to the central Zabbix 6.4 server.

## Directory Layout

- [`linux/install_agent.sh`](linux/install_agent.sh): Bash script that adds the Zabbix 6.4 repository for Ubuntu 22.04, installs `zabbix-agent`, and enables the service.
- [`linux/zabbix_agentd.conf`](linux/zabbix_agentd.conf): Agent configuration excerpt for Ubuntu (`Hostname=Client-Linux`, port `10050`).
- [`windows/zabbix_agentd.conf`](windows/zabbix_agentd.conf): Agent configuration excerpt for Windows Server 2022 (`Hostname=Client-Windows`, port `10050`).

## Linux Setup (Ubuntu 22.04)

Copy the installation script to the target EC2 instance and run it with root privileges:

```bash
scp -i /path/to/your/aws-key.pem linux/install_agent.sh ubuntu@<TARGET_EC2_PUBLIC_IP>:/home/ubuntu/
ssh -i /path/to/your/aws-key.pem ubuntu@<TARGET_EC2_PUBLIC_IP>
chmod +x install_agent.sh
sudo ./install_agent.sh
```

Update `/etc/zabbix/zabbix_agentd.conf` (or copy the settings from [`linux/zabbix_agentd.conf`](linux/zabbix_agentd.conf)) to match your Zabbix server's private IP and host name:

```ini
Server=<ZABBIX_SERVER_PRIVATE_IP>
ServerActive=<ZABBIX_SERVER_PRIVATE_IP>
Hostname=Client-Linux
ListenPort=10050
```

Restart the service after editing:

```bash
sudo systemctl restart zabbix-agent
```

## Windows Setup (Windows Server 2022)

1. Install the Zabbix Agent on the target Windows Server instance.
2. Apply the parameters from [`windows/zabbix_agentd.conf`](windows/zabbix_agentd.conf) (`Server`, `ServerActive`, `Hostname=Client-Windows`, `ListenPort=10050`) to your agent configuration file, updating the IP to your Zabbix server's private address.
3. Ensure inbound TCP port `10050` is allowed in Windows Firewall and the AWS Security Group, then restart the Zabbix Agent service.

## Verification

If the server cannot poll an agent:

- **AWS Security Group**: Confirm inbound TCP port `10050` is allowed from the Zabbix server.
- **Linux service**: `systemctl status zabbix-agent`
- **Windows service**: `Get-Service 'Zabbix Agent'`
