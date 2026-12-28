# SOC Home Lab — Wazuh

A Wazuh-based **SOC Home Lab** (`v4.14.11`, single-node Docker deployment) for centralized security monitoring, Windows endpoint telemetry with Sysmon, custom detection engineering, and alert investigation.

> **Why only custom files are tracked:** Rather than vendoring the entire upstream [`wazuh/wazuh-docker`](https://github.com/wazuh/wazuh-docker) repository and risking accidental commits of generated TLS private keys, this repository stores only the custom configurations, detection rules, and setup instructions needed to reproduce the lab.

---

## Repository Structure

```text
SOC-Home-Lab-Wazuh/
├── .env.example                   # Template for WAZUH_BIND_IP (copy to wazuh-docker/single-node/.env)
├── .gitignore
├── README.md
├── agents/
│   └── linux/
│       ├── agent.conf             # Linux agent config (journald, audit.log, FIM)
│       └── audit.rules            # auditd rules logging root commands (key: audit-wazuh-c)
├── config/
│   └── single-node/
│       ├── docker-compose.yml     # Hardened single-node stack (configurable bind IP for 1514/1515)
│       └── wazuh_manager.conf     # Manager config tuned for home lab resources (enrollment password on)
└── custom-rules/
    ├── linux_rules.xml            # Custom Linux detection rules (IDs 100200-100203)
    └── soc_lab_rules.xml          # Custom Sysmon / PowerShell detection rules
```

---

## Custom Configurations

### 1. Hardened Docker Compose (`config/single-node/docker-compose.yml`)
Changes relative to upstream `wazuh/wazuh-docker` **`v4.14.11`**:
- Bound exposed host ports securely:
  - Manager agent communication: `${WAZUH_BIND_IP:-127.0.0.1}:1514:1514`
  - Manager agent enrollment: `${WAZUH_BIND_IP:-127.0.0.1}:1515:1515`
  - Indexer API: `127.0.0.1:9200:9200`
  - Dashboard UI: `127.0.0.1:443:5601`
- Removed unused host port mappings for `514/udp` (syslog) and `55000` (API).

### 2. Wazuh Manager Config (`config/single-node/wazuh_manager.conf`)
Changes relative to upstream `wazuh/wazuh-docker` **`v4.14.11`**:
- Disabled `<vulnerability-detection>` (`<enabled>no</enabled>`) to reduce memory and disk overhead on a local home lab.
- Enabled `<use_password>yes</use_password>` inside `<auth>` so agents must present the enrollment password in `/var/ossec/etc/authd.pass`.

---

## Custom Detection Rules

Defined in [`custom-rules/soc_lab_rules.xml`](custom-rules/soc_lab_rules.xml) and [`custom-rules/linux_rules.xml`](custom-rules/linux_rules.xml):

| Rule ID | Level | Parent SID | MITRE ATT&CK | Description |
| ------- | ----- | ---------- | ------------ | ----------- |
| `100100` | `10` | `61603` (Sysmon Event 1) | `T1059.001` | Detects `powershell.exe` / `pwsh.exe` launched with `-EncodedCommand`, `-ExecutionPolicy Bypass`, or `-WindowStyle Hidden`. |
| `100200` | `10` | `2947,2961` (usermod/gpasswd) | `T1098`, `T1548.003` | Detects a user added to the `sudo` group. |
| `100201` | `10` | `550,554` (FIM) | `T1098.004` | Detects SSH `authorized_keys` file created or modified. |
| `100202` | `8` | `550,554` (FIM) | `T1053.003` | Detects cron job file created or modified. |
| `100203` | `10` | `80792` (auditd `audit-wazuh-c`) | `T1059.004`, `T1105` | Detects possible `curl`/`wget` piped to a shell in auditd command events. |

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
Copy-Item .env.example wazuh-docker/single-node/.env
```

> **Where `.env` must go:** Place `.env` in `wazuh-docker/single-node/.env` (the same directory as `docker-compose.yml`). Leave `WAZUH_BIND_IP=127.0.0.1` for local-only testing, or set it to your host LAN IP (e.g. `192.168.1.10`) so remote agents can reach ports `1514` and `1515`. Once `WAZUH_BIND_IP` is set to a LAN IP, agents on the Docker host itself must also use that LAN IP (not `127.0.0.1`). Ports `9200` and `443` always remain on `127.0.0.1`.

### 4. Start the Wazuh stack
```powershell
cd wazuh-docker/single-node
docker compose up -d
```

Access the dashboard at `https://127.0.0.1`.

#### Enrollment password (`authd.pass`)
Because `<use_password>yes</use_password>` is enabled in `wazuh_manager.conf`, agents must supply the password stored in `/var/ossec/etc/authd.pass` inside the manager container.

To read the generated password:
```powershell
docker exec single-node-wazuh.manager-1 grep "Random password" /var/ossec/logs/ossec.log
```

To set or rotate the password, then restart (avoid `$` and quotes in `<STRONG_PASSWORD>`; never commit it):
```powershell
docker exec single-node-wazuh.manager-1 sh -c "umask 027; echo '<STRONG_PASSWORD>' > /var/ossec/etc/authd.pass; chown root:wazuh /var/ossec/etc/authd.pass"
docker restart single-node-wazuh.manager-1
```

### 5. Deploy custom detection rules
Copy `custom-rules/soc_lab_rules.xml` and `custom-rules/linux_rules.xml` into the running manager container (or mount them directly as a volume under `/var/ossec/etc/rules/`), validate the syntax, and restart the manager:

```powershell
docker cp ../../custom-rules/soc_lab_rules.xml single-node-wazuh.manager-1:/var/ossec/etc/rules/soc_lab_rules.xml
docker cp ../../custom-rules/linux_rules.xml single-node-wazuh.manager-1:/var/ossec/etc/rules/linux_rules.xml
docker exec single-node-wazuh.manager-1 chown wazuh:wazuh /var/ossec/etc/rules/soc_lab_rules.xml /var/ossec/etc/rules/linux_rules.xml
docker exec single-node-wazuh.manager-1 /var/ossec/bin/wazuh-analysisd -t
docker restart single-node-wazuh.manager-1
```

*(Adjust the container name if your Compose project directory has a different name.)*

### 6. Linux Agent Setup (pinned `4.14.11`)

#### Install the pinned Wazuh agent (Debian/Ubuntu example)
```bash
curl -sO https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.11-1_amd64.deb
sudo WAZUH_MANAGER='<MANAGER_IP>' WAZUH_REGISTRATION_PASSWORD='<STRONG_PASSWORD>' dpkg -i ./wazuh-agent_4.14.11-1_amd64.deb
sudo apt-mark hold wazuh-agent
```

#### Apply agent config and audit rules
1. On the Linux lab VM, install `auditd`, copy `agents/linux/audit.rules` to `/etc/audit/rules.d/wazuh.rules`, and reload `auditd`:
   ```bash
   sudo apt install -y auditd
   sudo cp agents/linux/audit.rules /etc/audit/rules.d/wazuh.rules
   sudo augenrules --load
   ```
2. Deploy `agents/linux/agent.conf` to the manager's shared group config and validate it:
   ```powershell
   docker cp ../../agents/linux/agent.conf single-node-wazuh.manager-1:/var/ossec/etc/shared/default/agent.conf
   docker exec single-node-wazuh.manager-1 chown wazuh:wazuh /var/ossec/etc/shared/default/agent.conf
   docker exec single-node-wazuh.manager-1 /var/ossec/bin/verify-agent-conf
   ```
3. Enable and start the agent:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now wazuh-agent
   ```

#### Verify enrollment & test rules
On the manager container:
```powershell
docker exec single-node-wazuh.manager-1 /var/ossec/bin/agent_control -l
docker exec single-node-wazuh.manager-1 /var/ossec/bin/wazuh-analysisd -t
docker exec -i single-node-wazuh.manager-1 /var/ossec/bin/wazuh-logtest
```

*(Note: verify `journald` vs `/var/log/auth.log` on your distro—if your Linux VM does not use `journald`, switch the first `<localfile>` in `agents/linux/agent.conf` to `<log_format>syslog</log_format>` and `<location>/var/log/auth.log</location>`.)*

---

## Security Notes
- **Change default credentials:** `config/single-node/docker-compose.yml` retains Wazuh's stock demo credentials (`INDEXER_PASSWORD`, `DASHBOARD_PASSWORD`, `API_PASSWORD`). Replace them (and update `internal_users.yml` accordingly) before exposing any service beyond `127.0.0.1`.
- **Keep private keys local:** All TLS certificates and private keys under `wazuh-docker/single-node/config/wazuh_indexer_ssl_certs/` are ignored by `.gitignore`.
