# HashiCorp Vault — Complete Disaster Recovery & Restoration Runbook (Local & S3)

**Document ID:** `VAULT-DR-2026`  
**Organization:** ABC Company  
**Recovery Server Hostname:** `vault-server`  
**Pinned Vault Version:** Package `2.2.2-1` | Binary `Vault v2.2.2` (`Build SHA: c56e7e670bd8c79104c27b6c10138226538a6db2`)  
**TLS Certificate Validity:** 5 Years (`1825` days)  
**Recovery Sources Covered:**  
1. **Option A:** Restore from Local Backup Archive (`vault-backup-YYYYMMDD_HHMMSS.tar.gz`)  
2. **Option B:** Restore from AWS S3 Bucket (`s3://<S3_BUCKET_NAME>/<S3_PREFIX>/<YYYY-MM-DD>/`)  
**Recovery Model:** On-Demand Fresh Ubuntu Server Provisioning (Works with Any IP Address)

---

## 1. Assumptions & Placeholder Reference

### 1.1 Assumptions
1. Your original Vault server (`vault-server`) is unavailable or destroyed, and you have provisioned a fresh Ubuntu Server 24.04 / 26.04 LTS (`x86_64`) machine as the **Recovery server**.
2. To prevent split-brain conflicts, the old Vault server is powered off or its `vault` service is stopped (`systemctl stop vault vault-password-gate.service`).
3. You have at least **3 of the 5 original Shamir Unseal Keys** and the `vaultadmin` password.
4. You have the **backup encryption key** (`<BACKUP_ENCRYPTION_KEY>`) saved in your password manager. See **Section 1.3** for exactly where to get it. Backups in S3 are stored in date folders: `s3://<S3_BUCKET_NAME>/<S3_PREFIX>/<YYYY-MM-DD>/`.

### 1.2 Placeholder Reference Table

| Placeholder | Description | Example Value |
| :--- | :--- | :--- |
| `<CORP_SUBNET_CIDR>` | Corporate LAN subnet allowed to access Vault ports `8200`/`8201` | `192.168.56.0/24` |
| `<RECOVERY_SERVER_IP>` | IPv4 address of the newly provisioned Recovery server | `192.168.56.105` |
| `<BACKUP_TIMESTAMP>` | Timestamp portion (`YYYYMMDD_HHMMSS`) of the backup to restore | `20261118_140001` |
| `<S3_BUCKET_NAME>` | Name of the AWS S3 bucket containing Vault backups (bucket name only, **no slash**) | `abc-company-vault-dr-backups` |
| `<S3_PREFIX>` | Folder inside the bucket that holds the date folders (no leading or trailing slash) | `vault-backups` |
| `<AWS_REGION>` | AWS region of `<S3_BUCKET_NAME>` | `ap-southeast-1` |
| `<AWS_ACCESS_KEY_ID>` | IAM access key ID with read access to `<S3_BUCKET_NAME>` | `AKIAIOSFODNN7EXAMPLE` |
| `<AWS_SECRET_ACCESS_KEY>` | IAM secret access key with read access to `<S3_BUCKET_NAME>` | `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY` |
| `<BACKUP_ENCRYPTION_KEY>` | The 44-character Base64 key from `/etc/vault.d/backup-encryption.key` on the original server (saved in your password manager). Used to decrypt `.tar.gz.enc`. See Section 1.3 | `AbCdEfGhIjKlMnOpQrStUvWxYz0123456789+/AbCd=` (fake example) |

### 1.3 How to Get `<BACKUP_ENCRYPTION_KEY>`

Every `.tar.gz.enc` backup is encrypted with **one** 44-character Base64 key. It was created once on the original Vault server (`02_vault_backup_setup.md`, Step 5.1) and lives in the file `/etc/vault.d/backup-encryption.key`.

> **IMPORTANT:** The key is **not stored inside any backup or in S3**. If you lose it, the `.tar.gz.enc` files can never be decrypted. Get it from the first source below that is available to you.

**Source 1 (normal case): Your password manager**

Open the entry where you saved the key during the backup setup (named for example `Vault Backup Encryption Key`, stored next to the 5 Shamir Unseal Keys). Copy the 44-character value. It looks like `AbCdEfGhIjKlMnOpQrStUvWxYz0123456789+/AbCd=` and always ends with `=`.

**Source 2: The original Vault server (only if it is still reachable)**

**Run on:** Original Vault server (`root`)

```bash
cat /etc/vault.d/backup-encryption.key
```

**Expected Output:** one line of 44 characters ending in `=`.

**Source 3: Neither is available**

The `.tar.gz.enc` files cannot be decrypted. Use the plain `.tar.gz` archive from the same S3 date folder instead (see the `bad decrypt` row in **Section 8, Troubleshooting**).

**One-time safety step (do this now, on the original Vault server, while it is healthy):**

**Run on:** Original Vault server (`root`)

```bash
cat /etc/vault.d/backup-encryption.key
sha256sum /etc/vault.d/backup-encryption.key | cut -c1-16
```

Save **both** lines in your password manager: the key, and the 16-character fingerprint printed on the second line. During recovery, **Step 3.2.2** compares the fingerprint so you know the key was copied correctly.

---

## 2. Stage 1: Prepare the Newly Provisioned Recovery Server

### Step 2.1: Detect `NEW_VAULT_IP`, Configure Hostname, Timezone, Packages, AWS CLI & Firewall
**Run on:** Recovery server (`root`). If you are not root yet, first run `sudo su` on its own line, then paste the block below.

```bash
# 1. Dynamically detect the Recovery server's IPv4 address and active subnet CIDR
NEW_VAULT_IP=$(ip -4 route get 1.1.1.1 | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -n 1)
ACTIVE_CIDR=$(ip -o -f inet route show proto kernel scope link | awk '{print $1}' | head -n 1)
NEW_VAULT_HOSTNAME="vault-server"
CORP_SUBNET_CIDR="<CORP_SUBNET_CIDR>"

echo "Detected NEW_VAULT_IP : $NEW_VAULT_IP"
echo "Detected ACTIVE_CIDR  : $ACTIVE_CIDR"

# 2. Configure hostname and /etc/hosts without 127.0.1.1
hostnamectl set-hostname "$NEW_VAULT_HOSTNAME"
sed -i "/${NEW_VAULT_HOSTNAME}/d" /etc/hosts
sed -i '/^127\.0\.1\.1/d' /etc/hosts
echo "${NEW_VAULT_IP} ${NEW_VAULT_HOSTNAME}" >> /etc/hosts

# 3. Set timezone to Asia/Dhaka, fix the clock from the AWS server time, and install required system packages + msmtp
timedatectl set-timezone Asia/Dhaka
date -s "$(curl -sI https://aws.amazon.com | grep -i '^date:' | cut -d' ' -f2-)"
export DEBIAN_FRONTEND=noninteractive
apt-get update
apt-get -o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confold" upgrade -y
apt-get install -y curl gpg lsb-release jq openssl ufw cron rsync qrencode ca-certificates unzip msmtp msmtp-mta chrony
systemctl enable --now chrony
chronyc makestep

# 4. Install AWS CLI v2 for S3 restoration and ongoing daily S3 backups
cd /tmp
curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip -q -o awscliv2.zip
./aws/install --update
rm -rf /tmp/aws /tmp/awscliv2.zip
cd /root

# 5. Configure UFW firewall
ufw allow in on lo
ufw allow 22/tcp
ufw allow from 127.0.0.1 to any port 8200 proto tcp
ufw allow from 127.0.0.1 to any port 8201 proto tcp
ufw allow from "$CORP_SUBNET_CIDR" to any port 8200 proto tcp
ufw allow from "$CORP_SUBNET_CIDR" to any port 8201 proto tcp
if [ -n "$ACTIVE_CIDR" ] && [ "$ACTIVE_CIDR" != "$CORP_SUBNET_CIDR" ]; then
  ufw allow from "$ACTIVE_CIDR" to any port 8200 proto tcp
  ufw allow from "$ACTIVE_CIDR" to any port 8201 proto tcp
fi
ufw --force enable
systemctl enable --now cron
```

### Step 2.2: Verify Recovery Server Preparation
**Run on:** Recovery server (`root`)

```bash
echo "Hostname : $(hostname) | FQDN : $(hostname -f)"
timedatectl show -p Timezone --value
timedatectl show -p NTPSynchronized --value
aws --version
ufw status numbered
```

**Expected Output:**
```text
Hostname : vault-server | FQDN : vault-server
Asia/Dhaka
yes
aws-cli/2.x.x Python/3.x.x Linux/...
Status: active
```

---

## 3. Stage 2: Obtain the Backup Archive (Choose Option A: Local OR Option B: AWS S3)

Follow **Section 3.1 (Option A)** if restoring from a local backup file, OR **Section 3.2 (Option B)** if restoring from AWS S3.

---

### 3.1 Option A: Restore from Local Backup

#### Step 3.1.1: Copy Local Backup Files to the Recovery Server
**Run on:** Admin workstation (or source machine holding the local backup files)

```bash
BACKUP_PREFIX="vault-backup-<BACKUP_TIMESTAMP>"
RECOVERY_SERVER_IP="<RECOVERY_SERVER_IP>"

scp \
  "${BACKUP_PREFIX}.tar.gz" \
  "${BACKUP_PREFIX}.tar.gz.sha256" \
  "${BACKUP_PREFIX}.manifest.json" \
  "ubuntu@${RECOVERY_SERVER_IP}:/tmp/"
```

#### Step 3.1.2: Move Local Backup Files to `/opt/` and Verify SHA-256 Checksum
**Run on:** Recovery server (`root`)

```bash
mv -f /tmp/vault-backup-* /opt/
cd /opt

LATEST_ARCHIVE=$(ls -1t /opt/vault-backup-*.tar.gz | head -n 1)
LATEST_SHA="${LATEST_ARCHIVE}.sha256"
echo "Selected local backup archive: $LATEST_ARCHIVE"

(cd /opt && sha256sum -c "$LATEST_SHA")
```

**Expected Output:**
```text
Selected local backup archive: /opt/vault-backup-20261118_140001.tar.gz
vault-backup-20261118_140001.tar.gz: OK
```

---

### 3.2 Option B: Restore from AWS S3 Bucket

#### Step 3.2.1: Configure AWS Credentials and List the Backup Dates in S3
**Run on:** Recovery server (`root`)

```bash
mkdir -p /etc/vault.d
chmod 750 /etc/vault.d

export AWS_ACCESS_KEY_ID="<AWS_ACCESS_KEY_ID>"
export AWS_SECRET_ACCESS_KEY="<AWS_SECRET_ACCESS_KEY>"
export AWS_DEFAULT_REGION="<AWS_REGION>"
export S3_BUCKET_NAME="<S3_BUCKET_NAME>"
export S3_PREFIX="<S3_PREFIX>"

# List the backup date folders stored in S3
aws s3 ls "s3://${S3_BUCKET_NAME}/${S3_PREFIX}/"
```

**Expected Output:**
```text
                           PRE 2026-11-17/
                           PRE 2026-11-18/
```

#### Step 3.2.2: Save the Backup Encryption Key and Verify It
**Run on:** Recovery server (`root`). Replace `<BACKUP_ENCRYPTION_KEY>` with the key from **Section 1.3** (keep the single quotes).

```bash
printf '%s\n' '<BACKUP_ENCRYPTION_KEY>' > /etc/vault.d/backup-encryption.key
chown root:root /etc/vault.d/backup-encryption.key
chmod 600 /etc/vault.d/backup-encryption.key
history -c
```

**Verify the key (run on the Recovery server as `root`):**

```bash
tr -d '\n' < /etc/vault.d/backup-encryption.key | wc -c
sha256sum /etc/vault.d/backup-encryption.key | cut -c1-16
```

**Expected Output:**
```text
44
<the same 16-character fingerprint you saved in your password manager>
```

If the length is not `44` or the fingerprint does not match, the key was copied incorrectly. Re-copy it from the password manager and run this step again before continuing.

#### Step 3.2.3: Download the Latest Backup from S3, Verify Checksums & Decrypt `.tar.gz.enc`
**Run on:** Recovery server (`root`)

```bash
cd /opt

# Find the latest date folder, then the latest encrypted backup inside it
RESTORE_DATE=$(aws s3 ls "s3://${S3_BUCKET_NAME}/${S3_PREFIX}/" | awk '/PRE/{print $2}' | tr -d '/' | sort | tail -n 1)
LATEST_ENC_KEY=$(aws s3 ls "s3://${S3_BUCKET_NAME}/${S3_PREFIX}/${RESTORE_DATE}/" | awk '{print $4}' | grep '^vault-backup-.*\.tar\.gz\.enc$' | sort | tail -n 1)
BACKUP_BASE="${LATEST_ENC_KEY%.tar.gz.enc}"
echo "Downloading backup set from S3: ${RESTORE_DATE}/${BACKUP_BASE}"

# 1. Download the encrypted archive, checksums, and manifest into /opt
aws s3 cp "s3://${S3_BUCKET_NAME}/${S3_PREFIX}/${RESTORE_DATE}/${BACKUP_BASE}.tar.gz.enc" "/opt/${BACKUP_BASE}.tar.gz.enc"
aws s3 cp "s3://${S3_BUCKET_NAME}/${S3_PREFIX}/${RESTORE_DATE}/${BACKUP_BASE}.tar.gz.enc.sha256" "/opt/${BACKUP_BASE}.tar.gz.enc.sha256"
aws s3 cp "s3://${S3_BUCKET_NAME}/${S3_PREFIX}/${RESTORE_DATE}/${BACKUP_BASE}.tar.gz.sha256" "/opt/${BACKUP_BASE}.tar.gz.sha256"
aws s3 cp "s3://${S3_BUCKET_NAME}/${S3_PREFIX}/${RESTORE_DATE}/${BACKUP_BASE}.manifest.json" "/opt/${BACKUP_BASE}.manifest.json"

# 2. Verify SHA-256 checksum of the downloaded .tar.gz.enc file
(cd /opt && sha256sum -c "/opt/${BACKUP_BASE}.tar.gz.enc.sha256")

# 3. Decrypt .tar.gz.enc into .tar.gz using /etc/vault.d/backup-encryption.key
openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 \
  -in "/opt/${BACKUP_BASE}.tar.gz.enc" \
  -out "/opt/${BACKUP_BASE}.tar.gz" \
  -pass file:/etc/vault.d/backup-encryption.key

# 4. Verify SHA-256 checksum of the decrypted .tar.gz archive
(cd /opt && sha256sum -c "/opt/${BACKUP_BASE}.tar.gz.sha256")
```

**Expected Output:**
```text
Downloading backup set from S3: 2026-11-18/vault-backup-20261118_140001
vault-backup-20261118_140001.tar.gz.enc: OK
vault-backup-20261118_140001.tar.gz: OK
```

To restore an older date instead of the latest, change the `RESTORE_DATE=` line to `RESTORE_DATE="2026-11-17"` and run the rest unchanged.

---

## 4. Stage 3: Extract Backup Archive & Install Exact Vault Version (`2.2.2-1`)

### Step 4.1: Extract the Backup Archive and Verify the Raft Snapshot
**Run on:** Recovery server (`root`)

```bash
cd /opt
LATEST_ARCHIVE=$(ls -1t /opt/vault-backup-*.tar.gz | head -n 1)
echo "Extracting archive: $LATEST_ARCHIVE"

# 1. Extract archive into /opt/vault-restore-stage
RESTORE_STAGE="/opt/vault-restore-stage"
rm -rf "$RESTORE_STAGE"
mkdir -p "$RESTORE_STAGE"
chmod 700 "$RESTORE_STAGE"
tar -xzf "$LATEST_ARCHIVE" -C "$RESTORE_STAGE"

# 2. Verify Raft snapshot SHA-256 against manifest.json
MANIFEST_SNAP_SHA=$(jq -r '.snapshot.sha256' "${RESTORE_STAGE}/manifest.json")
ACTUAL_SNAP_SHA=$(sha256sum "${RESTORE_STAGE}/vault-raft.snap" | awk '{print $1}')
if [ "$MANIFEST_SNAP_SHA" == "$ACTUAL_SNAP_SHA" ]; then
  echo "[OK] Snapshot SHA-256 matches manifest ($ACTUAL_SNAP_SHA)"
else
  echo "[FATAL] Snapshot SHA-256 mismatch! Expected $MANIFEST_SNAP_SHA, got $ACTUAL_SNAP_SHA. STOP: do not continue with this backup."
fi
```

**Expected Output:**
```text
Extracting archive: /opt/vault-backup-20261118_140001.tar.gz
[OK] Snapshot SHA-256 matches manifest (<64-character hash>)
```

If you see `[FATAL]`, stop and restore from a different backup date.

### Step 4.2: Install the Exact Vault Version (`2.2.2-1`)
**Run on:** Recovery server (`root`)

```bash
RESTORE_STAGE="/opt/vault-restore-stage"

REQUIRED_DEB_VER=$(jq -r '.vault.deb_package_version' "${RESTORE_STAGE}/manifest.json")
CACHED_DEB=$(find "${RESTORE_STAGE}/system_files/opt/vault-pkg-cache" -name "vault_${REQUIRED_DEB_VER}_*.deb" 2>/dev/null | head -n 1 || true)

apt-mark unhold vault 2>/dev/null || true
if [ -n "$CACHED_DEB" ] && [ -f "$CACHED_DEB" ]; then
  echo "[INFO] Installing exact Vault package from backup cache: $CACHED_DEB"
  dpkg -i "$CACHED_DEB" || apt-get install -f -y
else
  echo "[INFO] Installing exact Vault package (${REQUIRED_DEB_VER}) from HashiCorp APT repository..."
  curl -fsSL https://apt.releases.hashicorp.com/gpg | gpg --dearmor --yes -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
  echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" > /etc/apt/sources.list.d/hashicorp.list
  apt-get update
  apt-get -o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confold" install -y "vault=${REQUIRED_DEB_VER}"
fi
apt-mark hold vault
systemctl stop vault || true
```

### Step 4.3: Verify Installed Vault Binary Matches Manifest
**Run on:** Recovery server (`root`)

```bash
vault version
echo "Installed Binary SHA256 : $(sha256sum /usr/bin/vault | awk '{print $1}')"
echo "Manifest Binary SHA256  : $(jq -r '.vault.binary_sha256' /opt/vault-restore-stage/manifest.json)"
```

**Expected Output:**
```text
Vault v2.2.2 (c56e7e670bd8c79104c27b6c10138226538a6db2), built 2026-11-11T13:53:02Z
Installed Binary SHA256 : <MATCHING_SHA256>
Manifest Binary SHA256  : <MATCHING_SHA256>
```

---

## 5. Stage 4: Restore System Files, Restore/Generate 5-Year TLS Certificate & Start Vault

### Step 5.1: Restore OS Scripts, S3 & Email Configs, and 5-Year TLS Certificate
**Run on:** Recovery server (`root`)

```bash
NEW_VAULT_IP=$(ip -4 route get 1.1.1.1 | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -n 1)
SOURCE_IP=$(jq -r '.source_ip' /opt/vault-restore-stage/manifest.json)
RESTORE_STAGE="/opt/vault-restore-stage"

systemctl stop vault vault-password-gate.service 2>/dev/null || true

# 1. Restore custom scripts, systemd service, cron job, S3/email configs, pkg cache, and onboarding files
cp -f "${RESTORE_STAGE}/system_files/usr/local/bin/"* /usr/local/bin/
chown root:root /usr/local/bin/*
chmod 755 /usr/local/bin/create-vault-user /usr/local/bin/vault-change-password
chmod 700 /usr/local/bin/vault-password-gate-watcher.sh /usr/local/bin/vault-daily-backup.sh /usr/local/bin/vault-renew-tls.sh 2>/dev/null || true

cp -f "${RESTORE_STAGE}/system_files/etc/systemd/system/vault-password-gate.service" /etc/systemd/system/
systemctl daemon-reload

if [ -f "${RESTORE_STAGE}/system_files/etc/vault.d/backup-s3.env" ]; then
  cp -f "${RESTORE_STAGE}/system_files/etc/vault.d/backup-s3.env" /etc/vault.d/backup-s3.env
  chown root:root /etc/vault.d/backup-s3.env
  chmod 600 /etc/vault.d/backup-s3.env
fi

if [ -f "${RESTORE_STAGE}/system_files/etc/msmtprc" ]; then
  cp -f "${RESTORE_STAGE}/system_files/etc/msmtprc" /etc/msmtprc
  chown root:root /etc/msmtprc
  chmod 600 /etc/msmtprc
fi

if [ -f "${RESTORE_STAGE}/system_files/etc/cron.d/vault-daily-backup" ]; then
  cp -f "${RESTORE_STAGE}/system_files/etc/cron.d/vault-daily-backup" /etc/cron.d/vault-daily-backup
  chmod 644 /etc/cron.d/vault-daily-backup
  systemctl restart cron
fi

mkdir -p /opt/vault-onboarding /opt/vault-pkg-cache
[ -d "${RESTORE_STAGE}/system_files/opt/vault-onboarding" ] && cp -rf "${RESTORE_STAGE}/system_files/opt/vault-onboarding/"* /opt/vault-onboarding/ 2>/dev/null || true
[ -d "${RESTORE_STAGE}/system_files/opt/vault-pkg-cache" ] && cp -rf "${RESTORE_STAGE}/system_files/opt/vault-pkg-cache/"* /opt/vault-pkg-cache/ 2>/dev/null || true
chown -R root:root /opt/vault-onboarding /opt/vault-pkg-cache
chmod 750 /opt/vault-onboarding /opt/vault-pkg-cache

# 2. Prepare clean Raft data directory and Audit Log directory
rm -rf /opt/vault/data/*
mkdir -p /opt/vault/data /var/log/vault /etc/vault.d/tls
touch /var/log/vault/audit.log /var/log/vault/msmtp.log
chown -R vault:vault /opt/vault/data /var/log/vault
chown root:root /var/log/vault/msmtp.log
chmod 750 /opt/vault/data /var/log/vault
chmod 640 /var/log/vault/audit.log
chmod 600 /var/log/vault/msmtp.log

# 3. Restore backed-up TLS certificate if IP is unchanged, or generate a new 5-year (1825 days) TLS certificate if NEW_VAULT_IP changed
if [ "$NEW_VAULT_IP" == "$SOURCE_IP" ] && [ -f "${RESTORE_STAGE}/system_files/etc/vault.d/tls/vault.crt" ]; then
  echo "[INFO] Recovery server IP ($NEW_VAULT_IP) matches original IP. Restoring backed-up TLS certificate..."
  cp -f "${RESTORE_STAGE}/system_files/etc/vault.d/tls/vault.crt" /etc/vault.d/tls/vault.crt
  cp -f "${RESTORE_STAGE}/system_files/etc/vault.d/tls/vault.key" /etc/vault.d/tls/vault.key
else
  echo "[INFO] Generating 5-year (1825 days) TLS certificate for NEW_VAULT_IP ($NEW_VAULT_IP)..."
  openssl req -x509 -newkey rsa:4096 -sha256 -days 1825 -nodes \
    -keyout /etc/vault.d/tls/vault.key \
    -out /etc/vault.d/tls/vault.crt \
    -subj "/CN=vault-server" \
    -addext "subjectAltName=DNS:vault-server,DNS:localhost,IP:${NEW_VAULT_IP},IP:127.0.0.1"
fi

chown -R vault:vault /etc/vault.d/tls
chmod 750 /etc/vault.d/tls
chmod 600 /etc/vault.d/tls/vault.key
chmod 644 /etc/vault.d/tls/vault.crt
cp -f /etc/vault.d/tls/vault.crt /usr/local/share/ca-certificates/vault-server.crt
update-ca-certificates

# 4. Write /etc/vault.d/vault.hcl for NEW_VAULT_IP
cat <<EOF > /etc/vault.d/vault.hcl
ui = true
disable_mlock = true

api_addr     = "https://${NEW_VAULT_IP}:8200"
cluster_addr = "https://${NEW_VAULT_IP}:8201"

storage "raft" {
  path    = "/opt/vault/data"
  node_id = "vault-01"
}

listener "tcp" {
  address         = "0.0.0.0:8200"
  cluster_address = "${NEW_VAULT_IP}:8201"
  tls_cert_file   = "/etc/vault.d/tls/vault.crt"
  tls_key_file    = "/etc/vault.d/tls/vault.key"
}
EOF

chown vault:vault /etc/vault.d/vault.hcl
chmod 640 /etc/vault.d/vault.hcl

export VAULT_ADDR="https://${NEW_VAULT_IP}:8200"
export VAULT_CACERT="/etc/vault.d/tls/vault.crt"

cat <<EOF > /etc/profile.d/vault.sh
export VAULT_ADDR="https://${NEW_VAULT_IP}:8200"
export VAULT_CACERT="/etc/vault.d/tls/vault.crt"
EOF
chmod 644 /etc/profile.d/vault.sh

for RC_FILE in /root/.bashrc /home/ubuntu/.bashrc; do
  if [ -f "$RC_FILE" ]; then
    sed -i '/VAULT_ADDR/d;/VAULT_CACERT/d;/VAULT_TOKEN/d' "$RC_FILE"
    echo "export VAULT_ADDR=\"https://${NEW_VAULT_IP}:8200\"" >> "$RC_FILE"
    echo 'export VAULT_CACERT="/etc/vault.d/tls/vault.crt"' >> "$RC_FILE"
  fi
done

# 5. Start Vault and wait until port 8200 is actively listening
systemctl enable --now vault
for i in $(seq 1 20); do
  if curl --cacert "$VAULT_CACERT" -s -o /dev/null "${VAULT_ADDR}/v1/sys/health"; then
    echo "[OK] Vault API is online at ${VAULT_ADDR}"
    break
  fi
  sleep 1
done
```

### Step 5.2: Verify Restored TLS Certificate Expiry Date & SANs
**Run on:** Recovery server (`root`)

```bash
ls -l /etc/vault.d/tls/vault.crt /etc/vault.d/tls/vault.key
openssl x509 -in /etc/vault.d/tls/vault.crt -noout -subject -dates -ext subjectAltName
```

**Expected Output:**
```text
-rw-r--r-- 1 vault vault 2045 Nov 18 14:15 /etc/vault.d/tls/vault.crt
-rw------- 1 vault vault 3272 Nov 18 14:15 /etc/vault.d/tls/vault.key
subject=CN = vault-server
notBefore=Nov 18 08:15:00 2026 GMT
notAfter=Nov 17 08:15:00 2031 GMT
X509v3 Subject Alternative Name:
    DNS:vault-server, DNS:localhost, IP Address:<RECOVERY_SERVER_IP>, IP Address:127.0.0.1
```

---

## 6. Stage 5: Restore the Raft Snapshot & Unseal with Original Shamir Keys

### Step 6.1: Temporary Init and Force Snapshot Restore
**Run on:** Recovery server (`root`)

```bash
export VAULT_ADDR=$(sed -n 's/^[[:space:]]*api_addr[[:space:]]*=[[:space:]]*"\([^"]*\)".*/\1/p' /etc/vault.d/vault.hcl | head -n 1)
export VAULT_CACERT="/etc/vault.d/tls/vault.crt"

# 1. Temporarily initialize the blank Vault instance so the Raft engine starts
TEMP_INIT=$(vault operator init -key-shares=1 -key-threshold=1 -format=json)
TEMP_UNSEAL_KEY=$(echo "$TEMP_INIT" | jq -r '.unseal_keys_b64[0]')
TEMP_ROOT_TOKEN=$(echo "$TEMP_INIT" | jq -r '.root_token')

vault operator unseal "$TEMP_UNSEAL_KEY" >/dev/null

# 2. Force-restore the backed-up Raft snapshot
VAULT_TOKEN="$TEMP_ROOT_TOKEN" vault operator raft snapshot restore -force /opt/vault-restore-stage/vault-raft.snap

unset TEMP_INIT TEMP_UNSEAL_KEY TEMP_ROOT_TOKEN
rm -f /root/.vault-token

# 3. Restart Vault and wait for port 8200
systemctl restart vault
for i in $(seq 1 20); do
  if curl --cacert "$VAULT_CACERT" -s -o /dev/null "${VAULT_ADDR}/v1/sys/health"; then
    echo "[OK] Restored Vault instance is listening on ${VAULT_ADDR}"
    break
  fi
  sleep 1
done
```

**Expected Output:**
```text
[OK] Restored Vault instance is listening on https://<RECOVERY_SERVER_IP>:8200
```

### Step 6.2: Unseal with 3 of the 5 ORIGINAL Shamir Keys

> **READ BEFORE YOU START:**
> * Run the three commands below **one at a time**, each in its own paste. Never paste them together.
> * **Copy the key first, then run the command**, then paste the key at the hidden prompt (nothing is shown while you paste). Do not click on another window while the prompt is waiting, because some terminals then type a stray character (`^[[O`) into the prompt and Vault rejects it.
> * Use 3 different keys from your password manager. These are the ORIGINAL keys, not any temporary key.

**Run on:** Recovery server (`root`). Unseal command 1 of 3:

```bash
vault operator unseal
```

**Run on:** Recovery server (`root`). Unseal command 2 of 3:

```bash
vault operator unseal
```

**Run on:** Recovery server (`root`). Unseal command 3 of 3:

```bash
vault operator unseal
```

**Expected Output (after the 3rd key):**
```text
Sealed                  false
```

### Step 6.3: Verify Unseal & Restored Raft Index
**Run on:** Recovery server (`root`)

```bash
vault status
```

**Expected Output:**
```text
Key                     Value
---                     -----
Seal Type               shamir
Initialized             true
Sealed                  false
Total Shares            5
Threshold               3
Version                 2.2.2
Storage Type            raft
HA Mode                 active
```

---

## 7. Stage 6: Refresh AppRole `.env` Files & Complete Full Verification

### Step 7.1: Log In as `vaultadmin`
**Run on:** Recovery server (`root`). Run this alone; it asks for the `vaultadmin` password at a hidden prompt.

```bash
export VAULT_ADDR=$(sed -n 's/^[[:space:]]*api_addr[[:space:]]*=[[:space:]]*"\([^"]*\)".*/\1/p' /etc/vault.d/vault.hcl | head -n 1)
export VAULT_CACERT="/etc/vault.d/tls/vault.crt"
vault login -method=userpass username=vaultadmin
```

**Expected Output:**
```text
Success! You are now authenticated.
```

### Step 7.2: Refresh Local `.env` Files
**Run on:** Recovery server (`root`, authenticated as `vaultadmin`)

```bash
# 1. Refresh /etc/vault.d/mfa-config.env
MFA_METHOD_ID=$(vault list -format=json identity/mfa/method/totp 2>/dev/null | jq -r 'if type=="array" then .[0] // empty else empty end')
MFA_GROUP_ID=$(vault read -field=id identity/group/name/mfa-enforced-users 2>/dev/null)

cat <<EOF > /etc/vault.d/mfa-config.env
MFA_METHOD_ID="$MFA_METHOD_ID"
MFA_GROUP_ID="$MFA_GROUP_ID"
EOF

# 2. Refresh /etc/vault.d/password-gate-approle.env
PG_ROLE_ID=$(vault read -field=role_id auth/approle/role/password-gate-agent/role-id)
PG_SECRET_ID=$(vault write -f -field=secret_id auth/approle/role/password-gate-agent/secret-id)

cat <<EOF > /etc/vault.d/password-gate-approle.env
VAULT_ADDR="$VAULT_ADDR"
VAULT_CACERT="$VAULT_CACERT"
PG_ROLE_ID="$PG_ROLE_ID"
PG_SECRET_ID="$PG_SECRET_ID"
EOF

# 3. Refresh /etc/vault.d/backup-approle.env
ROLE_ID=$(vault read -field=role_id auth/approle/role/backup-agent/role-id)
SECRET_ID=$(vault write -f -field=secret_id auth/approle/role/backup-agent/secret-id)

cat <<EOF > /etc/vault.d/backup-approle.env
VAULT_ADDR="$VAULT_ADDR"
VAULT_CACERT="$VAULT_CACERT"
APPROLE_ROLE_ID="$ROLE_ID"
APPROLE_SECRET_ID="$SECRET_ID"
EOF

chmod 600 /etc/vault.d/mfa-config.env /etc/vault.d/password-gate-approle.env /etc/vault.d/backup-approle.env
chown root:root /etc/vault.d/mfa-config.env /etc/vault.d/password-gate-approle.env /etc/vault.d/backup-approle.env

# 4. Enable and start vault-password-gate.service and remove temporary staging directory
systemctl daemon-reload
systemctl enable --now vault-password-gate.service
rm -rf /opt/vault-restore-stage
```

### Step 7.3: Make Sure the Backup Job Has Everything It Needs
The daily backup script needs the encryption key, the `S3_PREFIX` variable, and the version of the script that uploads to date folders. Check all three.

**Run on:** Recovery server (`root`)

```bash
# 1. Encryption key present? (Option A restores do not have it yet)
[ -s /etc/vault.d/backup-encryption.key ] && echo "[OK] backup-encryption.key present" || echo "[MISSING] backup-encryption.key"

# 2. Make sure S3_PREFIX exists in backup-s3.env (older backups may not have it)
grep -Eq '^(export )?S3_PREFIX=' /etc/vault.d/backup-s3.env || echo 'export S3_PREFIX="<S3_PREFIX>"' >> /etc/vault.d/backup-s3.env
grep -n 'S3_BUCKET_NAME\|S3_PREFIX' /etc/vault.d/backup-s3.env

# 3. Backup script is the date-folder version?
grep -c 'S3_DATE_DIR' /usr/local/bin/vault-daily-backup.sh
```

**Expected Output:**
```text
[OK] backup-encryption.key present
S3_BUCKET_NAME="<S3_BUCKET_NAME>"
S3_PREFIX="<S3_PREFIX>"
<a number greater than 0>
```

- If you see `[MISSING] backup-encryption.key`, run **Step 3.2.2** now (it only needs the key from Section 1.3).
- If the last number is `0`, the restored script is an older version. Re-install the current script from the backup runbook (`02_vault_backup_setup.md`, **Step 5.2**).
- `S3_BUCKET_NAME` must be the bucket name only, with no slash.

### Step 7.4: Verify Restored Secrets, Policies, Users, TLS Expiry, Web UI & S3/Email Backup
**Run on:** Recovery server (`root`, authenticated as `vaultadmin`)

```bash
export VAULT_ADDR=$(sed -n 's/^[[:space:]]*api_addr[[:space:]]*=[[:space:]]*"\([^"]*\)".*/\1/p' /etc/vault.d/vault.hcl | head -n 1)
export VAULT_CACERT="/etc/vault.d/tls/vault.crt"

# 1. Verify all 6 KV-v2 top-level directories
vault kv list -mount=myvault

# 2. Verify all 11 ACL policies
vault policy list

# 3. Verify restored users and MFA enforcement
create-vault-user --list
vault read identity/mfa/login-enforcement/mfa-enforcement

# 4. Verify live HTTPS TLS certificate expiry date (5 years) and Web UI HTTP 200 response
echo | openssl s_client -connect 127.0.0.1:8200 -CAfile /etc/vault.d/tls/vault.crt 2>/dev/null | openssl x509 -noout -dates -ext subjectAltName
curl --cacert "$VAULT_CACERT" -s -o /dev/null -w "Web UI HTTP Status: %{http_code}\n" "${VAULT_ADDR}/ui/"

# 5. Test end-to-end backup + S3 upload (date folder) + email alert on the recovered server
env -i PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin" /usr/local/bin/vault-daily-backup.sh
```

**Expected Output:**
```text
Keys
----
assigned/
devices/
devops/
personal-vault/
private-channel/
shared/
notBefore=Nov 18 08:15:00 2026 GMT
notAfter=Nov 17 08:15:00 2031 GMT
X509v3 Subject Alternative Name:
    DNS:vault-server, DNS:localhost, IP Address:<RECOVERY_SERVER_IP>, IP Address:127.0.0.1
Web UI HTTP Status: 200
[2026-11-18 14:22:09 +06] [INFO] SUCCESS - Verified 5 files in s3://<S3_BUCKET_NAME>/<S3_PREFIX>/2026-11-18/ (...)
[2026-11-18 14:22:10 +06] [SUCCESS] Backup verified locally and in S3: /opt/vault-backup-...tar.gz
[2026-11-18 14:22:12 +06] [INFO] Notification email (SUCCESS) sent to <ALERT_EMAIL>.
```

A green SUCCESS email should arrive at `<ALERT_EMAIL>`.

---

## 8. Troubleshooting Reference

| Common Error / Symptom | Root Cause | Exact Fix |
| :--- | :--- | :--- |
| `bad decrypt` during `openssl enc -d` in Option B (S3 Restore) | The key in `/etc/vault.d/backup-encryption.key` is not the key used on the primary server (typo, missing character, extra spaces, or a different key). | Re-copy the key from your password manager, run **Step 3.2.2** again, and confirm the length is `44` and the fingerprint matches. If the key is truly lost, download the plain archive from the same date folder and skip decryption: `aws s3 cp "s3://${S3_BUCKET_NAME}/${S3_PREFIX}/${RESTORE_DATE}/${BACKUP_BASE}.tar.gz" /opt/` and `aws s3 cp "s3://${S3_BUCKET_NAME}/${S3_PREFIX}/${RESTORE_DATE}/${BACKUP_BASE}.tar.gz.sha256" /opt/`. |
| `unseal failed: invalid key` after `snapshot restore -force` | You entered the temporary 1-share key (`$TEMP_UNSEAL_KEY`) instead of the 3 original Shamir Unseal Keys from your primary server. | After `vault operator raft snapshot restore -force` and `systemctl restart vault`, always supply **3 of the 5 original Shamir Unseal Keys**. |
| `x509: cannot validate certificate for <RECOVERY_SERVER_IP>` | The Recovery server has a new IP address, but the old TLS certificate was copied without regenerating it for `NEW_VAULT_IP`. | Run the `openssl req -x509 ... -days 1825` command in **Section 5, Step 5.1**, run `update-ca-certificates`, and run `systemctl restart vault`. |
| `connect: connection refused` on port `8200` during recovery | A Vault CLI command was executed before `systemctl restart vault` finished binding port `8200`. | Wait for the `curl --cacert "$VAULT_CACERT" "${VAULT_ADDR}/v1/sys/health"` loop to report `[OK]` before running `vault operator unseal`. |
| `'key' must be a valid hex or base64 string` or `^[[O` typed at the unseal prompt | Several commands were pasted together, or you clicked another window while the hidden prompt was waiting, so the terminal typed a stray character. | Run **Step 6.2** one command at a time. Copy the key first, run `vault operator unseal`, and paste the key without leaving the terminal window. |
| `Error initializing: ... Vault is already initialized` in Step 6.1 | A previous attempt already ran the temporary init. | Run `systemctl stop vault`, then `rm -rf /opt/vault/data/*`, then `systemctl start vault`, wait a few seconds, and repeat **Step 6.1**. |
| `Invalid bucket name "..."` from an `aws s3api` command | `S3_BUCKET_NAME` contains a slash (bucket and folder were combined). | Keep `S3_BUCKET_NAME` as the bucket name only and put the folder in `S3_PREFIX`. |
| `aws s3 ls` returns nothing or `AccessDenied` in Step 3.2.1 | Wrong `<S3_PREFIX>`, wrong credentials, or the IAM policy does not allow listing that prefix. | Check the prefix spelling, check the keys, and confirm the IAM policy allows `s3:ListBucket` on the bucket and `s3:GetObject` on `<S3_BUCKET_NAME>/<S3_PREFIX>/*`. |
| `[ERROR] ... Required variable S3_PREFIX is empty` or `Encryption key ... is missing or empty` when the backup runs | Step 7.3 was skipped. | Run **Step 7.3** and fix whichever line shows `[MISSING]` or a `0` count. |
| `RequestTimeTooSkewed` from any `aws` command, or `Release file ... is not valid yet` from `apt-get update` | The server clock is wrong (often days behind on a new VM), and no time sync service is installed or running. | Run `date -s "$(curl -sI https://aws.amazon.com \| grep -i '^date:' \| cut -d' ' -f2-)"`, then `apt-get update && apt-get install -y chrony`, `systemctl enable --now chrony`, `chronyc makestep`, and confirm `timedatectl show -p NTPSynchronized --value` prints `yes`. Then repeat the failed command. |
