# HashiCorp Vault — Enterprise Infrastructure, Backup & Disaster Recovery Runbooks

![HashiCorp Vault](https://img.shields.io/badge/HashiCorp_Vault-v2.2.2-000000?logo=vault&logoColor=white)
![Ubuntu LTS](https://img.shields.io/badge/Ubuntu-24.04%20%2F%2026.04%20LTS-E95420?logo=ubuntu&logoColor=white)
![Storage](https://img.shields.io/badge/Storage-Integrated_Raft-blue)
![Backup](https://img.shields.io/badge/Backup-AWS_S3_%2B_AES--256-FF9900?logo=amazonaws&logoColor=white)

Production-ready **HashiCorp Vault** deployment, automated off-site backup, and disaster recovery runbooks for Ubuntu LTS. Designed with Raft integrated storage, 5-year TLS, Shamir unsealing, least-privilege KV-v2 RBAC policies, TOTP MFA, a mandatory first-login password gate, and automated encrypted Amazon S3 backups with HTML email notifications.

---

## Repository Structure

| Order | Runbook File | Purpose |
| :---: | :--- | :--- |
| **1** | [`HashiCorp_Vault_Enterprise_Setup_Runbook.md`](./Projects/01_HashiCorp_Vault_Enterprise_Setup_Runbook.md) | End-to-end production provisioning of HashiCorp Vault (`2.2.2-1`), TLS, Shamir initialization, 6-folder KV-v2 hierarchy, 11 RBAC ACL policies, TOTP MFA, First-Login Password Gate, and the `create-vault-user` onboarding utility. |
| **2** | [`hashicorp_vault_automated_backup_setup_runbook.md`](./Projects/02_hashicorp_vault_automated_backup_setup_runbook.md) | Automated daily Raft snapshot & system-config backups, AES-256-CBC (PBKDF2) encryption, SHA-256 verification, least-privilege AWS S3 uploads, 30-day local retention, and `msmtp` HTML email alerts. |
| **3** | [`vault_disaster_recovery.md`](./Projects/03_vault_disaster_recovery.md) | Complete on-demand Disaster Recovery & restoration on a fresh Ubuntu LTS server (works with any IP address) from either a **Local Backup Archive** or an **AWS S3 Bucket**. |

---

## Architecture & Key Features

### Core Vault Infrastructure
- **Pinned Version & Offline Cache:** Installs exact package `vault=2.2.2-1`, holds the package via `apt-mark`, and caches the `.deb` + SHA-256 checksums in `/opt/vault-pkg-cache` for offline DR.
- **Integrated Storage (`raft`):** Local Raft storage at `/opt/vault/data` (`node_id = "vault-01"`).
- **5-Year TLS Security:** 4096-bit RSA self-signed TLS certificate (`1825` days) with DNS & IP SANs, trusted by the OS CA store, plus a zero-downtime renewal procedure.
- **Shamir Seal:** 5 total key shares with an unseal threshold of 3.
- **Audit Logging:** File audit device enabled at `/var/log/vault/audit.log`.

### Secrets Hierarchy & Access Control
- **6-Folder `myvault/` KV-v2 Structure:**
  - `myvault/assigned/` — Strictly isolated per-employee credentials (`pc`, `erp`, `vnc`).
  - `myvault/personal-vault/` — 100% owner-only private vault (explicitly denied even to `vault-admin`).
  - `myvault/private-channel/` — Team (`common/*`) and 1-to-1 peer secret sharing.
  - `myvault/shared/` — Company-wide read-only secrets (`wifi`, `erp`, `portals`).
  - `myvault/devops/` — Cloud, virtualization, grid, and EDA tool secrets.
  - `myvault/devices/` — Network gear, CCTV, biometric, office, and lab hardware secrets.
- **11 Least-Privilege ACL Policies:** Granular departmental roles (`role-devops`, `role-network`, `role-hr`, `role-engineer`, `role-user-admin`), `employee-base`, `personal-vault`, `must-change-password`, `vault-admin`, and dedicated service policies.

### Identity, MFA & User Lifecycle
- **Authenticator App MFA (TOTP):** Enforced via Vault Identity groups (`mfa-enforced-users`).
- **First-Login Password Gate:** Systemd watcher service (`vault-password-gate.service`) monitors audit logs and keeps new users quarantined in `must-change-password` until they rotate their temporary password.
- **Automated Onboarding (`create-vault-user`):** Interactive & CLI utility to onboard users, assign/modify roles, reset MFA, offboard users, and generate per-user Markdown manuals + HTML QR handover cards.

### Automated Backups & Disaster Recovery
- **Daily Encrypted Backups:** Scheduled via `/etc/cron.d/vault-daily-backup` (`14:00 Asia/Dhaka`) using a dedicated `backup-agent` AppRole.
- **Dual-Layer Verification:** Verifies Raft snapshot SHA-256, archive contents, AES-256-CBC encrypted archive checksums, and remote AWS S3 object byte sizes.
- **Immutable S3 Policy:** Least-privilege IAM policy intentionally excludes `s3:DeleteObject` to protect off-site backups against compromise.
- **HTML Email Notifications:** Sends color-coded `SUCCESS` / `FAILURE` HTML status reports via `msmtp`.
- **IP-Agnostic DR:** Restores cleanly onto a brand-new Ubuntu server even if the server IP changes, automatically regenerating SAN-matched TLS certificates and refreshing AppRole `.env` files.

---

## Prerequisites

Before starting, ensure you have:
- **Server:** Ubuntu Server 24.04 LTS or 26.04 LTS (`x86_64`) with `root` (`sudo su`) access.
- **Network:** Corporate subnet CIDR for UFW firewall rules (`8200`/`8201`), outbound HTTPS (`443`) to AWS S3, and outbound SMTP (`587`) for email alerts.
- **AWS Account:** An S3 bucket with versioning & SSE-S3 enabled, plus a dedicated IAM user for backup uploads.
- **SMTP Account:** Corporate SMTP, Amazon SES, Google Workspace, or Microsoft 365 credentials (App Password recommended).
- **Offline Password Manager:** To securely store the **5 Shamir Unseal Keys**, **Initial Root Token**, `vaultadmin` password, and the **AES-256 Backup Encryption Key**.

---

## Execution Order

1. **Provision Vault:** Follow [`HashiCorp_Vault_Enterprise_Setup_Runbook.md`](./Projects/01_HashiCorp_Vault_Enterprise_Setup_Runbook.md) from Stage 1 through Stage 14.
2. **Configure Automated Backups:** Follow [`hashicorp_vault_automated_backup_setup_runbook.md`](./Projects/02_hashicorp_vault_automated_backup_setup_runbook.md) to set up AWS S3, `msmtp`, AppRole, and daily cron backups.
3. **Test Disaster Recovery:** Use [`vault_disaster_recovery.md`](./Projects/03_vault_disaster_recovery.md) whenever you need to test DR drills or restore Vault onto a fresh server.

---

## Critical Artifacts to Safeguard Offline

> **Warning:** Never commit real credentials, keys, or `.env` files to Git. Store the following strictly in an offline password manager:

1. **5 Shamir Unseal Keys** (minimum 3 required to unseal after reboot or DR).
2. **Initial Root Token** (for emergency break-glass recovery).
3. **`vaultadmin` Password** (primary administrative account).
4. **Backup Encryption Key** (`/etc/vault.d/backup-encryption.key`) and its 16-character SHA-256 fingerprint (required to decrypt `.tar.gz.enc` backups from S3).

---

## Maintainer

**Md Jakir Hosen** ([@jakirhosen9395](https://github.com/jakirhosen9395))
