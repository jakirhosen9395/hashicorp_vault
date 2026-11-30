# HashiCorp Vault — Automated Backup, S3 Upload & Email Notification Runbook

**Document ID:** `VAULT-BACKUP-2026`  
**Organization:** ABC Company  
**Primary Vault Server Hostname:** `vault-server`  
**Local Backup Directory:** `/opt` (30-Day Local Retention)  
**Local Backup Files:**  
- `/opt/vault-backup-YYYYMMDD_HHMMSS.tar.gz`  
- `/opt/vault-backup-YYYYMMDD_HHMMSS.tar.gz.sha256`  
- `/opt/vault-backup-YYYYMMDD_HHMMSS.manifest.json`  
- `/opt/vault-backup-YYYYMMDD_HHMMSS.tar.gz.enc` (AES-256-CBC PBKDF2)  
- `/opt/vault-backup-YYYYMMDD_HHMMSS.tar.gz.enc.sha256`  
**Off-Site Cloud Destination:** `s3://<S3_BUCKET_NAME>/<S3_PREFIX>/`  
**Email Transport Agent:** `msmtp` (`/etc/msmtprc`)  
**Backup Log File:** `/var/log/vault/backup.log`  
**Schedule:** Daily at 2:00 PM (`14:00 Asia/Dhaka`) via `/etc/cron.d/vault-daily-backup`

---

## 1. Assumptions & Placeholder Reference

### 1.1 Assumptions
1. HashiCorp Vault (`2.2.2-1`) is installed, initialized, and unsealed on `vault-server` as documented in **`01_vault_enterprise_setup.md`**.
2. You have an AWS account where you can create an S3 bucket and a dedicated IAM user with least-privilege permissions for Vault backups.
3. You have an SMTP email account (such as corporate SMTP, Amazon SES SMTP, or a Google Workspace / Microsoft 365 SMTP App Password) capable of sending outbound TLS email over port `587`.
4. Outbound HTTPS (TCP port `443` to AWS S3) and outbound SMTP Submission (TCP port `587` to `<SMTP_HOST>`) are permitted from the Vault server.

### 1.2 Placeholder Reference Table

| Placeholder | Description | Example Value |
| :--- | :--- | :--- |
| `<S3_BUCKET_NAME>` | Name of the AWS S3 bucket storing Vault backups | `abc-company-vault-dr-backups` |
| `<S3_PREFIX>` | Folder prefix inside `<S3_BUCKET_NAME>` for Vault backups | `vault-backups` |
| `<AWS_REGION>` | AWS region where `<S3_BUCKET_NAME>` is created | `ap-southeast-1` |
| `<AWS_ACCESS_KEY_ID>` | IAM access key ID for the `vault-backup-uploader` IAM user | `AKIAIOSFODNN7EXAMPLE` |
| `<AWS_SECRET_ACCESS_KEY>` | IAM secret access key for the `vault-backup-uploader` IAM user | `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY` |
| `<SMTP_HOST>` | SMTP server hostname for outbound email notifications | `smtp.gmail.com` |
| `<SMTP_PORT>` | SMTP submission port (STARTTLS) | `587` |
| `<SMTP_USER>` | SMTP login username / email address | `vault-alerts@abccompany.com` |
| `<SMTP_PASSWORD>` | SMTP account password or App Password | `abcd-efgh-ijkl-mnop` |
| `<SMTP_FROM_EMAIL>` | Sender (`From:`) email address shown in backup alert emails | `vault-alerts@abccompany.com` |
| `<ALERT_EMAIL>` | Recipient (`To:`) email address that receives backup SUCCESS/FAILURE emails | `devops-alerts@abccompany.com` |

---

## 2. Stage 1: AWS S3 Bucket & Least-Privilege IAM Policy Setup

### Step 2.1: Create the S3 Bucket and Least-Privilege IAM Policy
**Run on:** AWS Console (or Admin workstation with AWS CLI admin access)

1. Open the **AWS S3 Console** and create a private S3 bucket named `<S3_BUCKET_NAME>` in region `<AWS_REGION>` with:
  - **Block all public access:** Enabled (`ON`)
  - **Bucket Versioning:** Enabled (`ON`)
  - **Default Encryption:** Server-side encryption with Amazon S3 managed keys (`SSE-S3` / `AES256`)
2. Open the **AWS IAM Console** $\rightarrow$ **Policies** $\rightarrow$ **Create policy** $\rightarrow$ **JSON**, and paste the following least-privilege IAM policy (replace `<S3_BUCKET_NAME>` with your bucket name):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowListVaultBackupBucket",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": "arn:aws:s3:::<S3_BUCKET_NAME>"
    },
    {
      "Sid": "AllowUploadVerifyAndRestoreVaultBackups",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::<S3_BUCKET_NAME>/*"
    }
  ]
}
```

> **Why These Exact Permissions Are Used:**
> * `s3:PutObject` allows uploading new backup archives, `.sha256` checksums, and `.manifest.json` files.
> * `s3:GetObject` and `s3:ListBucket` allow `aws s3api head-object` to verify the uploaded object's exact byte size after every backup and allow downloading backups during Disaster Recovery.
> * **`s3:DeleteObject` is intentionally excluded** so even if the server credentials were compromised, existing backups in S3 cannot be deleted by the server.

3. Save the policy as `VaultBackupS3LeastPrivilegePolicy`.
4. Go to **IAM** $\rightarrow$ **Users** $\rightarrow$ **Create user**, name the user `vault-backup-uploader`, attach `VaultBackupS3LeastPrivilegePolicy`, and generate an **Access Key (`<AWS_ACCESS_KEY_ID>` and `<AWS_SECRET_ACCESS_KEY>`)**.

---

## 3. Stage 2: Install AWS CLI v2 & Configure S3 Credentials on the Vault Server

### Step 3.1: Install Official AWS CLI v2
**Run on:** Vault server (`root`)

```bash
sudo su
apt-get update
apt-get install -y curl unzip ca-certificates

cd /tmp
curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip -q -o awscliv2.zip
./aws/install --update
rm -rf /tmp/aws /tmp/awscliv2.zip
cd /root
```

### Step 3.2: Create `/etc/vault.d/backup-s3.env`
**Run on:** Vault server (`root`)

```bash
cat <<'EOF' > /etc/vault.d/backup-s3.env
export AWS_ACCESS_KEY_ID="<AWS_ACCESS_KEY_ID>"
export AWS_SECRET_ACCESS_KEY="<AWS_SECRET_ACCESS_KEY>"

export AWS_DEFAULT_REGION="<AWS_REGION>"
S3_BUCKET_NAME="<S3_BUCKET_NAME>"
S3_PREFIX="<S3_PREFIX>"

export SMTP_FROM_EMAIL="<SMTP_FROM_EMAIL>"
export ALERT_EMAIL="<ALERT_EMAIL>"
EOF

chown root:root /etc/vault.d/backup-s3.env
chmod 600 /etc/vault.d/backup-s3.env
```

### Step 3.3: Verify AWS CLI & S3 Bucket Connectivity
**Run on:** Vault server (`root`)

```bash
source /etc/vault.d/backup-s3.env
aws --version
echo "s3-connectivity-test-$(date -Is)" > /tmp/s3-test.txt
aws s3 cp /tmp/s3-test.txt "s3://${S3_BUCKET_NAME}/${S3_PREFIX}/s3-test.txt" --sse AES256
aws s3api head-object --bucket "$S3_BUCKET_NAME" --key "${S3_PREFIX}/s3-test.txt" --query '{Size:ContentLength,Encryption:ServerSideEncryption}' --output json
rm -f /tmp/s3-test.txt
```

**Expected Output:**
```text
aws-cli/2.18.0 Python/3.12.6 Linux/6.8.0-48-generic exe/x86_64.ubuntu.24
upload: ../../tmp/s3-test.txt to s3://<S3_BUCKET_NAME>/<S3_PREFIX>/s3-test.txt
{
    "Size": 47,
    "Encryption": "AES256"
}
```

---

## 4. Stage 3: Email Notification Setup (`msmtp`)

### Step 4.1: Install `msmtp` and Configure `/etc/msmtprc`
**Run on:** Vault server (`root`)

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update
apt-get install -y msmtp msmtp-mta ca-certificates

mkdir -p /var/log/vault
touch /var/log/vault/msmtp.log
chown root:root /var/log/vault/msmtp.log
chmod 600 /var/log/vault/msmtp.log

cat <<'EOF' > /etc/msmtprc
defaults
auth           on
tls            on
tls_starttls   on
tls_trust_file /etc/ssl/certs/ca-certificates.crt
logfile        /var/log/vault/msmtp.log

account        default
host           <SMTP_HOST>
port           <SMTP_PORT>
from           <SMTP_FROM_EMAIL>
user           <SMTP_USER>
password       <SMTP_PASSWORD>
EOF

chown root:root /etc/msmtprc
chmod 600 /etc/msmtprc
```

### Step 4.2: Verify Email Setup with a Test Email Command
**Run on:** Vault server (`root`)

```bash
source /etc/vault.d/backup-s3.env

cat <<EOF | msmtp -a default "$ALERT_EMAIL"
From: ${SMTP_FROM_EMAIL}
To: ${ALERT_EMAIL}
Subject: [TEST] Vault Backup Email Notification Setup (${HOSTNAME})
Date: $(date -R)
Content-Type: text/plain; charset=UTF-8

This is a verification email from the ABC Company Vault Server.
Hostname  : $(hostname -f 2>/dev/null || hostname)
Timestamp : $(date +'%Y-%m-%d %H:%M:%S %Z')
Status    : SMTP CONFIGURATION VERIFIED
EOF

tail -n 5 /var/log/vault/msmtp.log
```

**Expected Output:**
```text
Nov 18 11:10:15 host=<SMTP_HOST> tls=on auth=on user=<SMTP_USER> from=<SMTP_FROM_EMAIL> recipients=<ALERT_EMAIL> mailsize=372 smtpstatus=250 smtpmsg='250 2.0.0 OK' exitcode=EX_OK
```

---

## 5. Stage 4: Vault Backup AppRole, Encryption Key & Updated Backup Script

### Step 5.1: Configure `backup-agent` AppRole and Off-Site Encryption Key
**Run on:** Vault server (`root`, authenticated as `vaultadmin`)

```bash
export VAULT_ADDR=$(sed -n 's/^[[:space:]]*api_addr[[:space:]]*=[[:space:]]*"\([^"]*\)".*/\1/p' /etc/vault.d/vault.hcl | head -n 1)
export VAULT_CACERT="/etc/vault.d/tls/vault.crt"

# 1. Authenticate as vaultadmin if not already logged in
if ! vault token lookup >/dev/null 2>&1; then
  vault login -method=userpass username=vaultadmin
fi

# 2. Ensure vault-backup-policy and backup-agent AppRole exist
vault policy write vault-backup-policy - <<'EOF'
path "sys/storage/raft/snapshot" {
  capabilities = ["read"]
}
EOF

vault write auth/approle/role/backup-agent \
  token_policies="vault-backup-policy" \
  token_ttl=15m \
  token_max_ttl=30m \
  secret_id_ttl=0 \
  secret_id_num_uses=0

ROLE_ID=$(vault read -field=role_id auth/approle/role/backup-agent/role-id)
SECRET_ID=$(vault write -f -field=secret_id auth/approle/role/backup-agent/secret-id)

cat <<EOF > /etc/vault.d/backup-approle.env
VAULT_ADDR="$VAULT_ADDR"
VAULT_CACERT="$VAULT_CACERT"
APPROLE_ROLE_ID="$ROLE_ID"
APPROLE_SECRET_ID="$SECRET_ID"
EOF
chmod 600 /etc/vault.d/backup-approle.env
chown root:root /etc/vault.d/backup-approle.env

# 3. Generate AES-256 off-site encryption key if not already present
if [ ! -s /etc/vault.d/backup-encryption.key ]; then
  openssl rand -base64 32 > /etc/vault.d/backup-encryption.key
  chown root:root /etc/vault.d/backup-encryption.key
  chmod 600 /etc/vault.d/backup-encryption.key
fi
```

> **CRITICAL SECURITY NOTE:**  
> Copy the contents of `/etc/vault.d/backup-encryption.key` (`cat /etc/vault.d/backup-encryption.key`) into your offline password manager alongside your 5 Shamir Unseal Keys so you can decrypt `.tar.gz.enc` backups if needed.

### Step 5.2: Install the Updated `/usr/local/bin/vault-daily-backup.sh` Script
**Run on:** Vault server (`root`)

```bash
cat <<'EOF' > /usr/local/bin/vault-daily-backup.sh
#!/usr/bin/env bash
set -euo pipefail

export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
umask 077

BACKUP_DIR="/opt"
LOG_DIR="/var/log/vault"
LOG_FILE="${LOG_DIR}/backup.log"
RETENTION_DAYS=30

TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
S3_DATE_DIR="${TIMESTAMP:0:4}-${TIMESTAMP:4:2}-${TIMESTAMP:6:2}"
ISO_TIME=$(date -Is)
HOST_FQDN=$(hostname -f 2>/dev/null || hostname)
ARCHIVE_NAME="vault-backup-${TIMESTAMP}.tar.gz"
ARCHIVE_PATH="${BACKUP_DIR}/${ARCHIVE_NAME}"
SHA256_PATH="${ARCHIVE_PATH}.sha256"
MANIFEST_NAME="vault-backup-${TIMESTAMP}.manifest.json"
MANIFEST_PATH="${BACKUP_DIR}/${MANIFEST_NAME}"
ENC_NAME="${ARCHIVE_NAME}.enc"
ENC_PATH="${BACKUP_DIR}/${ENC_NAME}"
ENC_SHA256_PATH="${ENC_PATH}.sha256"

STAGE_DIR=""
CURRENT_STEP="Initialization"
BACKUP_STATUS="FAILURE"
ARCHIVE_SIZE_STR="0B (0 bytes)"
ENC_SIZE_STR="0B (0 bytes)"
S3_UPLOAD_STATUS="NOT_STARTED"
ERROR_DETAIL="None"

mkdir -p "$LOG_DIR" /opt/vault-onboarding /opt/vault-pkg-cache

log() {
  echo "[$(date +'%Y-%m-%d %H:%M:%S %Z')] $1" | tee -a "$LOG_FILE"
}

html_escape() {
  printf '%s' "$1" | sed -e 's/&/\&amp;/g' -e 's/</\&lt;/g' -e 's/>/\&gt;/g'
}

html_code() {
  printf '<code style="color: #1565c0; background: #e3f2fd; padding: 3px 6px; border-radius: 4px; font-size: 13px;">%s</code>' "$(html_escape "$1")"
}

html_row() {
  printf '<tr><td style="padding: 10px; border-bottom: 1px solid %s; width: 170px; vertical-align: top;"><strong>%s</strong></td><td style="padding: 10px; border-bottom: 1px solid %s;">%s</td></tr>\n' "$1" "$2" "$1" "$3"
}

send_notification_email() {
  local FINAL_STATUS="$1"
  local EXIT_CODE="$2"
  local EMAIL_TIME
  EMAIL_TIME=$(date +'%Y-%m-%d %H:%M:%S %Z')

  if [ -z "${ALERT_EMAIL:-}" ] || [ -z "${SMTP_FROM_EMAIL:-}" ]; then
    log "[ERROR] Email configuration variables (ALERT_EMAIL / SMTP_FROM_EMAIL) are missing in /etc/vault.d/backup-s3.env!"
    return 1
  fi

  local ICON COLOR BG BORDER TITLE INTRO
  if [ "$FINAL_STATUS" == "SUCCESS" ]; then
    ICON="✅"; COLOR="#2e7d32"; BG="#f1f8e9"; BORDER="#c8e6c9"
    TITLE="Backup Successful"
    INTRO="The HashiCorp Vault automated backup has completed successfully."
  else
    ICON="❌"; COLOR="#c62828"; BG="#fdecea"; BORDER="#f5c6cb"
    TITLE="Backup Failed"
    INTRO="The HashiCorp Vault automated backup failed and needs attention."
  fi

  local S3_ICON="➖"
  case "$S3_UPLOAD_STATUS" in
    SUCCESS*) S3_ICON="✅" ;;
    FAILED*)  S3_ICON="❌" ;;
  esac

  local SUBJECT="${ICON} [Vault Backup ${FINAL_STATUS}] ${HOST_FQDN} - ${TIMESTAMP}"
  local SUBJECT_B64
  SUBJECT_B64=$(printf '%s' "$SUBJECT" | base64 -w0)

  local ROWS
  ROWS="$(html_row "$BORDER" "Overall Status" "<strong style=\"color: ${COLOR};\">${ICON} ${FINAL_STATUS}</strong> (Exit Code: ${EXIT_CODE})")
$(html_row "$BORDER" "Server Hostname" "$(html_escape "$HOST_FQDN")")
$(html_row "$BORDER" "Timestamp" "$(html_escape "$EMAIL_TIME")")
$(html_row "$BORDER" "Backup Archive Name" "$(html_code "$ARCHIVE_NAME")")
$(html_row "$BORDER" "Backup Archive Size" "$(html_escape "$ARCHIVE_SIZE_STR")")
$(html_row "$BORDER" "Encrypted File Name" "$(html_code "$ENC_NAME")")
$(html_row "$BORDER" "Encrypted File Size" "$(html_escape "$ENC_SIZE_STR")")
$(html_row "$BORDER" "S3 Upload Status" "${S3_ICON} $(html_escape "$S3_UPLOAD_STATUS")")
$(html_row "$BORDER" "Last Executed Step" "$(html_escape "$CURRENT_STEP")")
$(html_row "$BORDER" "Error / Details" "$(html_escape "$ERROR_DETAIL")")
$(html_row "$BORDER" "Log File Path" "$(html_code "$LOG_FILE")")"

  local HTML_BODY
  HTML_BODY=$(cat <<HTMLEOF
<div style="font-family: Arial, sans-serif; padding: 20px; border: 1px solid ${BORDER}; border-radius: 8px; background-color: ${BG}; max-width: 640px;">
  <h2 style="color: ${COLOR}; margin-top: 0;">${ICON} ${TITLE}</h2>
  <p style="color: #333; font-size: 16px;">${INTRO}</p>
  <table style="width: 100%; border-collapse: collapse; margin-top: 15px; background: white; border-radius: 5px; font-size: 14px; color: #333;">
${ROWS}
  </table>
  <p style="margin-top: 20px; font-size: 12px; color: #777; text-align: center;">Generated by ABC Company &mdash; HashiCorp Vault Automated Backup System</p>
</div>
HTMLEOF
)

  if ! {
    printf 'From: %s\n' "$SMTP_FROM_EMAIL"
    printf 'To: %s\n' "$ALERT_EMAIL"
    printf 'Subject: =?UTF-8?B?%s?=\n' "$SUBJECT_B64"
    printf 'Date: %s\n' "$(date -R)"
    printf 'MIME-Version: 1.0\n'
    printf 'Content-Type: text/html; charset=UTF-8\n'
    printf 'Content-Transfer-Encoding: base64\n\n'
    printf '%s' "$HTML_BODY" | base64 -w 76
  } | timeout 60 msmtp -a default -t >>"$LOG_FILE" 2>&1; then
    log "[ERROR] Failed to send backup notification email to ${ALERT_EMAIL} via msmtp!"
    return 1
  fi

  log "[INFO] Notification email (${FINAL_STATUS}) sent to ${ALERT_EMAIL}."
  return 0
}

on_exit() {
  local EXIT_CODE=$?
  trap - EXIT

  if [ -n "$STAGE_DIR" ] && [ -d "$STAGE_DIR" ]; then
    rm -rf "$STAGE_DIR" 2>/dev/null || true
  fi

  if [ "$EXIT_CODE" -eq 0 ] && [ "$BACKUP_STATUS" == "SUCCESS" ]; then
    if ! send_notification_email "SUCCESS" 0; then
      log "[ERROR] Backup and S3 upload succeeded, but email notification failed."
      exit 1
    fi
    exit 0
  else
    [ "$EXIT_CODE" -eq 0 ] && EXIT_CODE=1
    if [ "$ERROR_DETAIL" == "None" ]; then
      ERROR_DETAIL="Script aborted unexpectedly during step: ${CURRENT_STEP} (Exit Code: ${EXIT_CODE})"
    fi
    log "[ERROR] Backup run failed at step '${CURRENT_STEP}': ${ERROR_DETAIL}"
    send_notification_email "FAILURE" "$EXIT_CODE" || true
    exit "$EXIT_CODE"
  fi
}

trap 'on_exit' EXIT

log "Starting ABC Company Vault Backup (${ARCHIVE_NAME})..."

# Step 1: Load S3 and Email environment variables
CURRENT_STEP="Load S3 and Email Configuration (/etc/vault.d/backup-s3.env)"
if [ ! -f /etc/vault.d/backup-s3.env ]; then
  ERROR_DETAIL="Missing /etc/vault.d/backup-s3.env configuration file."
  exit 1
fi
source /etc/vault.d/backup-s3.env

for REQ_VAR in AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_DEFAULT_REGION S3_BUCKET_NAME S3_PREFIX ALERT_EMAIL SMTP_FROM_EMAIL; do
  if [ -z "${!REQ_VAR:-}" ]; then
    ERROR_DETAIL="Required variable ${REQ_VAR} is empty in /etc/vault.d/backup-s3.env."
    exit 1
  fi
done

case "$S3_BUCKET_NAME" in
  */*)
    ERROR_DETAIL="S3_BUCKET_NAME must be the bucket name only (no slash). Put the folder in S3_PREFIX."
    exit 1
    ;;
esac
S3_PREFIX="${S3_PREFIX#/}"
S3_PREFIX="${S3_PREFIX%/}"

# Step 2: Resolve Vault API address and TLS certificate
CURRENT_STEP="Check Vault Status and Seal State"
if [ -f /etc/vault.d/backup-approle.env ]; then
  source /etc/vault.d/backup-approle.env
fi

HCL_API_ADDR=$(sed -n 's/^[[:space:]]*api_addr[[:space:]]*=[[:space:]]*"\([^"]*\)".*/\1/p' /etc/vault.d/vault.hcl 2>/dev/null | head -n 1 || true)
HCL_TLS_CERT=$(sed -n 's/^[[:space:]]*tls_cert_file[[:space:]]*=[[:space:]]*"\([^"]*\)".*/\1/p' /etc/vault.d/vault.hcl 2>/dev/null | head -n 1 || true)

export VAULT_ADDR="${HCL_API_ADDR:-${VAULT_ADDR:-https://127.0.0.1:8200}}"
export VAULT_CACERT="${HCL_TLS_CERT:-${VAULT_CACERT:-/etc/vault.d/tls/vault.crt}}"

STATUS_ERR_FILE=$(mktemp /tmp/.vault_status_err_XXXXXX)
STATUS_JSON=$(vault status -format=json 2>"$STATUS_ERR_FILE" || true)

if [ -z "$STATUS_JSON" ] && [ "$VAULT_ADDR" != "https://127.0.0.1:8200" ]; then
  export VAULT_ADDR="https://127.0.0.1:8200"
  STATUS_JSON=$(vault status -format=json 2>"$STATUS_ERR_FILE" || true)
fi

STATUS_ERR=$(cat "$STATUS_ERR_FILE" 2>/dev/null || true)
rm -f "$STATUS_ERR_FILE"

SEAL_STATUS=$(echo "$STATUS_JSON" | jq -r 'if type=="object" and has("sealed") then (.sealed | tostring) else "unreachable" end' 2>/dev/null || echo "unreachable")

if [ "$SEAL_STATUS" != "false" ]; then
  ERROR_DETAIL="Vault at ${VAULT_ADDR} is sealed or unreachable (sealed=${SEAL_STATUS}). Details: ${STATUS_ERR:-none}"
  exit 1
fi

# Step 3: Authenticate via AppRole (with automatic self-healing if admin session is active)
CURRENT_STEP="Authenticate Backup AppRole"
VAULT_TOKEN=""
if [ -n "${APPROLE_ROLE_ID:-}" ] && [ -n "${APPROLE_SECRET_ID:-}" ]; then
  VAULT_TOKEN=$(vault write -field=token auth/approle/login role_id="$APPROLE_ROLE_ID" secret_id="$APPROLE_SECRET_ID" 2>/dev/null || true)
fi

if [ -z "$VAULT_TOKEN" ]; then
  if vault token lookup >/dev/null 2>&1; then
    log "[INFO] Refreshing /etc/vault.d/backup-approle.env using active admin session..."
    vault policy write vault-backup-policy - <<'POLEOF' >/dev/null 2>&1 || true
path "sys/storage/raft/snapshot" {
  capabilities = ["read"]
}
POLEOF
    vault write auth/approle/role/backup-agent \
      token_policies="vault-backup-policy" \
      token_ttl=15m \
      token_max_ttl=30m \
      secret_id_ttl=0 \
      secret_id_num_uses=0 >/dev/null
    APPROLE_ROLE_ID=$(vault read -field=role_id auth/approle/role/backup-agent/role-id)
    APPROLE_SECRET_ID=$(vault write -f -field=secret_id auth/approle/role/backup-agent/secret-id)
    cat <<ENVEOF > /etc/vault.d/backup-approle.env
VAULT_ADDR="${HCL_API_ADDR:-$VAULT_ADDR}"
VAULT_CACERT="$VAULT_CACERT"
APPROLE_ROLE_ID="$APPROLE_ROLE_ID"
APPROLE_SECRET_ID="$APPROLE_SECRET_ID"
ENVEOF
    chmod 600 /etc/vault.d/backup-approle.env
    chown root:root /etc/vault.d/backup-approle.env
    VAULT_TOKEN=$(vault write -field=token auth/approle/login role_id="$APPROLE_ROLE_ID" secret_id="$APPROLE_SECRET_ID" 2>/dev/null || true)
  fi
fi

if [ -z "$VAULT_TOKEN" ]; then
  ERROR_DETAIL="AppRole authentication failed for backup-agent at ${VAULT_ADDR}."
  exit 1
fi

# Step 4: Take Raft Snapshot
CURRENT_STEP="Export Vault Raft Snapshot"
STAGE_DIR=$(mktemp -d /opt/.vault_backup_stage_XXXXXX)
chmod 700 "$STAGE_DIR"

SNAP_FILE="${STAGE_DIR}/vault-raft.snap"
VAULT_TOKEN="$VAULT_TOKEN" vault operator raft snapshot save "$SNAP_FILE"
VAULT_TOKEN="$VAULT_TOKEN" vault token revoke -self >/dev/null 2>&1 || true
unset VAULT_TOKEN

if [ ! -s "$SNAP_FILE" ]; then
  ERROR_DETAIL="Raft snapshot file (${SNAP_FILE}) is missing or 0 bytes."
  exit 1
fi

SNAP_SHA256=$(sha256sum "$SNAP_FILE" | awk '{print $1}')
SNAP_BYTES=$(stat -c '%s' "$SNAP_FILE")

# Step 5: Collect System Files and Build Manifest
CURRENT_STEP="Collect Vault System Files and Build Manifest"
VAULT_PKG_VER=$(dpkg-query -W -f='${Version}' vault 2>/dev/null || echo "unknown")
if ! ls /opt/vault-pkg-cache/vault_*.deb >/dev/null 2>&1; then
  cp -f /var/cache/apt/archives/vault_*.deb /opt/vault-pkg-cache/ 2>/dev/null || true
fi
sha256sum /usr/bin/vault /opt/vault-pkg-cache/*.deb > /opt/vault-pkg-cache/vault-binary-and-deb.sha256 2>/dev/null || sha256sum /usr/bin/vault > /opt/vault-pkg-cache/vault-binary-and-deb.sha256

VAULT_VER_STR=$(vault version)
VAULT_BIN_SHA256=$(sha256sum /usr/bin/vault | awk '{print $1}')
UBUNTU_REL=$(lsb_release -ds 2>/dev/null || grep PRETTY_NAME /etc/os-release | cut -d'"' -f2)
ARCH_NAME=$(uname -m)
RAFT_INDEX=$(echo "$STATUS_JSON" | jq -r '.raft_committed_index // 0')
CLUSTER_ID=$(echo "$STATUS_JSON" | jq -r '.cluster_id // "unknown"')

REQUIRED_FILES=(
  etc/vault.d/vault.hcl
  etc/vault.d/tls/vault.crt
  etc/vault.d/tls/vault.key
  etc/vault.d/mfa-config.env
  etc/vault.d/password-gate-approle.env
  etc/vault.d/backup-approle.env
  etc/vault.d/backup-s3.env
  etc/systemd/system/vault-password-gate.service
  usr/local/bin/create-vault-user
  usr/local/bin/vault-change-password
  usr/local/bin/vault-password-gate-watcher.sh
  usr/local/bin/vault-daily-backup.sh
)

mkdir -p "${STAGE_DIR}/system_files"
for REQ in "${REQUIRED_FILES[@]}"; do
  if [ ! -e "/$REQ" ]; then
    ERROR_DETAIL="Required system component '/${REQ}' is missing."
    exit 1
  fi
  mkdir -p "${STAGE_DIR}/system_files/$(dirname "$REQ")"
  cp -a "/$REQ" "${STAGE_DIR}/system_files/$REQ"
done

OPTIONAL_PATHS=(
  etc/cron.d/vault-daily-backup
  etc/profile.d/vault.sh
  etc/msmtprc
  usr/local/bin/vault-renew-tls.sh
  opt/vault-onboarding
  opt/vault-pkg-cache
)

for OPT in "${OPTIONAL_PATHS[@]}"; do
  if [ -e "/$OPT" ]; then
    mkdir -p "${STAGE_DIR}/system_files/$(dirname "$OPT")"
    cp -a "/$OPT" "${STAGE_DIR}/system_files/$OPT"
  fi
done

SOURCE_IP=$(sed -n 's/^[[:space:]]*api_addr[[:space:]]*=[[:space:]]*"https\?:\/\/\([^:/"]*\).*/\1/p' /etc/vault.d/vault.hcl 2>/dev/null | head -n 1 || echo "127.0.0.1")

jq -n \
  --arg archive_name "$ARCHIVE_NAME" \
  --arg created_at "$ISO_TIME" \
  --arg source_hostname "$HOST_FQDN" \
  --arg source_ip "$SOURCE_IP" \
  --arg ubuntu_release "$UBUNTU_REL" \
  --arg architecture "$ARCH_NAME" \
  --arg vault_version_output "$VAULT_VER_STR" \
  --arg vault_deb_package_version "$VAULT_PKG_VER" \
  --arg vault_binary_sha256 "$VAULT_BIN_SHA256" \
  --arg cluster_id "$CLUSTER_ID" \
  --argjson raft_committed_index "$RAFT_INDEX" \
  --arg snapshot_sha256 "$SNAP_SHA256" \
  --argjson snapshot_size_bytes "$SNAP_BYTES" \
  --arg shamir_params "5 shares / 3 threshold" \
  '{
    archive_name: $archive_name,
    created_at: $created_at,
    source_hostname: $source_hostname,
    source_ip: $source_ip,
    os: { ubuntu_release: $ubuntu_release, architecture: $architecture },
    vault: {
      version_string: $vault_version_output,
      deb_package_version: $vault_deb_package_version,
      binary_sha256: $vault_binary_sha256,
      cluster_id: $cluster_id,
      raft_committed_index: $raft_committed_index,
      shamir_seal: $shamir_params
    },
    snapshot: {
      filename: "vault-raft.snap",
      size_bytes: $snapshot_size_bytes,
      sha256: $snapshot_sha256
    }
  }' > "${STAGE_DIR}/manifest.json"

cp -f "${STAGE_DIR}/manifest.json" "$MANIFEST_PATH"

# Step 6: Create Local Archive, Checksum, and Encrypted Archive in /opt/
CURRENT_STEP="Create and Verify Local Backup Archive in /opt"
tar -czf "$ARCHIVE_PATH" -C "$STAGE_DIR" vault-raft.snap manifest.json system_files

(cd "$BACKUP_DIR" && sha256sum "$ARCHIVE_NAME" > "$SHA256_PATH")
(cd "$BACKUP_DIR" && sha256sum --status -c "$SHA256_PATH")

TAR_CONTENTS=$(tar -tzf "$ARCHIVE_PATH")
for ARCHIVE_REQ in "vault-raft.snap" "manifest.json" "system_files/usr/local/bin/create-vault-user" "system_files/etc/vault.d/vault.hcl"; do
  if ! grep -q "$ARCHIVE_REQ" <<< "$TAR_CONTENTS"; then
    rm -f "$ARCHIVE_PATH" "$SHA256_PATH" "$MANIFEST_PATH"
    ERROR_DETAIL="Archive verification failed: missing ${ARCHIVE_REQ} inside ${ARCHIVE_PATH}."
    exit 1
  fi
done

ARCHIVE_BYTES=$(stat -c '%s' "$ARCHIVE_PATH")
ARCHIVE_HUMAN=$(numfmt --to=iec-i --suffix=B "$ARCHIVE_BYTES" 2>/dev/null || echo "${ARCHIVE_BYTES}B")
ARCHIVE_SIZE_STR="${ARCHIVE_HUMAN} (${ARCHIVE_BYTES} bytes)"

if [ ! -s /etc/vault.d/backup-encryption.key ]; then
  ERROR_DETAIL="Encryption key /etc/vault.d/backup-encryption.key is missing or empty."
  exit 1
fi

openssl enc -aes-256-cbc -pbkdf2 -iter 600000 -salt \
  -in "$ARCHIVE_PATH" \
  -out "$ENC_PATH" \
  -pass file:/etc/vault.d/backup-encryption.key
(cd "$BACKUP_DIR" && sha256sum "$ENC_NAME" > "$ENC_SHA256_PATH")
(cd "$BACKUP_DIR" && sha256sum --status -c "$ENC_SHA256_PATH")

ENC_BYTES=$(stat -c '%s' "$ENC_PATH")
ENC_HUMAN=$(numfmt --to=iec-i --suffix=B "$ENC_BYTES" 2>/dev/null || echo "${ENC_BYTES}B")
ENC_SIZE_STR="${ENC_HUMAN} (${ENC_BYTES} bytes)"

chown root:ubuntu "$ARCHIVE_PATH" "$SHA256_PATH" "$MANIFEST_PATH" "$ENC_PATH" "$ENC_SHA256_PATH" 2>/dev/null || true
chmod 640 "$ARCHIVE_PATH" "$SHA256_PATH" "$MANIFEST_PATH" "$ENC_PATH" "$ENC_SHA256_PATH"

log "[INFO] Local backup created: ${ARCHIVE_PATH} (${ARCHIVE_SIZE_STR}) and ${ENC_PATH} (${ENC_SIZE_STR})"

# Step 7: Upload Backup Files to AWS S3 and Verify Remote Object Sizes
CURRENT_STEP="Upload Backup Files to AWS S3 (s3://${S3_BUCKET_NAME}/${S3_PREFIX}/${S3_DATE_DIR}/)"
S3_UPLOAD_STATUS="FAILED"

UPLOAD_FILES=(
  "$ARCHIVE_NAME"
  "${ARCHIVE_NAME}.sha256"
  "$MANIFEST_NAME"
  "$ENC_NAME"
  "${ENC_NAME}.sha256"
)

for UF in "${UPLOAD_FILES[@]}"; do
  LOCAL_FILE="${BACKUP_DIR}/${UF}"
  LOCAL_SIZE=$(stat -c '%s' "$LOCAL_FILE")
  S3_KEY="${S3_PREFIX}/${S3_DATE_DIR}/${UF}"

  if ! AWS_OUT=$(aws s3 cp "$LOCAL_FILE" "s3://${S3_BUCKET_NAME}/${S3_KEY}" --sse AES256 --only-show-errors 2>&1); then
    echo "$AWS_OUT" >>"$LOG_FILE"
    ERROR_DETAIL="aws s3 cp failed for ${UF} to s3://${S3_BUCKET_NAME}/${S3_KEY} - $(echo "$AWS_OUT" | tail -n 2 | tr '\n' ' ')"
    exit 1
  fi

  REMOTE_SIZE=$(aws s3api head-object --bucket "$S3_BUCKET_NAME" --key "$S3_KEY" --query 'ContentLength' --output text 2>>"$LOG_FILE" || echo "0")
  if [ "$REMOTE_SIZE" != "$LOCAL_SIZE" ]; then
    ERROR_DETAIL="S3 upload size verification failed for ${S3_KEY} (local=${LOCAL_SIZE} bytes, remote=${REMOTE_SIZE} bytes)"
    exit 1
  fi
done

S3_UPLOAD_STATUS="SUCCESS - Verified 5 files in s3://${S3_BUCKET_NAME}/${S3_PREFIX}/${S3_DATE_DIR}/ (${ARCHIVE_NAME}: ${ARCHIVE_BYTES} bytes, ${ENC_NAME}: ${ENC_BYTES} bytes)"
log "[INFO] ${S3_UPLOAD_STATUS}"

# Step 8: Apply Existing 30-Day Local Retention Policy
CURRENT_STEP="Apply 30-Day Local Retention Policy in /opt"
find "$BACKUP_DIR" -maxdepth 1 -type f -name "vault-backup-*.tar.gz*" -mtime +${RETENTION_DAYS} -delete
find "$BACKUP_DIR" -maxdepth 1 -type f -name "vault-backup-*.manifest.json" -mtime +${RETENTION_DAYS} -delete

BACKUP_STATUS="SUCCESS"
CURRENT_STEP="Completed"
ERROR_DETAIL="All backup, checksum, encryption, and S3 verification checks passed (Raft Index: ${RAFT_INDEX})."
log "[SUCCESS] Backup verified locally and in S3: ${ARCHIVE_PATH} (${SNAP_BYTES} byte snapshot, Raft Index ${RAFT_INDEX})"
EOF

chmod 700 /usr/local/bin/vault-daily-backup.sh
chown root:root /usr/local/bin/vault-daily-backup.sh
bash -n /usr/local/bin/vault-daily-backup.sh && echo "SYNTAX OK"
```

---

## 6. Stage 5: Cron Schedule Configuration (Daily at 2:00 PM)

### Step 6.1: Configure `/etc/cron.d/vault-daily-backup`
**Run on:** Vault server (`root`)

```bash
cat <<'EOF' > /etc/cron.d/vault-daily-backup
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

# Run ABC Company Vault Backup, S3 Upload & Email Notification every day at 2:00 PM (14:00 Asia/Dhaka)
0 14 * * * root /usr/local/bin/vault-daily-backup.sh >> /var/log/vault/cron-execution.log 2>&1
EOF

chmod 644 /etc/cron.d/vault-daily-backup
chown root:root /etc/cron.d/vault-daily-backup
systemctl restart cron
```

### Step 6.2: Verify Cron Schedule
**Run on:** Vault server (`root`)

```bash
systemctl status cron --no-pager
cat /etc/cron.d/vault-daily-backup
```

**Expected Output:**
```text
● cron.service - Regular background program processing daemon
     Loaded: loaded (/lib/systemd/system/cron.service; enabled)
     Active: active (running)
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

# Run ABC Company Vault Backup, S3 Upload & Email Notification every day at 2:00 PM (14:00 Asia/Dhaka)
0 14 * * * root /usr/local/bin/vault-daily-backup.sh >> /var/log/vault/cron-execution.log 2>&1
```

---

## 7. Stage 6: End-to-End Testing (Success Run, Cron Simulation & Failure Alert Test)

### Step 7.1: Test Full Backup Execution & Clean-Environment (`env -i`) Execution
**Run on:** Vault server (`root`)

```bash
# 1. Run backup interactively
/usr/local/bin/vault-daily-backup.sh

# 2. Wait 2 seconds and test in an empty environment (simulating cron)
sleep 2
env -i PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin" /usr/local/bin/vault-daily-backup.sh
```

### Step 7.2: Verify Local Files, S3 Objects, Logs & Email Delivery
**Run on:** Vault server (`root`)

```bash
source /etc/vault.d/backup-s3.env

# 1. Verify local files in /opt
ls -lh /opt/vault-backup-* | tail -n 10

# 2. Verify S3 bucket objects
aws s3 ls "s3://${S3_BUCKET_NAME}/${S3_PREFIX}/" --recursive | tail -n 10

# 3. Verify backup.log and msmtp.log
tail -n 10 /var/log/vault/backup.log
tail -n 5 /var/log/vault/msmtp.log
```

**Expected Output:**
```text
[2026-11-18 11:20:01 +06] Starting ABC Company Vault Backup (vault-backup-20261118_112001.tar.gz)...
[2026-11-18 11:20:03 +06] [INFO] Local backup created: /opt/vault-backup-20261118_112001.tar.gz (178MiB (186432110 bytes)) and /opt/vault-backup-20261118_112001.tar.gz.enc (178MiB (186432128 bytes))
[2026-11-18 11:20:09 +06] [INFO] SUCCESS - Verified 5 files in s3://<S3_BUCKET_NAME>/<S3_PREFIX>/2026-11-18/ (vault-backup-20261118_112001.tar.gz: 186432110 bytes, vault-backup-20261118_112001.tar.gz.enc: 186432128 bytes)
[2026-11-18 11:20:09 +06] [SUCCESS] Backup verified locally and in S3: /opt/vault-backup-20261118_112001.tar.gz (160832 byte snapshot, Raft Index 245)
[2026-11-18 11:20:11 +06] [INFO] Notification email (SUCCESS) sent to <ALERT_EMAIL>.
```

---

## 8. Troubleshooting Reference

| Common Error / Symptom | Root Cause | Exact Fix |
| :--- | :--- | :--- |
| `[ERROR] Vault at https://... is sealed or unreachable (sealed=true)` | Vault is currently sealed (e.g., after a reboot). | Unseal Vault using 3 of your 5 Shamir Unseal Keys (`vault operator unseal` $\times 3$) and re-run `/usr/local/bin/vault-daily-backup.sh`. |
| `AppRole authentication failed for backup-agent` | The `backup-agent` Role ID or Secret ID in `/etc/vault.d/backup-approle.env` is stale. | Log in as `vaultadmin` (`vault login -method=userpass username=vaultadmin`) and run `/usr/local/bin/vault-daily-backup.sh` once; the script automatically self-heals `/etc/vault.d/backup-approle.env`. |
| `aws s3 cp failed ... An error occurred (AccessDenied)` | The IAM user lacks `s3:PutObject`, `s3:GetObject`, or `s3:ListBucket` on `<S3_BUCKET_NAME>`, or credentials in `/etc/vault.d/backup-s3.env` are incorrect. | Verify the IAM policy in **Section 2, Step 2.1** is attached to the IAM user and verify `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in `/etc/vault.d/backup-s3.env`. |
| `Failed to send backup notification email ... authentication failed (status 535)` | Incorrect `<SMTP_USER>` or `<SMTP_PASSWORD>`, or your email provider requires an App Password when 2FA is enabled. | Generate a dedicated 16-character App Password in your email account, update `password` in `/etc/msmtprc`, and re-test using **Section 4, Step 4.2**. |
| `msmtp: /etc/msmtprc: must have no more than user read/write permissions` | Permissions on `/etc/msmtprc` are too open. | Run `chown root:root /etc/msmtprc && chmod 600 /etc/msmtprc`. |
