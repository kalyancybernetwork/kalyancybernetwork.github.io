# Palo Alto Networks PA-440 Active/Passive HA Firmware Upgrade Guide (Zero-Outage Method)

* **Author:** Kalyan (`kalyancybernetworks`)
* **Target Platform:** Palo Alto Networks PA-440 (Active/Passive High Availability Pair)
* **Upgrade Scenario:** Same-Series Maintenance Patch (e.g., PAN-OS `11.1.16-h2` -> `11.1.16-h8`)
* **Expected Impact:** Minimal (~2–5 second failover blip during controlled HA switchover)

---

## 1. Overview & Architecture Concepts

Upgrading an Active/Passive High Availability (HA) firewall pair allows network engineers to apply critical stability patches without taking the site offline.

### Why Upgrade the Passive Firewall First?
* **Zero-Risk Validation:** Upgrading the Passive peer first lets you verify that the new PAN-OS image installs cleanly, boots properly, and synchronizes configuration before any live production traffic hits it.
* **Controlled Failover:** Once the Passive unit is running the target firmware, you manually suspend the Active unit so traffic fails over cleanly in ~1–3 seconds (via session sync and Gratuitous ARP) rather than waiting for an abrupt reboot drop.
* **Clean Rollback:** If an issue arises on the Passive unit during installation, production traffic remains completely unaffected on the Active unit.

### Direct Maintenance Patch vs. Major Release Jump
* **Direct Patch (Same Series, e.g., `11.1.16-h2` -> `11.1.16-h8`):** Hotfixes in PAN-OS are cumulative. Moving within the same `11.1` series requires no intermediate base image and only **1 reboot per firewall**.
* **Major Release Jump (e.g., `11.1` -> `11.2` or `12.1`):** Requires downloading and installing intermediate base images (`11.2.0`, `12.1.0`), resulting in **2–3 reboots per firewall** and a much longer maintenance window.

---

## 2. Lab / Reference Topology (Sanitized)

| Role | Hostname | Management IP | Initial HA State |
| :--- | :--- | :--- | :--- |
| **Primary Firewall** | `PA-440-HA1` | `192.168.10.11` | Active |
| **Secondary Firewall** | `PA-440-HA2` | `192.168.10.12` | Passive |

---

## 3. Phase 1: Pre-Change Health Check & Backups

### Step 1: Verify HA Health & Sync Status
1. Log in to the Active firewall (`PA-440-HA1` – `192.168.10.11`).
2. Navigate to **Dashboard > High Availability** and confirm:
   * **Local (HA1):** Active | **Peer (HA2):** Passive
   * **Running Config:** Synchronized (Green)
   * **HA1 / HA2 / Heartbeat Backup Links:** All Up (Green)

### Step 2: Export Full Backups on Both Firewalls
Perform these steps on **both** `PA-440-HA1` and `PA-440-HA2`:

1. Navigate to **Device > Setup > Operations > Configuration Management**.
2. Click **Export device state** and save the `.tgz` bundle externally.
   * *Why:* Unlike a standard XML config, Device State includes your running configuration plus certificates, keys, and local authentication data required for full disaster recovery.
3. Click **Save named configuration snapshot** (e.g., `pre-upgrade-11.1.16-h8.xml`) to store a quick-restore point on the firewall's local flash, and click **Export named configuration snapshot** to save a copy locally on your PC.

### Step 3: Verify Master Key Status
1. Navigate to **Device > Master Key and Diagnostics**.
2. If using the default Master Key (*Auto Renew With Same Master Key: Disabled*), leave it untouched. Do not generate a new Master Key right before an upgrade unless required by policy.

---

## 4. Phase 2: Prepare PAN-OS Image & Disable HA Preemption

### Step 1: Disable Preemptive Election Temporarily
1. On `PA-440-HA1`, navigate to **Device > High Availability > Election Settings**.
2. Check the **Preemptive** checkbox:
   * **If Enabled:** Uncheck **Preemptive**, click **OK**, and click **Commit** (this syncs automatically to `HA2`).
   * **If Already Disabled:** Leave it unchecked—no commit is needed.
   * *Why:* If Preemptive is enabled, a rebooted primary firewall will immediately force traffic back to itself before you have verified its interfaces, routes, and VPN tunnels.

### Step 2: Refresh Software Catalog & Download Target Image
1. On both `PA-440-HA1` and `PA-440-HA2`, navigate to **Device > Software**.
2. Click **Check Now** at the bottom-left to pull the latest PAN-OS catalog from Palo Alto's update server.
   * *Note:* Older hotfixes (e.g., `-h4`) are periodically superseded by newer cumulative Preferred hotfixes (e.g., `-h8`). Always select the latest Preferred release within your target train.
3. Confirm **Applications and Threats** and **Antivirus** dynamic updates match on both units (**Device > Dynamic Updates**).
4. Click **Download** next to `11.1.16-h8` on both firewalls *(downloading does not impact traffic)*.

---

## 5. Phase 3: Upgrade Passive Firewall (`PA-440-HA2`) First

1. Log in to the Passive firewall (`PA-440-HA2` – `192.168.10.12`).
2. Confirm on **Dashboard > High Availability** that Local is **Passive**.
3. Navigate to **Device > Software**, locate `11.1.16-h8`, and click **Install**.
4. When prompted to reboot `PA-440-HA2` upon installation completion, click **Yes**.
5. Wait **5–7 minutes** for `PA-440-HA2` to reboot and come back online.
   * *Traffic Check:* During this entire reboot, `PA-440-HA1` continues forwarding all production traffic with zero interruption.
6. Log back into `PA-440-HA2` and verify on **Dashboard > High Availability**:
   * **Local (HA2):** Passive (Green)
   * **Software Version:** `11.1.16-h8` *(Note: PAN-OS Version will temporarily show Mismatch until HA1 is upgraded—this is expected).*
   * **Running Config:** Synchronized (Green)

---

## 6. Phase 4: Controlled Failover & Upgrade Primary Firewall (`PA-440-HA1`)

### Step 1: Gracefully Suspend `PA-440-HA1`
1. Log in to the Active firewall (`PA-440-HA1` – `192.168.10.11`).
2. Navigate to **Device > High Availability > Operational Commands**.
3. Click **Suspend local device for high availability** -> **OK**.
   * *Why:* Manually suspending `HA1` hands off active sessions and triggers Gratuitous ARP updates in ~1–2 seconds before the OS shuts down.

### Step 2: Verify Production Traffic on `PA-440-HA2`
1. Switch to `PA-440-HA2` (`192.168.10.12`) and confirm **Local (HA2)** is now **Active**.
2. Verify that WAN interfaces (**Network > Interfaces**), static/dynamic routes (**Network > Virtual Routers > More Runtime Stats**), IPSec VPN tunnels (**Network > IPSec Tunnels**), and outbound internet access are passing traffic cleanly on `11.1.16-h8`.

### Step 3: Install & Reboot `PA-440-HA1`
1. Return to `PA-440-HA1` (`192.168.10.11`) and navigate to **Device > Software**.
2. Click **Install** next to `11.1.16-h8`, and click **Yes** when prompted to reboot.
3. Wait **5–7 minutes** for `PA-440-HA1` to reboot and come back online.

---

## 7. Phase 5: Restore Functional State & Post-Upgrade Verification

1. Log in to `PA-440-HA1` (`192.168.10.11`), navigate to **Device > High Availability > Operational Commands**, and click **Make local device functional** -> **OK**.
2. `PA-440-HA1` rejoins the pair as **Passive**, while `PA-440-HA2` remains **Active**.
3. *(Optional – Fail Back to HA1 as Active)*: If standard operations require `HA1` to hold the Active role:
   * On `PA-440-HA2`, click **Suspend local device for high availability** -> **OK**.
   * Wait **~5 seconds** for `PA-440-HA1` to transition to Active, then click **Make local device functional** -> **OK** on `PA-440-HA2`.
4. *(If Applicable)* Re-enable **Preemptive** under **Device > High Availability > Election Settings** if it was enabled prior to the maintenance window, and click **Commit**.

### Final Verification Checklist (Dashboard > High Availability)
* Both firewalls show **Software Version:** `11.1.16-h8`
* **PAN-OS Version:** Match (Green)
* **Running Config:** Synchronized (Green)
* **HA1 / HA2 / Heartbeat Links:** All Up (Green)
* All WAN interfaces, IPSec tunnels, and end-user applications verified healthy.

---

## 8. Rollback Procedure

If an issue occurs during or after the upgrade:

* **Failure during `HA2` upgrade:** `HA1` remains active on `11.1.16-h2` with zero user impact. Re-install `11.1.16-h2` on `HA2` via **Device > Software** and reboot.
* **Failure after failing over to `HA2`:** Click **Make local device functional** on `HA1`, then click **Suspend local device for high availability** on `HA2` to fail traffic back to `HA1` on `11.1.16-h2`. Downgrade `HA2` to `11.1.16-h2` and reboot.
* **Config Restore (if needed):** Load the pre-change snapshot via **Device > Setup > Operations > Load named configuration snapshot**, commit, and verify **Running Config: Synchronized**.

<div align="center" style="margin-top: 40px; opacity: 0.75; font-size: 0.85rem;">
  <strong>Kalyan Cyber Networks</strong>
</div>
