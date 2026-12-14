# Splunk SIEM Detection Engineering & SOC Monitoring Lab

![Platform](https://img.shields.io/badge/SIEM-Splunk%20Enterprise-green)
![OS](https://img.shields.io/badge/Environment-Windows%20VM-blue)
![Scripting](https://img.shields.io/badge/Automation-PowerShell-5391FE)
![Focus](https://img.shields.io/badge/Domain-SOC%20%26%20Detection%20Engineering-red)

## Overview
This repository documents an end-to-end Security Operations Center (SOC) lab built with **Splunk Enterprise** on a Windows virtual machine. The project demonstrates structured log ingestion, Search Processing Language (SPL) threat hunting, **Dashboard Studio** visualization, and scheduled brute-force alert engineering validated against simulated credential-attack telemetry.

## Repository Structure

```text
splunk-soc-monitoring-lab/
├── README.md                       # Lab documentation, SPL queries, and walkthrough
├── data/
│   └── soc_auth_logs.json          # Sample Windows-style JSON authentication logs
├── scripts/
│   └── generate_failed_logins.ps1  # PowerShell script to generate live UTC failed login bursts
└── screenshots/
    ├── dashboard_studio_view.png   # Placeholder for 2-panel Dashboard Studio screenshot
    └── triggered_alerts.png        # Placeholder for Triggered Alerts verification screenshot
```

---

## Architecture & Lab Setup
* **Virtualization & Host:** Windows VM running on Oracle VirtualBox
* **SIEM Engine:** Splunk Enterprise (Web UI, Search & Reporting, Dashboard Studio)
* **Custom Index:** `idx_soc_lab`
* **Source Type:** `_json` (automatic key-value extraction for `timestamp`, `host`, `event_id`, `status`, `user`, `src_ip`, `auth_method`, `reason`)

---

## Step-by-Step Implementation

### 1. Create Index & Ingest Sample Logs
1. In Splunk Web, navigate to **Settings > Indexes > New Index** and create `idx_soc_lab`.
2. Navigate to **Settings > Add Data > Upload** and upload `data/soc_auth_logs.json`.
3. Confirm the source type is set to `_json` and assign the destination index to `idx_soc_lab`.

### 2. Threat Hunting & SPL Queries
Run the following SPL queries in **Search & Reporting** (using historical time presets such as **All time** or **Last 15 minutes**):

* **Basic Failed Authentication Filter:**
  ```spl
  index="idx_soc_lab" source="*soc_auth_logs.json*" | search failed
  ```

* **Aggregate Failed Logins by Source IP & Target Account (Table Visualization):**
  ```spl
  index="idx_soc_lab" status="failed"
  | stats count AS failed_logins by src_ip, user
  | sort - failed_logins
  ```

* **Time-Series Brute-Force Trend (Column/Line Chart Visualization):**
  ```spl
  index="idx_soc_lab" status="failed"
  | timechart span=1m count AS failed_attempts by src_ip
  ```

### 3. Build the Two-Panel SOC Dashboard (Dashboard Studio)
1. Navigate to **Dashboards > Create New Dashboard**, choose **Dashboard Studio**, and select **Grid** layout.
2. Name the dashboard `SOC Authentication Monitoring`.
3. Add two panels from **Search & Reporting** (or directly via the Dashboard Studio editor):
   * **Panel 1 — Failed Logins by Source IP & User:** Statistics Table powered by the `stats count` aggregation query.
   * **Panel 2 — Failed Login Trend Over Time:** Column/Line Chart powered by the `timechart` query.

> **Dashboard Preview:**  
> *(Add your screenshot at `screenshots/dashboard_studio_view.png`)*  
> `![SOC Authentication Monitoring Dashboard](screenshots/dashboard_studio_view.png)`

### 4. Configure & Trigger the Brute-Force Detection Alert
* **Alert Name:** `Brute Force - More Than 5 Failed Logins in 10m`
* **Detection Query:**
  ```spl
  index="idx_soc_lab" status="failed"
  | stats count AS failed_count by src_ip
  | where failed_count > 5
  ```
* **Schedule:** `Run on Cron Schedule` (`* * * * *` — runs every minute)
* **Time Window:** `Earliest: -10m` | `Latest: now`
* **Trigger Condition:** `Number of Results is greater than 0`
* **Trigger Action:** `Add to Triggered Alerts`

#### Simulating Live Attack Traffic
Run `scripts/generate_failed_logins.ps1` from PowerShell to generate a fresh batch of UTC-stamped failed login events (`event_id=4625`) from `192.168.10.45`, upload the generated file into `idx_soc_lab`, and verify the alert fires under **Activity > Triggered Alerts**.

> **Alert Verification:**  
> *(Add your screenshot at `screenshots/triggered_alerts.png`)*  
> `![Triggered Brute Force Alert](screenshots/triggered_alerts.png)`

---

## Key Troubleshooting Takeaways
* **Real-Time vs. Historical Search Context:** URLs containing `earliest=rt` force Splunk into real-time streaming mode and hide historical time presets; resetting `earliest=0` restores standard historical search capabilities.
* **Upload Deduplication:** Splunk tracks previously uploaded filenames to avoid re-indexing identical files; rotating output filenames (e.g., `soc_auth_logs_batch2.json`) ensures clean ingestion during iterative alert tests.
* **Sub-Hourly Scheduling:** Standard dropdown intervals start at 1 hour; using a custom cron expression (`* * * * *`) enables 1-minute detection cadence in lab environments.