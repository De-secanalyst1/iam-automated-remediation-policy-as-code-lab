# Lab 7: Automated IAM Privilege Remediation, AI Agent Governance & Policy-as-Code (PowerShell & JSON)

## Executive Summary
This project demonstrates an automated **Identity & Access Management (IAM) Remediation Engine and Policy-as-Code pipeline** built in **Windows PowerShell** and **JSON**. Expanding beyond passive log auditing, the workflow programmatically modifies identity states—disabling terminated/compromised accounts, revoking unauthorized standing Global Administrator roles, downgrading standing privileges to Just-In-Time (PIM Eligible), suspending unowned AI Agents (Non-Human Identities), and exporting a sanitized Conditional Access policy template.

---

## Automated Remediation Actions Executed

### 1. Joiner-Mover-Leaver (JML) & Incident Containment (`hr_jml_feed_REMEDIATED.csv`)
* **Action:** Iterated across HR lifecycle feeds (`foreach` / `if`) to identify `Leaver` (`b.reyes@jpmclab.com`) and `Compromised` (`k.villanueva@jpmclab.com`) identities.
* **Result:** Transitioned account states from `Enabled` to `Disabled (Tokens Revoked)` to eliminate orphaned access and active session abuse.

### 2. Least-Privilege & PIM Just-In-Time Enforcement (`rbac_assignments_REMEDIATED.csv`)
* **Action:** Audited standing (`Permanent`) directory roles against inactivity thresholds (`> 90 days`) and departmental Separation of Duties (SoD).
* **Result:**
  * Stripped unauthorized/stale `Global Administrator` roles from `b.reyes@jpmclab.com` (114 days inactive) and `k.villanueva@jpmclab.com` (Finance clerk).
  * Converted `l.garcia@jpmclab.com` (`User Administrator`) from `Permanent` to `Eligible (PIM JIT)` to enforce Zero Trust standing-privilege reduction.

### 3. AI Agent & Non-Human Identity Governance (`ai_agents_inventory_REMEDIATED.csv`)
* **Action:** Evaluated service principals and autonomous AI agents for valid human ownership and lifecycle expiration.
* **Result:** Suspended `AGT-02` (`Legacy-Sync-Agent` holding `Directory.ReadWrite.All`) due to missing `HumanOwner` (`None`) and expired lifecycle (`-12 days`).

### 4. Conditional Access Policy-as-Code (`ca_policy_block_legacy_auth_enforce_mfa.json`)
* **Action:** Exported a structured JSON Conditional Access policy template (`CA001-Global-BlockLegacyAuth-RequireAdminMFA`) targeting legacy protocols (`exchangeActiveSync`, `other`) to block `POP3`/`IMAP4`/`SMTP` MFA bypass vectors while excluding a break-glass emergency account (`BreakGlass-EmergencyAdmin-01`).

---

## Repository Artifacts
* `hr_jml_feed.csv` & `hr_jml_feed_REMEDIATED.csv` — Before/after JML account containment states.
* `rbac_assignments.csv` & `rbac_assignments_REMEDIATED.csv` — Before/after RBAC and PIM Just-In-Time role transitions.
* `ai_agents_inventory.csv` & `ai_agents_inventory_REMEDIATED.csv` — Before/after Non-Human Identity (AI Agent) governance states.
* `ca_policy_block_legacy_auth_enforce_mfa.json` — Sanitized Conditional Access Policy-as-Code JSON template.

---

## Skills & Frameworks Mapped
* **Microsoft SC-300:** Privileged Identity Management (PIM), Conditional Access Policy-as-Code, Identity Lifecycle Governance, Workload & Non-Human Identity Security.
* **Security Frameworks:** Zero Trust Architecture, Principle of Least Privilege (PoLP), Joiner-Mover-Leaver (JML) Automation, AI Agent Governance.
