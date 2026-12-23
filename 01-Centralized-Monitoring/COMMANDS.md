Essential Project Commands

This document contains the essential commands used during the implementation of the centralized monitoring and intrusion detection platform.

Environment: Ubuntu 24.04

---

1. System Preparation

Update the Ubuntu system:

sudo apt update && sudo apt upgrade -y

Install the required dependencies:

sudo apt install -y apt-transport-https ca-certificates curl software-properties-common

---

2. Docker Installation & Verification

Download and execute the Docker installation script:

curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

Add the current user to the Docker group:

sudo usermod -aG docker $USER
su - $USER

Verify Docker installation:

docker --version
docker compose version
docker run hello-world

---

3. Project Deployment with Docker Compose

Create and access the project directory:

mkdir -p ~/monitoring-project
cd ~/monitoring-project

Edit the main configuration files:

nano docker-compose.yml
nano prometheus.yml

Start the monitoring services:

docker compose up -d

Check running containers:

docker ps

Stop and recreate the containers after configuration changes:

docker compose down
docker compose up -d

---

4. Prometheus & Node Exporter

Edit the Prometheus configuration:

nano prometheus.yml

Restart Prometheus after modifying its configuration:

docker compose restart prometheus

Verify that the monitoring containers are running:

docker ps

Important Prometheus Queries

Check service availability:

up

Monitor CPU activity:

node_cpu_seconds_total

Calculate CPU usage:

100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

Calculate RAM usage:

100 * (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes))

Calculate disk usage:

100 - ((node_filesystem_avail_bytes{fstype="ext4"} / node_filesystem_size_bytes{fstype="ext4"}) * 100)

---

5. Grafana

Access the Grafana web interface:

http://localhost:3000

Prometheus data source URL configured in Grafana:

http://prometheus:9090

Loki data source URL used in the project:

http://172.17.0.1:3100

Grafana was used to configure data sources, execute PromQL queries, and create monitoring dashboards.

---

6. Wazuh SIEM Deployment

Clone the official Wazuh Docker repository:

git clone https://github.com/wazuh/wazuh-docker.git -b v4.14.3

Access the single-node deployment directory:

cd wazuh-docker/single-node

Generate the TLS certificates:

docker compose -f generate-indexer-certs.yml run --rm generator

Start Wazuh services:

docker compose up -d

Verify Wazuh containers:

docker compose ps

Access the Wazuh web interface:

https://localhost

---

7. Loki & Promtail

Return to the monitoring project directory:

cd ~/monitoring-project

Edit the Docker Compose configuration:

nano docker-compose.yml

Start the services:

docker compose up -d

Verify Loki and Promtail containers:

docker ps

---

8. Suricata Installation & Configuration

Add the official Suricata repository:

sudo add-apt-repository ppa:oisf/suricata-stable -y

Update package lists and install Suricata:

sudo apt update
sudo apt install suricata -y

Check the installed version:

suricata --version

Identify the active network interface:

ip a | grep -E "^[0-9]+:"

Stop Suricata before modifying its configuration:

sudo systemctl stop suricata

Edit the configuration file:

sudo nano /etc/suricata/suricata.yaml

Edit local detection rules:

sudo nano /etc/suricata/rules/local.rules

Update official detection rules:

sudo suricata-update

Validate the configuration:

sudo suricata -T -c /etc/suricata/suricata.yaml -v

Start and enable Suricata:

sudo systemctl daemon-reload
sudo systemctl start suricata
sudo systemctl enable suricata

Check Suricata service status:

sudo systemctl status suricata

Verify the EVE JSON log file:

sudo ls -la /var/log/suricata/eve.json

---

9. Promtail & Suricata Log Collection

Create the Promtail configuration directory:

mkdir -p ~/monitoring-project/promtail-config

Create the Suricata-specific Promtail configuration:

nano ~/monitoring-project/promtail-config/promtail-suricata.yaml

Update the Docker Compose configuration:

nano docker-compose.yml

Restart the containers:

docker compose up -d

Check Promtail and Loki containers:

docker ps | grep -E "promtail|loki"

Inspect recent Promtail logs:

docker logs promtail --tail 20

---

10. Network Testing & Alert Verification

Install Nmap:

sudo apt install nmap -y

Perform a SYN scan against the local laboratory machine:

sudo nmap -sS localhost

Install jq for JSON log analysis:

sudo apt install jq -y

Monitor Suricata alerts in real time:

sudo tail -f /var/log/suricata/eve.json | jq 'select(.event_type=="alert")'

The generated alerts can then be explored through Loki and visualized in Grafana.

---

11. Important Configuration Files

File| Purpose
"docker-compose.yml"| Container deployment and service configuration
"prometheus.yml"| Prometheus scraping configuration
"/etc/suricata/suricata.yaml"| Suricata network and logging configuration
"/etc/suricata/rules/local.rules"| Custom detection rules
"promtail-suricata.yaml"| Suricata log collection and processing
"/var/log/suricata/eve.json"| Structured Suricata security events

---

Note: Commands and configuration paths are documented according to the project report. Replace service names or paths only when your local configuration differs.

---

Screenshots

Screenshots illustrating the execution of selected commands and their corresponding outputs are available in the "screenshots/" directory.

These images provide visual evidence of the commands and configuration steps documented in this file.
