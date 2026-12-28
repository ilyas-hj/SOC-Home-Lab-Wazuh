# SOC Home Lab — Wazuh

A Wazuh-based **SOC Home Lab** (`v4.14.11`, single-node Docker deployment) for centralized security monitoring, Windows endpoint telemetry with Sysmon, custom detection engineering, and alert investigation.

> **Why only custom files are tracked:** Rather than vendoring the entire upstream [`wazuh/wazuh-docker`](https://github.com/wazuh/wazuh-docker) repository and risking accidental commits of generated TLS private keys, this repository stores only the custom configurations, detection rules, and setup instructions needed to reproduce the lab.

---

## Repository Structure

```text
SOC-Home-Lab-Wazuh/
├── .gitignore
├── README.md
├── config/
│   └── single-node/
│       ├── docker-compose.yml     # Hardened single-node stack (loopback-only ports)
│       └── wazuh_manager.conf     # Manager config tuned for home lab resources
└── custom-rules/
    └── soc_lab_rules.xml          # Custom Sysmon / PowerShell detection rules
```

---

## Custom Configurations

### 1. Hardened Docker Compose (`config/single-node/docker-compose.yml`)
Changes relative to upstream `wazuh/wazuh-docker` **`v4.14.11`**:
- Bound exposed host ports exclusively to loopback (`127.0.0.1`):
  - Manager agent communication: `127.0.0.1:1514:1514`
  - Manager agent enrollment: `127.0.0.1:1515:1515`
  - Indexer API: `127.0.0.1:9200:9200`
  - Dashboard UI: `127.0.0.1:443:5601`
- Removed unused host port mappings for `514/udp` (syslog) and `55000` (API).

### 2. Wazuh Manager Config (`config/single-node/wazuh_manager.conf`)
Changes relative to upstream `wazuh/wazuh-docker` **`v4.14.11`**:
- Disabled `<vulnerability-detection>` (`<enabled>no</enabled>`) to reduce memory and disk overhead on a local home lab.

---

## Custom Detection Rules

Defined in [`custom-rules/soc_lab_rules.xml`](custom-rules/soc_lab_rules.xml):

| Rule ID | Level | Parent SID | MITRE ATT&CK | Description |
| ------- | ----- | ---------- | ------------ | ----------- |
| `100100` | `10` | `61603` (Sysmon Event 1) | `T1059.001` | Detects `powershell.exe` / `pwsh.exe` launched with `-EncodedCommand`, `-ExecutionPolicy Bypass`, or `-WindowStyle Hidden`. |

---

## Setup Instructions

### Prerequisites
- Docker & Docker Compose
- Git
- Windows endpoint running the Wazuh agent and Sysmon (for rule `100100`)

### 1. Clone this repository and upstream `wazuh-docker`
```powershell
git clone https://github.com/ilyas-hj/SOC-Home-Lab-Wazuh.git
cd SOC-Home-Lab-Wazuh

git clone https://github.com/wazuh/wazuh-docker.git -b v4.14.11 --depth 1
```

### 2. Generate self-signed SSL certificates
```powershell
cd wazuh-docker/single-node
docker compose -f generate-indexer-certs.yml run --rm generator
cd ../..
```

> Never commit generated `*.pem` or `*.key` files. They are excluded by `.gitignore`.

### 3. Apply the lab configurations
```powershell
Copy-Item config/single-node/docker-compose.yml wazuh-docker/single-node/docker-compose.yml -Force
Copy-Item config/single-node/wazuh_manager.conf wazuh-docker/single-node/config/wazuh_cluster/wazuh_manager.conf -Force
```

### 4. Start the Wazuh stack
```powershell
cd wazuh-docker/single-node
docker compose up -d
```

Access the dashboard at `https://127.0.0.1`.

### 5. Deploy custom detection rules
Copy `custom-rules/soc_lab_rules.xml` into the running manager container (or mount it directly as a volume under `/var/ossec/etc/rules/`), validate the syntax, and restart the manager:

```powershell
docker cp ../../custom-rules/soc_lab_rules.xml single-node-wazuh.manager-1:/var/ossec/etc/rules/soc_lab_rules.xml
docker exec single-node-wazuh.manager-1 chown wazuh:wazuh /var/ossec/etc/rules/soc_lab_rules.xml
docker exec single-node-wazuh.manager-1 /var/ossec/bin/wazuh-analysisd -t
docker restart single-node-wazuh.manager-1
```

*(Adjust the container name if your Compose project directory has a different name.)*

---

## Security Notes
- **Change default credentials:** `config/single-node/docker-compose.yml` retains Wazuh's stock demo credentials (`INDEXER_PASSWORD`, `DASHBOARD_PASSWORD`, `API_PASSWORD`). Replace them (and update `internal_users.yml` accordingly) before exposing any service beyond `127.0.0.1`.
- **Keep private keys local:** All TLS certificates and private keys under `wazuh-docker/single-node/config/wazuh_indexer_ssl_certs/` are ignored by `.gitignore`.
