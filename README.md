# 🛡️ SOC Home Lab: Deploying Wazuh SIEM & Detecting Attacks on Linux

A hands-on cybersecurity project focused on building a Security Operations Center (SOC) Home Lab using **Wazuh SIEM** deployed via **Docker**, integrated with an Ubuntu Linux host agent for real-time log monitoring and incident investigation.

## 🎯 Project Objective
Deploy a fully functional SIEM solution for centralized log collection, simulate real-world attack scenarios against a Linux host, and practice Tier-1 SOC alert triage mapped to the **MITRE ATT&CK** framework.

## 🏗️ Lab Architecture
* **SIEM Server (Docker Compose):**
  * `wazuh.manager` — Core engine for log decoding, rule matching, and threat analysis.
  * `wazuh.indexer` — OpenSearch-based search engine and log storage.
  * `wazuh.dashboard` — Web interface for alert visualization and threat hunting.
* **Endpoint (Monitored Host):** Ubuntu Linux running `wazuh-agent` (collecting system logs via `journald` / `auth.log`).
* **Transport Security:** Configured internal SSL/TLS certificates to encrypt communication between SIEM components.

## 🔍 Attack Simulations & Detection Results

### 1. Unauthorized Privilege Escalation Attempt (`sudo` Brute-Force)
* **Simulation:** Executed 3 consecutive failed `sudo` authentication attempts following a legitimate administrative session.
* **SIEM Detection:** Triggered **Rule ID `5404`** (*Three failed attempts to run sudo*) with a high severity score (**Level 10**).

### 2. Network SSH Brute-Force Attack (MITRE ATT&CK T1110)
* **Simulation:** Simulated multiple failed SSH login attempts targeting a non-existent `admin` user from an external IP address (`185.220.101.42`).
* **SIEM Detection:**
  * Detected a sequence of **Rule ID `5710`** alerts (*sshd: Attempt to login using a non-existent user*).
  * Automatically enriched events with GeoIP intelligence (`Germany`) and extracted Indicators of Compromise (`srcip: 185.220.101.42`, `srcuser: admin`).

## 📸 Investigation Results (Wazuh Dashboard)

### Security Events Log (`Threat Hunting -> Events`)
![Wazuh Security Events](events-list.png)

### Alert Triage & Forensic Details (`Document Details`)
![Wazuh Alert Details](alert-details.png)

## 🛠️ Tech Stack
`Wazuh SIEM` • `Docker & Docker Compose` • `Linux (Ubuntu)` • `MITRE ATT&CK` • `Log Analysis (journald / SSH)` • `Network Security`
