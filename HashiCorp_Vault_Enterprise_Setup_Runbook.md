# HashiCorp Vault — Complete Enterprise Infrastructure Setup Runbook

**Document ID:** `VAULT-SETUP-2026-V6`  
**Organization:** ABC Company  
**Primary Vault Server Hostname:** `vault-server`  
**Operating System:** Ubuntu Server 24.04 / 26.04 LTS (`x86_64`)  
**Pinned Vault Package Version:** `2.2.2-1`  
**Pinned Vault Binary Version:** `Vault v2.2.2` (`Build SHA: c56e7e670bd8c79104c27b6c10138226538a6db2`)  
**Storage Backend:** Integrated Storage (`raft`) at `/opt/vault/data` (`node_id = "vault-01"`)  
**TLS Certificate Validity:** 5 Years (`1825` days)  
**Seal Configuration:** Shamir Seal (5 Total Key Shares, Unseal Threshold 3)  
**Secrets Engine Mount:** `myvault/` (KV-v2)

---

## 1. Assumptions & Placeholder Reference

### 1.1 Assumptions
1. You are provisioning HashiCorp Vault on an Ubuntu Server 24.04 LTS or 26.04 LTS (`x86_64`) machine with `root` (`sudo su`) access.
2. The server's primary IPv4 address (`PRIMARY_VAULT_IP`) is automatically detected from the default network route, or can be set manually if required.
3. The server uses a self-signed 4096-bit RSA TLS certificate valid for **5 years (`1825` days)** trusted by the OS CA store (`/usr/local/share/ca-certificates/vault-server.crt`).
4. Automated daily backups, AWS S3 off-site uploads, and email notifications are configured in the companion runbook **`02_vault_backup_setup.md`**.

### 1.2 Placeholder Reference Table

| Placeholder | Description | Example Value |
| :--- | :--- | :--- |
| `<CORP_SUBNET_CIDR>` | Corporate LAN subnet allowed to access Vault ports `8200`/`8201` | `192.168.56.0/24` |
| `<VAULTADMIN_INITIAL_PASSWORD>` | Strong initial password for the primary `vaultadmin` account | `Admin#2026!Secure` |
| `<VAULT_USERNAME>` | Employee Vault username created via `create-vault-user` | `rahim` |
| `<INITIAL_TEMP_PASSWORD>` | One-time temporary password (min 8 chars) for a new Vault user | `TempPass#2026` |
| `<TARGET_LINUX_USER>` | Local Linux username used when moving onboarding packages | `jakir` |

### 1.3 The 6-Folder `myvault/` KV-v2 Secrets Hierarchy

| Top-Level Folder | Subfolder Structure | Access Control & Isolation Behavior |
| :--- | :--- | :--- |
| **`myvault/assigned/`** | `assigned/<VAULT_USERNAME>/pc`<br>`assigned/<VAULT_USERNAME>/erp`<br>`assigned/<VAULT_USERNAME>/vnc` | **Employee Read-Only (Strict Isolation):** Parent directory listing on `assigned/` is omitted from `employee-base` so regular employees cannot enumerate coworkers' usernames. Employees open their folder in the Web UI by typing `assigned/<VAULT_USERNAME>/`. Managed by HR (`erp`, `pc`), Network (`pc`, `vnc`), User-Admin, and DevOps. |
| **`myvault/personal-vault/`** | `personal-vault/<VAULT_USERNAME>/*` | **100% Owner-Only Private Vault:** Parent listing is blocked. Only `<VAULT_USERNAME>` has CRUD access. Even `vault-admin` has an explicit `deny` rule on `myvault/data/personal-vault/*` and `myvault/metadata/personal-vault/*`. |
| **`myvault/private-channel/`** | `private-channel/common/*`<br>`private-channel/<RECIPIENT>/<SENDER>/*` | **Team & 1-to-1 Peer Secret Sharing:** All authenticated employees can list `private-channel/`. Anyone can read/write inside `private-channel/common/*`. For 1-to-1 sharing, `<SENDER>` writes to `private-channel/<RECIPIENT>/<SENDER>/<secret-name>`; only `<SENDER>` and `<RECIPIENT>` can read that path. |
| **`myvault/shared/`** | `shared/wifi/*`<br>`shared/erp/*`<br>`shared/portals/*` | **Company-Wide Read-Only:** All authenticated employees can browse and read `shared/*`. Managed by Network (`wifi`), HR (`erp`, `portals`), and DevOps. |
| **`myvault/devops/`** | `devops/cloud/aws/production/*`<br>`devops/cloud/cloudflare/*`<br>`devops/local/vmware/*`<br>`devops/local/rhel-grid/*`<br>`devops/local/eda-tools/*` | **DevOps & Engineering Access:** Full CRUD for `role-devops`. Engineers (`role-engineer`) have read-only access to `devops/local/eda-tools/*`. |
| **`myvault/devices/`** | `devices/network-gear/*`<br>`devices/biometric/*`<br>`devices/cctv/*`<br>`devices/office-gear/*`<br>`devices/lab-equipment/*` | **Hardware & Network Access:** Full CRUD for `role-network` and `role-devops`. Engineers (`role-engineer`) have read-only access to `devices/lab-equipment/*`. |

---

## 2. Stage 1: Ubuntu System Preparation, Hostname, Timezone & Firewall

### Step 2.1: Configure Hostname, Timezone, Packages, and UFW Firewall
**Run on:** Vault server (`root`)

```bash
sudo su

# 1. Dynamically detect the server's primary IPv4 address and active subnet CIDR
PRIMARY_VAULT_IP=$(ip -4 route get 1.1.1.1 | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -n 1)
ACTIVE_CIDR=$(ip -o -f inet route show proto kernel scope link | awk '{print $1}' | head -n 1)
VAULT_HOSTNAME="vault-server"
CORP_SUBNET_CIDR="192.168.56.0/24"

echo "Detected PRIMARY_VAULT_IP : $PRIMARY_VAULT_IP"
echo "Detected ACTIVE_CIDR      : $ACTIVE_CIDR"

# 2. Configure hostname and /etc/hosts (remove 127.0.1.1 so hostname -f resolves to PRIMARY_VAULT_IP)
hostnamectl set-hostname "$VAULT_HOSTNAME"
sed -i "/${VAULT_HOSTNAME}/d" /etc/hosts
sed -i '/^127\.0\.1\.1/d' /etc/hosts
echo "${PRIMARY_VAULT_IP} ${VAULT_HOSTNAME}" >> /etc/hosts

# 3. Set timezone to Asia/Dhaka (+06)
timedatectl set-timezone Asia/Dhaka

# 4. Install required Ubuntu packages non-interactively
export DEBIAN_FRONTEND=noninteractive
apt-get update
apt-get -o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confold" upgrade -y
apt-get install -y curl gpg lsb-release jq openssl ufw cron rsync qrencode ca-certificates unzip

# 5. Configure UFW firewall for SSH (22), loopback, and Vault (8200/8201)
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

### Step 2.2: Verify System Preparation
**Run on:** Vault server (`root`)

```bash
echo "Hostname        : $(hostname)"
echo "FQDN            : $(hostname -f)"
echo "Hosts Entry     : $(grep vault-server /etc/hosts)"
echo "Timezone        : $(timedatectl show -p Timezone --value)"
ufw status numbered
```

**Expected Output:**
```text
Hostname        : vault-server
FQDN            : vault-server
Hosts Entry     : 192.168.56.101 vault-server
Timezone        : Asia/Dhaka
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] Anywhere on lo             ALLOW IN    Anywhere
[ 2] 22/tcp                     ALLOW IN    Anywhere
[ 3] 8200/tcp                   ALLOW IN    127.0.0.1
[ 4] 8201/tcp                   ALLOW IN    127.0.0.1
[ 5] 8200/tcp                   ALLOW IN    192.168.56.0/24
[ 6] 8201/tcp                   ALLOW IN    192.168.56.0/24
```

---

## 3. Stage 2: Exact HashiCorp Vault Installation (`2.2.2-1`) & Package Preservation

### Step 3.1: Install and Pin Vault `2.2.2-1` and Cache the `.deb` Package
**Run on:** Vault server (`root`)

```bash
VAULT_PKG_VERSION="2.2.2-1"

# 1. Add HashiCorp GPG key and APT repository
curl -fsSL https://apt.releases.hashicorp.com/gpg \
  | gpg --dearmor --yes -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" \
  > /etc/apt/sources.list.d/hashicorp.list

apt-get update

# 2. Install exact Vault package version (2.2.2-1) and hold it
apt-mark unhold vault 2>/dev/null || true
apt-get -o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confold" \
  install -y "vault=${VAULT_PKG_VERSION}"
apt-mark hold vault

# 3. Cache the exact .deb installer in /opt/vault-pkg-cache for offline DR recovery
mkdir -p /opt/vault-pkg-cache
chmod 750 /opt/vault-pkg-cache
cd /opt/vault-pkg-cache
apt-get download "vault=${VAULT_PKG_VERSION}" 2>/dev/null || cp -f /var/cache/apt/archives/vault_${VAULT_PKG_VERSION}_*.deb /opt/vault-pkg-cache/ 2>/dev/null || true
sha256sum /usr/bin/vault /opt/vault-pkg-cache/*.deb > /opt/vault-pkg-cache/vault-binary-and-deb.sha256 2>/dev/null || true
cd /root

# 4. Stop default Vault service until TLS and vault.hcl are configured
systemctl stop vault || true
```

### Step 3.2: Verify Vault Installation & Cached Package
**Run on:** Vault server (`root`)

```bash
vault version
dpkg-query -W -f='Package: ${Package}\nVersion: ${Version}\nStatus: ${Status}\n' vault
ls -lh /opt/vault-pkg-cache/
```

**Expected Output:**
```text
Vault v2.2.2 (c56e7e670bd8c79104c27b6c10138226538a6db2), built 2026-11-11T13:53:02Z
Package: vault
Version: 2.2.2-1
Status: hold ok installed
total 180M
-rw-r--r-- 1 root root  215 Nov 18 10:50 vault-binary-and-deb.sha256
-rw-r--r-- 1 root root 180M Nov 18 10:50 vault_2.2.2-1_amd64.deb
```

---

## 4. Stage 3: 5-Year TLS Certificate (`1825` Days), Permissions & Vault Config

### Step 4.1: Generate the 5-Year (`1825` Days) TLS Certificate with DNS and IP SANs
**Run on:** Vault server (`root`)

```bash
PRIMARY_VAULT_IP=$(ip -4 route get 1.1.1.1 | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -n 1)
VAULT_HOSTNAME="vault-server"

# 1. Create the TLS directory
mkdir -p /etc/vault.d/tls

# 2. Generate a 4096-bit RSA TLS certificate valid for 5 years (1825 days)
openssl req -x509 -newkey rsa:4096 -sha256 -days 1825 -nodes \
  -keyout /etc/vault.d/tls/vault.key \
  -out /etc/vault.d/tls/vault.crt \
  -subj "/CN=${VAULT_HOSTNAME}" \
  -addext "subjectAltName=DNS:${VAULT_HOSTNAME},DNS:localhost,IP:${PRIMARY_VAULT_IP},IP:127.0.0.1"

# 3. Set strict ownership and file permissions for Vault
chown -R vault:vault /etc/vault.d/tls
chmod 750 /etc/vault.d/tls
chmod 600 /etc/vault.d/tls/vault.key
chmod 644 /etc/vault.d/tls/vault.crt

# 4. Trust the certificate in the Ubuntu system CA store
cp -f /etc/vault.d/tls/vault.crt /usr/local/share/ca-certificates/vault-server.crt
update-ca-certificates
```

### Step 4.2: Verify TLS Certificate Expiry Date (5 Years), SANs & File Permissions
**Run on:** Vault server (`root`)

```bash
ls -ld /etc/vault.d/tls
ls -l /etc/vault.d/tls/vault.key /etc/vault.d/tls/vault.crt
openssl x509 -in /etc/vault.d/tls/vault.crt -noout -subject -dates -ext subjectAltName
```

**Expected Output:**
```text
drwxr-x--- 2 vault vault 4096 Nov 18 10:52 /etc/vault.d/tls
-rw-r--r-- 1 vault vault 2045 Nov 18 10:52 /etc/vault.d/tls/vault.crt
-rw------- 1 vault vault 3272 Nov 18 10:52 /etc/vault.d/tls/vault.key
subject=CN = vault-server
notBefore=Nov 18 04:52:00 2026 GMT
notAfter=Nov 17 04:52:00 2031 GMT
X509v3 Subject Alternative Name:
    DNS:vault-server, DNS:localhost, IP Address:192.168.56.101, IP Address:127.0.0.1
```

---

## 5. Stage 4: Vault HCL Configuration, Raft Storage & Service Startup

### Step 5.1: Configure `/etc/vault.d/vault.hcl`, Global Environment Variables & Start Vault
**Run on:** Vault server (`root`)

```bash
PRIMARY_VAULT_IP=$(ip -4 route get 1.1.1.1 | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -n 1)

# 1. Create Raft storage directory
mkdir -p /opt/vault/data
chown -R vault:vault /opt/vault/data
chmod 750 /opt/vault/data

# 2. Write /etc/vault.d/vault.hcl referencing the 5-year TLS certificate and key
cat <<EOF > /etc/vault.d/vault.hcl
ui = true
disable_mlock = true

api_addr     = "https://${PRIMARY_VAULT_IP}:8200"
cluster_addr = "https://${PRIMARY_VAULT_IP}:8201"

storage "raft" {
  path    = "/opt/vault/data"
  node_id = "vault-01"
}

listener "tcp" {
  address         = "0.0.0.0:8200"
  cluster_address = "${PRIMARY_VAULT_IP}:8201"
  tls_cert_file   = "/etc/vault.d/tls/vault.crt"
  tls_key_file    = "/etc/vault.d/tls/vault.key"
}
EOF

chown vault:vault /etc/vault.d/vault.hcl
chmod 640 /etc/vault.d/vault.hcl

# 3. Configure global environment variables across all shells
export VAULT_ADDR="https://${PRIMARY_VAULT_IP}:8200"
export VAULT_CACERT="/etc/vault.d/tls/vault.crt"

cat <<EOF > /etc/profile.d/vault.sh
export VAULT_ADDR="https://${PRIMARY_VAULT_IP}:8200"
export VAULT_CACERT="/etc/vault.d/tls/vault.crt"
EOF
chmod 644 /etc/profile.d/vault.sh

for RC_FILE in /root/.bashrc /home/ubuntu/.bashrc; do
  if [ -f "$RC_FILE" ]; then
    sed -i '/VAULT_ADDR/d;/VAULT_CACERT/d;/VAULT_TOKEN/d' "$RC_FILE"
    echo "export VAULT_ADDR=\"https://${PRIMARY_VAULT_IP}:8200\"" >> "$RC_FILE"
    echo 'export VAULT_CACERT="/etc/vault.d/tls/vault.crt"' >> "$RC_FILE"
  fi
done

# 4. Enable and restart/reload Vault to apply configuration and TLS certificate
systemctl enable --now vault
systemctl reload vault || systemctl restart vault

for i in $(seq 1 20); do
  if curl --cacert "$VAULT_CACERT" -s -o /dev/null "${VAULT_ADDR}/v1/sys/health"; then
    echo "[OK] Vault HTTPS API is listening on ${VAULT_ADDR}"
    break
  fi
  sleep 1
done
```

### Step 5.2: Verify Vault Service & Live HTTPS TLS Certificate Expiry
**Run on:** Vault server (`root`)

```bash
systemctl status vault --no-pager
echo | openssl s_client -connect 127.0.0.1:8200 -CAfile /etc/vault.d/tls/vault.crt 2>/dev/null | openssl x509 -noout -subject -dates -ext subjectAltName
```

**Expected Output:**
```text
● vault.service - "HashiCorp Vault - A tool for managing secrets"
     Loaded: loaded (/lib/systemd/system/vault.service; enabled; preset: enabled)
     Active: active (running)
subject=CN = vault-server
notBefore=Nov 18 04:52:00 2026 GMT
notAfter=Nov 17 04:52:00 2031 GMT
X509v3 Subject Alternative Name:
    DNS:vault-server, DNS:localhost, IP Address:192.168.56.101, IP Address:127.0.0.1
```

### Step 5.3: Procedure to Renew/Replace the 5-Year TLS Certificate in the Future
Whenever you need to rotate or renew the 5-year TLS certificate in the future without downtime, run the following sequential commands:

**Run on:** Vault server (`root`)

```bash
CURRENT_IP=$(sed -n 's/^[[:space:]]*api_addr[[:space:]]*=[[:space:]]*"https\?:\/\/\([^:/"]*\).*/\1/p' /etc/vault.d/vault.hcl | head -n 1)
CURRENT_HOST=$(hostname -s)

cp -f /etc/vault.d/tls/vault.crt "/etc/vault.d/tls/vault.crt.bak.$(date +%Y%m%d)"
cp -f /etc/vault.d/tls/vault.key "/etc/vault.d/tls/vault.key.bak.$(date +%Y%m%d)"

openssl req -x509 -newkey rsa:4096 -sha256 -days 1825 -nodes \
  -keyout /etc/vault.d/tls/vault.key \
  -out /etc/vault.d/tls/vault.crt \
  -subj "/CN=vault-server" \
  -addext "subjectAltName=DNS:vault-server,DNS:${CURRENT_HOST},DNS:localhost,IP:${CURRENT_IP},IP:127.0.0.1"

chown -R vault:vault /etc/vault.d/tls
chmod 750 /etc/vault.d/tls
chmod 600 /etc/vault.d/tls/vault.key
chmod 644 /etc/vault.d/tls/vault.crt

cp -f /etc/vault.d/tls/vault.crt /usr/local/share/ca-certificates/vault-server.crt
update-ca-certificates
systemctl reload vault || systemctl restart vault
```

**Verify Renewal:**
```bash
openssl x509 -in /etc/vault.d/tls/vault.crt -noout -dates -ext subjectAltName
```

**Expected Output:**
```text
notBefore=Nov 18 04:55:00 2026 GMT
notAfter=Nov 17 04:55:00 2031 GMT
X509v3 Subject Alternative Name:
    DNS:vault-server, DNS:localhost, IP Address:192.168.56.101, IP Address:127.0.0.1
```

---

## 6. Stage 5: Vault Initialization & Shamir Unseal Procedure (5 Shares / 3 Threshold)

> **CRITICAL SECURITY WARNING:**  
> Save all **5 Shamir Unseal Keys** and the **Initial Root Token** in your offline password manager immediately.

### Step 6.1: Initialize and Unseal Vault
**Run on:** Vault server (`root`)

```bash
export VAULT_ADDR=$(sed -n 's/^[[:space:]]*api_addr[[:space:]]*=[[:space:]]*"\([^"]*\)".*/\1/p' /etc/vault.d/vault.hcl | head -n 1)
export VAULT_CACERT="/etc/vault.d/tls/vault.crt"

# 1. Initialize Vault with 5 key shares and a threshold of 3
vault operator init -key-shares=5 -key-threshold=3

# 2. Run 3 times using 3 distinct Unseal Keys:
vault operator unseal
vault operator unseal
vault operator unseal

# 3. Log in with the Initial Root Token
vault login
```

### Step 6.2: Verify Unseal Status
**Run on:** Vault server (`root`)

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
HA Enabled              true
HA Mode                 active
```

---

## 7. Stage 6: Audit Logging, KV-v2 Secrets Engine (`myvault`) & Auth Methods

### Step 7.1: Enable File Audit Log, `myvault` KV-v2 Engine, `userpass`, and `approle`
**Run on:** Vault server (`root`, authenticated with Initial Root Token)

```bash
mkdir -p /var/log/vault
touch /var/log/vault/audit.log
chown -R vault:vault /var/log/vault
chmod 750 /var/log/vault
chmod 640 /var/log/vault/audit.log

vault audit enable file file_path=/var/log/vault/audit.log
vault secrets enable -path=myvault kv-v2
vault auth enable userpass
vault auth tune -default-lease-ttl=1h -max-lease-ttl=8h userpass/
vault auth enable approle
```

### Step 7.2: Verify Audit Log, Secrets Engine & Auth Methods
**Run on:** Vault server (`root`)

```bash
vault audit list
vault secrets list -detailed | grep myvault
vault auth list
```

**Expected Output:**
```text
Path     Type    Description
----     ----    -----------
file/    file    n/a
myvault/    kv        kv_e84b19a2    system    map[version:2]
Path         Type        Accessor               Description
----         ----        --------               -----------
approle/     approle     auth_approle_...       n/a
token/       token       auth_token_...         token based credentials
userpass/    userpass    auth_userpass_...      n/a
```

---

## 8. Stage 7: Complete RBAC ACL Security Policies (All 11 Policies)

### Step 8.1: Create Quarantine, Base Employee & Personal Vault Policies (1–3)
**Run on:** Vault server (`root`)

```bash
USERPASS_ACCESSOR=$(vault auth list -format=json | jq -r '."userpass/".accessor')

# 1. FIRST-LOGIN QUARANTINE POLICY
vault policy write must-change-password - <<EOF
path "myvault/*"                                                                { capabilities = ["deny"] }
path "myvault/data/*"                                                           { capabilities = ["deny"] }
path "myvault/metadata/*"                                                       { capabilities = ["deny"] }

path "auth/userpass/users/{{identity.entity.name}}/password"                      { capabilities = ["update"] }
path "auth/userpass/users/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/password" { capabilities = ["update"] }
path "auth/token/lookup-self"                                                     { capabilities = ["read"] }
path "auth/token/renew-self"                                                      { capabilities = ["update"] }
path "sys/internal/ui/mounts"                                                     { capabilities = ["read"] }
EOF

# 2. BASE EMPLOYEE POLICY
vault policy write employee-base - <<EOF
path "myvault/metadata/"                                                        { capabilities = ["list"] }
path "myvault/metadata/shared/"                                                 { capabilities = ["list"] }
path "myvault/metadata/shared/*"                                                { capabilities = ["read", "list"] }
path "myvault/data/shared/*"                                                    { capabilities = ["read", "list"] }

path "myvault/metadata/assigned/{{identity.entity.name}}"                       { capabilities = ["list", "read"] }
path "myvault/metadata/assigned/{{identity.entity.name}}/*"                     { capabilities = ["list", "read"] }
path "myvault/data/assigned/{{identity.entity.name}}/*"                         { capabilities = ["read", "list"] }
path "myvault/metadata/assigned/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}"   { capabilities = ["list", "read"] }
path "myvault/metadata/assigned/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/*" { capabilities = ["list", "read"] }
path "myvault/data/assigned/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/*"     { capabilities = ["read", "list"] }

path "myvault/metadata/private-channel/"                                        { capabilities = ["list"] }
path "myvault/metadata/private-channel/common"                                  { capabilities = ["list", "read"] }
path "myvault/metadata/private-channel/common/*"                                { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/private-channel/common/*"                                    { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/private-channel/common/+"                                { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/private-channel/common/+"                                    { capabilities = ["create", "read", "update", "delete", "list", "patch"] }

path "myvault/metadata/private-channel/+/*"                                     { capabilities = ["create", "update", "patch"] }
path "myvault/data/private-channel/+/*"                                         { capabilities = ["create", "update", "patch"] }

path "myvault/metadata/private-channel/+/{{identity.entity.name}}"              { capabilities = ["list", "read"] }
path "myvault/metadata/private-channel/+/{{identity.entity.name}}/*"            { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/private-channel/+/{{identity.entity.name}}/*"                { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/private-channel/+/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}"   { capabilities = ["list", "read"] }
path "myvault/metadata/private-channel/+/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/*" { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/private-channel/+/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/*"     { capabilities = ["create", "read", "update", "delete", "list", "patch"] }

path "myvault/metadata/private-channel/{{identity.entity.name}}"                { capabilities = ["list", "read"] }
path "myvault/metadata/private-channel/{{identity.entity.name}}/*"              { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/private-channel/{{identity.entity.name}}/*"                  { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/private-channel/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}"   { capabilities = ["list", "read"] }
path "myvault/metadata/private-channel/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/*" { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/private-channel/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/*"     { capabilities = ["create", "read", "update", "delete", "list", "patch"] }

path "auth/userpass/users/{{identity.entity.name}}/password"                      { capabilities = ["update"] }
path "auth/userpass/users/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/password" { capabilities = ["update"] }
EOF

# 3. PERSONAL VAULT POLICY
vault policy write personal-vault - <<EOF
path "myvault/metadata/"                                                              { capabilities = ["list"] }
path "myvault/metadata/personal-vault/{{identity.entity.name}}"                       { capabilities = ["list", "read"] }
path "myvault/metadata/personal-vault/{{identity.entity.name}}/*"                     { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/personal-vault/{{identity.entity.name}}/*"                         { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/personal-vault/{{identity.entity.name}}/+"                     { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/personal-vault/{{identity.entity.name}}/+"                         { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/personal-vault/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}"   { capabilities = ["list", "read"] }
path "myvault/metadata/personal-vault/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/*" { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/personal-vault/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/*"     { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/personal-vault/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/+" { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/personal-vault/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/+"     { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
EOF
```

### Step 8.2: Create Departmental & Delegated User-Admin Policies (4–8)
**Run on:** Vault server (`root`)

```bash
USERPASS_ACCESSOR=$(vault auth list -format=json | jq -r '."userpass/".accessor')

# 4. DELEGATED USER ADMIN POLICY
vault policy write role-user-admin - <<'EOF'
path "auth/userpass/users"                           { capabilities = ["list", "read"] }
path "auth/userpass/users/*"                         { capabilities = ["create", "read", "update", "delete", "list"] }
path "sys/auth"                                      { capabilities = ["read", "list"] }
path "sys/leases/revoke-prefix/auth/userpass/login/*" { capabilities = ["update", "sudo"] }
path "auth/token/revoke"                             { capabilities = ["update"] }
path "identity/*"                                    { capabilities = ["create", "read", "update", "delete", "list"] }

path "myvault/metadata/"                           { capabilities = ["list"] }
path "myvault/metadata/assigned/"                  { capabilities = ["list", "read"] }
path "myvault/metadata/assigned/*"                 { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/assigned/*"                     { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/private-channel/"           { capabilities = ["list"] }
path "myvault/metadata/private-channel/+/.init"    { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/private-channel/+/.init"        { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
EOF

# 5. DEVOPS POLICY
vault policy write role-devops - <<EOF
path "myvault/metadata/"                                                        { capabilities = ["list"] }
path "myvault/metadata/devops/"                                                 { capabilities = ["list", "read"] }
path "myvault/metadata/devops/*"                                                { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/devops/*"                                                    { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/devops/local/eda-tools/*"                                { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/devops/local/eda-tools/*"                                    { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/devices/"                                                { capabilities = ["list", "read"] }
path "myvault/metadata/devices/*"                                               { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/devices/*"                                                   { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/devices/lab-equipment/*"                                 { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/devices/lab-equipment/*"                                     { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/shared/"                                                 { capabilities = ["list", "read"] }
path "myvault/metadata/shared/*"                                                { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/shared/*"                                                    { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/assigned/"                                               { capabilities = ["list", "read"] }
path "myvault/metadata/assigned/*"                                              { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/assigned/*"                                                  { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/assigned/{{identity.entity.name}}"                       { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/assigned/{{identity.entity.name}}/*"                     { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/assigned/{{identity.entity.name}}/*"                         { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/assigned/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}"   { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/assigned/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/*" { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/assigned/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/*"     { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
EOF

# 6. NETWORK POLICY
vault policy write role-network - <<EOF
path "myvault/metadata/"                                                        { capabilities = ["list"] }
path "myvault/metadata/devices/"                                                { capabilities = ["list", "read"] }
path "myvault/metadata/devices/*"                                               { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/devices/*"                                                   { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/devices/lab-equipment/*"                                 { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/devices/lab-equipment/*"                                     { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/shared/"                                                 { capabilities = ["list", "read"] }
path "myvault/metadata/shared/wifi/*"                                           { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/shared/wifi/*"                                               { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/assigned/"                                               { capabilities = ["list", "read"] }
path "myvault/metadata/assigned/*"                                              { capabilities = ["list", "read"] }
path "myvault/data/assigned/+/pc"                                               { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/assigned/+/pc"                                           { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/assigned/+/vnc"                                              { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/assigned/+/vnc"                                          { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/assigned/{{identity.entity.name}}/pc"                        { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/assigned/{{identity.entity.name}}/vnc"                       { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/assigned/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/pc"  { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/assigned/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/vnc" { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
EOF

# 7. HR POLICY
vault policy write role-hr - <<EOF
path "myvault/metadata/"                                                        { capabilities = ["list"] }
path "myvault/metadata/shared/"                                                 { capabilities = ["list", "read"] }
path "myvault/metadata/shared/erp/*"                                            { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/shared/erp/*"                                                { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/shared/portals/*"                                        { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/shared/portals/*"                                            { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/assigned/"                                               { capabilities = ["list", "read"] }
path "myvault/metadata/assigned/*"                                              { capabilities = ["list", "read"] }
path "myvault/data/assigned/+/erp"                                              { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/assigned/+/erp"                                          { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/assigned/+/pc"                                               { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/assigned/+/pc"                                           { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/assigned/{{identity.entity.name}}/erp"                       { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/assigned/{{identity.entity.name}}/pc"                        { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/assigned/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/erp" { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/assigned/{{identity.entity.aliases.${USERPASS_ACCESSOR}.name}}/pc"  { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
EOF

# 8. ENGINEER POLICY
vault policy write role-engineer - <<'EOF'
path "myvault/metadata/devops/"                    { capabilities = ["list"] }
path "myvault/metadata/devops/local/"              { capabilities = ["list"] }
path "myvault/metadata/devops/local/eda-tools/*"   { capabilities = ["read", "list"] }
path "myvault/data/devops/local/eda-tools/*"       { capabilities = ["read", "list"] }
path "myvault/metadata/devices/"                   { capabilities = ["list"] }
path "myvault/metadata/devices/lab-equipment/*"    { capabilities = ["read", "list"] }
path "myvault/data/devices/lab-equipment/*"        { capabilities = ["read", "list"] }
EOF
```

### Step 8.3: Create Super-Admin & System Service Policies (9–11)
**Run on:** Vault server (`root`)

```bash
# 9. VAULT ADMIN POLICY
vault policy write vault-admin - <<'EOF'
path "myvault/metadata/"                           { capabilities = ["list"] }
path "myvault/metadata/assigned/*"                 { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/assigned/*"                     { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/devices/*"                  { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/devices/*"                      { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/devops/*"                   { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/devops/*"                       { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/shared/*"                   { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/shared/*"                       { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/private-channel/"           { capabilities = ["list"] }
path "myvault/metadata/private-channel/common/*"   { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/private-channel/common/*"       { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/metadata/private-channel/+/.init"    { capabilities = ["create", "read", "update", "delete", "list", "patch"] }
path "myvault/data/private-channel/+/.init"        { capabilities = ["create", "read", "update", "delete", "list", "patch"] }

path "myvault/data/personal-vault/*"               { capabilities = ["deny"] }
path "myvault/metadata/personal-vault/*"           { capabilities = ["deny"] }

path "sys/storage/raft/snapshot"                     { capabilities = ["read", "create", "update"] }
path "sys/storage/raft/snapshot-force"               { capabilities = ["read", "create", "update", "sudo"] }
path "sys/storage/raft/configuration"                { capabilities = ["read", "list"] }

path "sys/policies/acl/*"                            { capabilities = ["create", "read", "update", "delete", "list"] }
path "sys/policies/acl"                              { capabilities = ["list", "read"] }
path "sys/audit*"                                    { capabilities = ["create", "read", "update", "delete", "list", "sudo"] }
path "sys/auth*"                                     { capabilities = ["create", "read", "update", "delete", "list", "sudo"] }
path "sys/mounts*"                                   { capabilities = ["create", "read", "update", "delete", "list", "sudo"] }
path "sys/leases/revoke-prefix/*"                    { capabilities = ["update", "sudo"] }
path "sys/health"                                    { capabilities = ["read", "list"] }
path "sys/internal/ui/*"                             { capabilities = ["read", "list"] }
path "identity/*"                                    { capabilities = ["create", "read", "update", "delete", "list", "sudo"] }
path "auth/*"                                        { capabilities = ["create", "read", "update", "delete", "list", "sudo"] }
EOF

# 10. FIRST-LOGIN PASSWORD GATE WATCHER POLICY
vault policy write vault-password-gate-policy - <<'EOF'
path "auth/userpass/users/*"                          { capabilities = ["create", "read", "update", "list"] }
path "identity/entity/*"                              { capabilities = ["create", "read", "update", "list"] }
path "sys/leases/revoke-prefix/auth/userpass/login/*" { capabilities = ["update", "sudo"] }
EOF

# 11. AUTOMATED BACKUP POLICY
vault policy write vault-backup-policy - <<'EOF'
path "sys/storage/raft/snapshot" {
  capabilities = ["read"]
}
EOF
```

### Step 8.4: Verify All 11 Policies Are Installed
**Run on:** Vault server (`root`)

```bash
vault policy list
```

**Expected Output:**
```text
default
employee-base
must-change-password
personal-vault
role-devops
role-engineer
role-hr
role-network
role-user-admin
root
vault-admin
vault-backup-policy
vault-password-gate-policy
```

---

## 9. Stage 8: Primary Admin (`vaultadmin`) & 6-Folder `myvault` Hierarchy Initialization

### Step 9.1: Create `vaultadmin` and Initialize the 6-Folder Hierarchy
**Run on:** Vault server (`root`)

```bash
ADMIN_INITIAL_PASS="<VAULTADMIN_INITIAL_PASSWORD>"
USERPASS_ACCESSOR=$(vault auth list -format=json | jq -r '."userpass/".accessor')

ADMIN_POLICIES="employee-base,personal-vault,role-user-admin,role-devops,role-engineer,role-hr,role-network,vault-admin"
vault write auth/userpass/users/vaultadmin password="$ADMIN_INITIAL_PASS" policies="$ADMIN_POLICIES"

ENTITY_ID=$(vault read -field=id identity/entity/name/vaultadmin 2>/dev/null || true)
if [ -z "$ENTITY_ID" ]; then
  ENTITY_ID=$(vault write -field=id identity/entity \
    name="vaultadmin" \
    policies="$ADMIN_POLICIES" \
    metadata="intended_policies=$ADMIN_POLICIES" \
    metadata="password_changed=true")
else
  vault write identity/entity/id/"$ENTITY_ID" \
    policies="$ADMIN_POLICIES" \
    metadata="intended_policies=$ADMIN_POLICIES" \
    metadata="password_changed=true"
fi
vault write identity/entity-alias name="vaultadmin" canonical_id="$ENTITY_ID" mount_accessor="$USERPASS_ACCESSOR"

vault kv put -mount=myvault personal-vault/vaultadmin/.init status="" >/dev/null

vault login -method=userpass username=vaultadmin password="$ADMIN_INITIAL_PASS"
unset ADMIN_INITIAL_PASS

for DIR in wifi erp portals; do
  vault kv put -mount=myvault shared/$DIR/.init status="" >/dev/null
done

for DIR in cloud/aws/production cloud/cloudflare local/vmware local/rhel-grid local/eda-tools; do
  vault kv put -mount=myvault devops/$DIR/.init status="" >/dev/null
done

for DIR in network-gear biometric cctv office-gear lab-equipment; do
  vault kv put -mount=myvault devices/$DIR/.init status="" >/dev/null
done

vault kv put -mount=myvault private-channel/common/.init status="" >/dev/null
vault kv put -mount=myvault private-channel/vaultadmin/.init status="" >/dev/null
vault kv put -mount=myvault assigned/vaultadmin/.init status="" >/dev/null

echo "[SUCCESS] Initialized 'vaultadmin' and all 6 enterprise directories!"
```

### Step 9.2: Verify the 6-Folder Hierarchy
**Run on:** Vault server (`root`, authenticated as `vaultadmin`)

```bash
vault kv list -mount=myvault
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
```

---

## 10. Stage 9: Authenticator App MFA (TOTP) & Login Enforcement

### Step 10.1: Configure `totp` and `mfa-enforcement`
**Run on:** Vault server (`root`, authenticated as `vaultadmin`)

```bash
EXISTING_MFA_ID=$(vault list -format=json identity/mfa/method/totp 2>/dev/null | jq -r 'if type=="array" then .[0] // empty else empty end' || true)

if [ -z "$EXISTING_MFA_ID" ]; then
  MFA_METHOD_ID=$(vault write -field=method_id identity/mfa/method/totp \
    method_name="totp" \
    issuer="ABCcompany-Vault" \
    period=30 \
    key_size=20 \
    qr_size=200 \
    algorithm="SHA1" \
    digits=6)
else
  MFA_METHOD_ID="$EXISTING_MFA_ID"
fi

MFA_GROUP_ID=$(vault read -field=id identity/group/name/mfa-enforced-users 2>/dev/null || true)
if [ -z "$MFA_GROUP_ID" ]; then
  MFA_GROUP_ID=$(vault write -field=id identity/group \
    name="mfa-enforced-users" \
    type="internal")
fi

vault write identity/mfa/login-enforcement/mfa-enforcement \
  mfa_method_ids="$MFA_METHOD_ID" \
  identity_group_ids="$MFA_GROUP_ID"

cat <<EOF > /etc/vault.d/mfa-config.env
MFA_METHOD_ID="$MFA_METHOD_ID"
MFA_GROUP_ID="$MFA_GROUP_ID"
EOF
chmod 600 /etc/vault.d/mfa-config.env
chown root:root /etc/vault.d/mfa-config.env
```

### Step 10.2: Verify MFA Login Enforcement
**Run on:** Vault server (`root`)

```bash
cat /etc/vault.d/mfa-config.env
vault read identity/mfa/login-enforcement/mfa-enforcement
```

**Expected Output:**
```text
MFA_METHOD_ID="..."
MFA_GROUP_ID="..."
Key                   Value
---                   -----
identity_group_ids    [...]
mfa_method_ids        [...]
name                  mfa-enforcement
```

---

## 11. Stage 10: Mandatory First-Login Password Gate & MFA Password Changer

### Step 11.1: Configure `password-gate-agent` AppRole, Systemd Service & CLI Password Changer
**Run on:** Vault server (`root`, authenticated as `vaultadmin`)

```bash
vault write auth/approle/role/password-gate-agent \
  token_policies="vault-password-gate-policy" \
  token_ttl=15m \
  token_max_ttl=30m \
  secret_id_ttl=0 \
  secret_id_num_uses=0

PG_ROLE_ID=$(vault read -field=role_id auth/approle/role/password-gate-agent/role-id)
PG_SECRET_ID=$(vault write -f -field=secret_id auth/approle/role/password-gate-agent/secret-id)
LOCAL_VAULT_ADDR=$(sed -n 's/^[[:space:]]*api_addr[[:space:]]*=[[:space:]]*"\([^"]*\)".*/\1/p' /etc/vault.d/vault.hcl | head -n 1)

cat <<EOF > /etc/vault.d/password-gate-approle.env
VAULT_ADDR="$LOCAL_VAULT_ADDR"
VAULT_CACERT="/etc/vault.d/tls/vault.crt"
PG_ROLE_ID="$PG_ROLE_ID"
PG_SECRET_ID="$PG_SECRET_ID"
EOF
chmod 600 /etc/vault.d/password-gate-approle.env
chown root:root /etc/vault.d/password-gate-approle.env

cat <<'EOF' > /usr/local/bin/vault-password-gate-watcher.sh
#!/usr/bin/env bash
set -uo pipefail

source /etc/vault.d/password-gate-approle.env
DETECTED_ADDR=$(sed -n 's/^[[:space:]]*api_addr[[:space:]]*=[[:space:]]*"\([^"]*\)".*/\1/p' /etc/vault.d/vault.hcl 2>/dev/null | head -n 1 || true)
export VAULT_ADDR="${DETECTED_ADDR:-$VAULT_ADDR}"
export VAULT_CACERT="${VAULT_CACERT:-/etc/vault.d/tls/vault.crt}"
AUDIT_LOG="/var/log/vault/audit.log"

mkdir -p /var/log/vault
touch "$AUDIT_LOG"
chown vault:vault "$AUDIT_LOG" 2>/dev/null || true

unlock_user_after_password_change() {
  local TARGET_USER="$1"
  local LOWER_USER
  LOWER_USER=$(echo "$TARGET_USER" | tr '[:upper:]' '[:lower:]')

  local PG_TOKEN
  PG_TOKEN=$(vault write -field=token auth/approle/login role_id="$PG_ROLE_ID" secret_id="$PG_SECRET_ID" 2>/dev/null || true)
  [ -z "$PG_TOKEN" ] && return 0

  local ENTITY_JSON=""
  local CANONICAL_NAME="$TARGET_USER"
  ENTITY_JSON=$(VAULT_TOKEN="$PG_TOKEN" vault read -format=json identity/entity/name/"$TARGET_USER" 2>/dev/null || true)

  if [ -z "$ENTITY_JSON" ]; then
    local UPPER_USER
    UPPER_USER=$(echo "$TARGET_USER" | tr '[:lower:]' '[:upper:]')
    ENTITY_JSON=$(VAULT_TOKEN="$PG_TOKEN" vault read -format=json identity/entity/name/"$UPPER_USER" 2>/dev/null || true)
    [ -n "$ENTITY_JSON" ] && CANONICAL_NAME="$UPPER_USER"
  fi

  if [ -n "$ENTITY_JSON" ]; then
    local ENTITY_ID INTENDED_POLICIES PW_CHANGED
    ENTITY_ID=$(echo "$ENTITY_JSON" | jq -r '.data.id // empty')
    INTENDED_POLICIES=$(echo "$ENTITY_JSON" | jq -r '.data.metadata.intended_policies // empty')
    PW_CHANGED=$(echo "$ENTITY_JSON" | jq -r '.data.metadata.password_changed // "false"')

    if [ -n "$INTENDED_POLICIES" ] && [ "$PW_CHANGED" != "true" ]; then
      VAULT_TOKEN="$PG_TOKEN" vault write auth/userpass/users/"$CANONICAL_NAME" policies="$INTENDED_POLICIES" >/dev/null 2>&1 || true
      VAULT_TOKEN="$PG_TOKEN" vault write identity/entity/id/"$ENTITY_ID" \
        policies="$INTENDED_POLICIES" \
        metadata="intended_policies=$INTENDED_POLICIES" \
        metadata="password_changed=true" >/dev/null 2>&1 || true
      logger -t vault-password-gate "Unlocked full Vault access ($INTENDED_POLICIES) for user $CANONICAL_NAME after first-login password change."
    fi
  fi

  VAULT_TOKEN="$PG_TOKEN" vault write -f sys/leases/revoke-prefix/auth/userpass/login/"$CANONICAL_NAME" >/dev/null 2>&1 || true
  VAULT_TOKEN="$PG_TOKEN" vault write -f sys/leases/revoke-prefix/auth/userpass/login/"$LOWER_USER" >/dev/null 2>&1 || true
  VAULT_TOKEN="$PG_TOKEN" vault token revoke -self >/dev/null 2>&1 || true
}

tail -Fn0 "$AUDIT_LOG" | while read -r LINE; do
  if [[ "$LINE" == *'"type":"response"'* && "$LINE" == *'"operation":"update"'* && "$LINE" == *'auth/userpass/users/'*'/password'* ]]; then
    ERR_FIELD=$(echo "$LINE" | jq -r '.error // empty' 2>/dev/null || true)
    REQ_PATH=$(echo "$LINE" | jq -r '.request.path // empty' 2>/dev/null || true)
    if [ -z "$ERR_FIELD" ] && [[ "$REQ_PATH" =~ ^auth/userpass/users/([^/]+)/password$ ]]; then
      CHANGED_USER="${BASH_REMATCH[1]}"
      unlock_user_after_password_change "$CHANGED_USER"
    fi
  fi
done
EOF

chmod 700 /usr/local/bin/vault-password-gate-watcher.sh
chown root:root /usr/local/bin/vault-password-gate-watcher.sh

cat <<'EOF' > /etc/systemd/system/vault-password-gate.service
[Unit]
Description=HashiCorp Vault First-Login Password Gate & Session Enforcer
After=vault.service
Requires=vault.service

[Service]
Type=simple
User=root
ExecStart=/usr/local/bin/vault-password-gate-watcher.sh
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now vault-password-gate.service

cat <<'EOF' > /usr/local/bin/vault-change-password
#!/usr/bin/env bash
set -eo pipefail

DETECTED_ADDR=$(sed -n 's/^[[:space:]]*api_addr[[:space:]]*=[[:space:]]*"\([^"]*\)".*/\1/p' /etc/vault.d/vault.hcl 2>/dev/null | head -n 1 || true)
export VAULT_ADDR="${VAULT_ADDR:-${DETECTED_ADDR:-https://127.0.0.1:8200}}"
export VAULT_CACERT="${VAULT_CACERT:-/etc/vault.d/tls/vault.crt}"

echo "================================================================="
echo "   ABCcompany VAULT — MFA-VERIFIED PASSWORD CHANGE        "
echo "================================================================="
read -rp "Enter Username (e.g., EMP-001): " U_NAME
read -rsp "Enter CURRENT Password: " CUR_PASS; echo ""
read -rp "Enter 6-Digit Authenticator App MFA Code: " MFA_CODE
read -rsp "Enter NEW Password: " NEW_PASS; echo ""
read -rsp "Confirm NEW Password: " NEW_PASS_CONFIRM; echo ""

if [ "$NEW_PASS" != "$NEW_PASS_CONFIRM" ]; then
  echo "[ERROR] New passwords do not match!" >&2
  exit 1
fi

if [ "$NEW_PASS" == "$CUR_PASS" ]; then
  echo "[ERROR] Your new password must be different from your current password!" >&2
  exit 1
fi

echo "[INFO] Verifying Current Password and 6-Digit Authenticator MFA Code..."
VERIFY_TOKEN=$(vault login -token-only -no-store -method=userpass -mfa="totp:${MFA_CODE}" username="$U_NAME" password="$CUR_PASS" 2>/dev/null || true)

if [ -z "$VERIFY_TOKEN" ]; then
  echo "[ERROR] Authentication failed! Invalid Current Password or MFA Code." >&2
  exit 1
fi

VAULT_TOKEN="$VERIFY_TOKEN" vault write auth/userpass/users/"$U_NAME"/password password="$NEW_PASS" >/dev/null
sleep 1
echo "[SUCCESS] Password updated and verified via MFA! If this was your first login, your full Vault access is now unlocked."
EOF

chmod 755 /usr/local/bin/vault-change-password
chown root:root /usr/local/bin/vault-change-password
```

### Step 11.2: Verify Password Gate Service
**Run on:** Vault server (`root`)

```bash
systemctl status vault-password-gate.service --no-pager
command -v vault-change-password
```

**Expected Output:**
```text
● vault-password-gate.service - HashiCorp Vault First-Login Password Gate & Session Enforcer
     Loaded: loaded (/etc/systemd/system/vault-password-gate.service; enabled)
     Active: active (running)
/usr/local/bin/vault-change-password
```

---

## 12. Stage 11: Interactive `create-vault-user` Utility & Onboarding Automation

### Step 12.1: Install `/usr/local/bin/create-vault-user`
**Run on:** Vault server (`root`)

```bash
mkdir -p /opt/vault-onboarding
chown root:root /opt/vault-onboarding
chmod 750 /opt/vault-onboarding

cat <<'EOF' > /usr/local/bin/create-vault-user
#!/usr/bin/env bash
set -eo pipefail

umask 077

DETECTED_ADDR=$(sed -n 's/^[[:space:]]*api_addr[[:space:]]*=[[:space:]]*"\([^"]*\)".*/\1/p' /etc/vault.d/vault.hcl 2>/dev/null | head -n 1 || true)
export VAULT_ADDR="${DETECTED_ADDR:-${VAULT_ADDR:-https://127.0.0.1:8200}}"
export VAULT_CACERT="${VAULT_CACERT:-/etc/vault.d/tls/vault.crt}"
ONBOARDING_BASE="/opt/vault-onboarding"

mkdir -p "$ONBOARDING_BASE"
chmod 750 "$ONBOARDING_BASE"

GREEN='\033[0;32m'
CYAN='\033[0;36m'
YELLOW='\033[1;33m'
RED='\033[0;31m'
NC='\033[0m'

info()  { echo -e "${CYAN}[INFO]${NC} $1"; }
ok()    { echo -e "${GREEN}[SUCCESS]${NC} $1"; }
warn()  { echo -e "${YELLOW}[WARN]${NC} $1"; }
err()   { echo -e "${RED}[ERROR]${NC} $1" >&2; }

validate_username() {
  local U="$1"
  if [[ ! "$U" =~ ^[a-zA-Z0-9_-]{2,64}$ ]]; then
    err "Invalid username '$U'. Username must be 2-64 characters and contain only letters, digits, hyphens (-), or underscores (_)."
    exit 1
  fi
  if [[ "$U" == "common" || "$U" == "root" ]]; then
    err "Username '$U' is reserved and cannot be used for employee onboarding."
    exit 1
  fi
}

check_dependencies() {
  for CMD in vault jq openssl; do
    if ! command -v "$CMD" >/dev/null 2>&1; then
      err "Required command '$CMD' is not installed in PATH ($PATH)."
      exit 1
    fi
  done
}

ensure_admin_auth() {
  check_dependencies
  local STATUS_JSON SEALED
  STATUS_JSON=$(vault status -format=json 2>/dev/null || echo "{}")
  SEALED=$(echo "$STATUS_JSON" | jq -r 'if type=="object" and has("sealed") then (.sealed | tostring) else "unreachable" end')
  if [ "$SEALED" != "false" ]; then
    err "Vault is sealed or unreachable at $VAULT_ADDR (sealed=$SEALED)."
    err "Ensure 'systemctl status vault' is active and run 'vault operator unseal' 3 times first!"
    exit 1
  fi

  if ! vault token lookup >/dev/null 2>&1; then
    warn "No active Vault login session found (or token expired) for $VAULT_ADDR."
    read -rp "Enter Vault Admin / User-Admin username [default: vaultadmin]: " ADMIN_USER
    ADMIN_USER="${ADMIN_USER:-vaultadmin}"
    read -rsp "Enter password for $ADMIN_USER: " ADMIN_PASS; echo ""
    read -rp "Enter 6-digit MFA code for $ADMIN_USER (press Enter if account is MFA-exempt): " ADMIN_MFA

    if [ -n "$ADMIN_MFA" ]; then
      vault login -method=userpass -mfa="totp:${ADMIN_MFA}" username="$ADMIN_USER" password="$ADMIN_PASS" >/dev/null
    else
      vault login -method=userpass username="$ADMIN_USER" password="$ADMIN_PASS" >/dev/null
    fi
    ok "Authenticated as $ADMIN_USER on $VAULT_ADDR."
  fi
}

ensure_mfa_infrastructure() {
  if [ -f /etc/vault.d/mfa-config.env ]; then
    source /etc/vault.d/mfa-config.env
  fi

  if [ -z "${MFA_METHOD_ID:-}" ] || ! vault read identity/mfa/method/totp/"$MFA_METHOD_ID" >/dev/null 2>&1; then
    MFA_METHOD_ID=$(vault list -format=json identity/mfa/method/totp 2>/dev/null | jq -r 'if type=="array" then .[0] // empty else empty end' || true)
    if [ -z "$MFA_METHOD_ID" ]; then
      MFA_METHOD_ID=$(vault write -field=method_id identity/mfa/method/totp \
        method_name="totp" \
        issuer="ABCcompany-Vault" \
        period=30 \
        key_size=20 \
        qr_size=200 \
        algorithm="SHA1" \
        digits=6)
    fi
  fi

  if [ -z "${MFA_GROUP_ID:-}" ] || ! vault read identity/group/id/"$MFA_GROUP_ID" >/dev/null 2>&1; then
    MFA_GROUP_ID=$(vault read -field=id identity/group/name/mfa-enforced-users 2>/dev/null || true)
    if [ -z "$MFA_GROUP_ID" ]; then
      MFA_GROUP_ID=$(vault write -field=id identity/group name="mfa-enforced-users" type="internal")
    fi
  fi

  vault write identity/mfa/login-enforcement/mfa-enforcement \
    mfa_method_ids="$MFA_METHOD_ID" \
    identity_group_ids="$MFA_GROUP_ID" >/dev/null

  cat <<ENVEOF > /etc/vault.d/mfa-config.env
MFA_METHOD_ID="$MFA_METHOD_ID"
MFA_GROUP_ID="$MFA_GROUP_ID"
ENVEOF
  chmod 600 /etc/vault.d/mfa-config.env
}

set_entity_mfa_enforcement() {
  local TARGET_ENTITY_ID="$1"
  local MODE="$2"
  ensure_mfa_infrastructure

  local CURRENT_MEMBERS
  CURRENT_MEMBERS=$(vault read -format=json identity/group/id/"$MFA_GROUP_ID" 2>/dev/null | jq -r '.data.member_entity_ids[]?' || true)

  local UPDATED_MEMBERS=""
  if [ "$MODE" == "add" ]; then
    UPDATED_MEMBERS=$(printf "%s\n%s\n" "$CURRENT_MEMBERS" "$TARGET_ENTITY_ID" | awk 'NF && !seen[$0]++' | paste -sd, -)
  else
    UPDATED_MEMBERS=$(printf "%s\n" "$CURRENT_MEMBERS" | grep -Fxv "$TARGET_ENTITY_ID" | awk 'NF && !seen[$0]++' | paste -sd, - || true)
  fi

  vault write identity/group/id/"$MFA_GROUP_ID" \
    name="mfa-enforced-users" \
    member_entity_ids="$UPDATED_MEMBERS" >/dev/null
}

generate_user_totp() {
  local TARGET_ENTITY_ID="$1"
  ensure_mfa_infrastructure

  vault write identity/mfa/method/totp/admin-destroy \
    method_id="$MFA_METHOD_ID" \
    entity_id="$TARGET_ENTITY_ID" >/dev/null 2>&1 || true

  local MFA_JSON
  MFA_JSON=$(vault write -format=json identity/mfa/method/totp/admin-generate \
    method_id="$MFA_METHOD_ID" \
    entity_id="$TARGET_ENTITY_ID")

  GENERATED_TOTP_BARCODE=$(echo "$MFA_JSON" | jq -r '.data.barcode')
  GENERATED_TOTP_URL=$(echo "$MFA_JSON" | jq -r '.data.url')
  GENERATED_TOTP_SECRET=$(echo "$GENERATED_TOTP_URL" | sed -n 's/.*secret=\([^&]*\).*/\1/p')
}

parse_roles_to_policies() {
  local ROLES_INPUT
  ROLES_INPUT=$(echo "$1" | tr '[:upper:]' '[:lower:]' | tr -d ' ')
  local POLICY_LIST=("employee-base" "personal-vault")

  IFS=',' read -ra ROLE_ARRAY <<< "$ROLES_INPUT"
  for ROLE in "${ROLE_ARRAY[@]}"; do
    case "$ROLE" in
      engineer|role-engineer)
        POLICY_LIST+=("role-engineer") ;;
      devops|role-devops)
        POLICY_LIST+=("role-devops") ;;
      network|role-network)
        POLICY_LIST+=("role-network") ;;
      hr|role-hr)
        POLICY_LIST+=("role-hr") ;;
      useradmin|user-admin|role-user-admin)
        POLICY_LIST+=("role-user-admin") ;;
      general|employee-base|personal-vault)
        ;;
      intern)
        POLICY_LIST+=("role-engineer") ;;
      superadmin|admin|vault-admin)
        POLICY_LIST+=("role-user-admin" "role-devops" "role-engineer" "role-hr" "role-network" "vault-admin") ;;
      *)
        err "Unknown role '$ROLE'. Valid roles: engineer, devops, network, hr, useradmin, general, intern, superadmin"
        return 1 ;;
    esac
  done

  printf "%s\n" "${POLICY_LIST[@]}" | awk '!seen[$0]++' | paste -sd, -
}

sync_user_identity_and_policies() {
  local USERNAME="$1"
  local ACTIVE_POLICIES="$2"
  local INTENDED_POLICIES="$3"
  local PW_CHANGED_FLAG="$4"
  local LOGIN_LOWER
  LOGIN_LOWER=$(echo "$USERNAME" | tr '[:upper:]' '[:lower:]')

  local USERPASS_ACCESSOR
  USERPASS_ACCESSOR=$(vault auth list -format=json | jq -r '."userpass/".accessor')

  USER_ENTITY_ID=$(vault read -field=id identity/entity/name/"$USERNAME" 2>/dev/null || true)
  if [ -z "$USER_ENTITY_ID" ]; then
    USER_ENTITY_ID=$(vault write -field=id identity/entity \
      name="$USERNAME" \
      policies="$ACTIVE_POLICIES" \
      metadata="intended_policies=$INTENDED_POLICIES" \
      metadata="password_changed=$PW_CHANGED_FLAG")
  else
    vault write identity/entity/id/"$USER_ENTITY_ID" \
      policies="$ACTIVE_POLICIES" \
      metadata="intended_policies=$INTENDED_POLICIES" \
      metadata="password_changed=$PW_CHANGED_FLAG" >/dev/null
  fi

  local EXISTING_ALIAS
  EXISTING_ALIAS=$(vault read -format=json identity/entity/id/"$USER_ENTITY_ID" 2>/dev/null | jq -r --arg acc "$USERPASS_ACCESSOR" '.data.aliases[]? | select(.mount_accessor==$acc) | .id' || true)

  if [ -z "$EXISTING_ALIAS" ]; then
    vault write identity/entity-alias \
      name="$LOGIN_LOWER" \
      canonical_id="$USER_ENTITY_ID" \
      mount_accessor="$USERPASS_ACCESSOR" >/dev/null
  fi
}

generate_onboarding_files() {
  local USERNAME="$1"
  local PASSWORD_DISPLAY="$2"
  local ROLES_CSV="$3"
  local POLICIES="$4"
  local TOTP_SECRET="$5"
  local TOTP_URL="$6"
  local TOTP_BARCODE="$7"
  local FORCE_OVERWRITE="${8:-false}"

  validate_username "$USERNAME"
  local USER_DIR="${ONBOARDING_BASE}/${USERNAME}"

  if [ -d "$USER_DIR" ] && [ "$FORCE_OVERWRITE" == "prompt" ]; then
    warn "Onboarding directory '$USER_DIR' already exists."
    read -rp "Do you want to archive the existing directory and generate fresh files? [y/N]: " OVR_ANS
    if [[ "$OVR_ANS" =~ ^[Yy]$ ]]; then
      local BACKUP_DIR="${USER_DIR}.bak.$(date +%Y%m%d_%H%M%S)"
      mv "$USER_DIR" "$BACKUP_DIR"
      info "Archived previous onboarding directory to: $BACKUP_DIR"
    else
      err "Aborted to prevent overwriting existing onboarding directory '$USER_DIR'."
      exit 1
    fi
  fi

  local STAGE_DIR
  STAGE_DIR=$(mktemp -d "${ONBOARDING_BASE}/.staging_${USERNAME}_XXXXXX")
  chmod 700 "$STAGE_DIR"
  trap 'rm -rf "$STAGE_DIR" 2>/dev/null || true' RETURN

  local MANUAL_FILE="${STAGE_DIR}/${USERNAME}_Vault_User_Manual.md"
  local CRED_HTML_FILE="${STAGE_DIR}/${USERNAME}_Confidential_Credentials_and_MFA.html"
  local QR_PNG_FILE="${STAGE_DIR}/${USERNAME}_mfa_qr.png"
  local META_JSON_FILE="${STAGE_DIR}/onboarding_metadata.json"
  local CREATED_DATE
  CREATED_DATE=$(date +"%Y-%m-%d %H:%M:%S %Z")

  local ASSIGNED_ITEMS=()
  vault kv get -mount=myvault assigned/"$USERNAME"/pc >/dev/null 2>&1 && ASSIGNED_ITEMS+=("assigned/$USERNAME/pc (Workstation Login, Static IP & MAC Address)")
  vault kv get -mount=myvault assigned/"$USERNAME"/erp >/dev/null 2>&1 && ASSIGNED_ITEMS+=("assigned/$USERNAME/erp (Employee ID & Corporate ERP Credentials)")
  vault kv get -mount=myvault assigned/"$USERNAME"/vnc >/dev/null 2>&1 && ASSIGNED_ITEMS+=("assigned/$USERNAME/vnc (Dedicated VNC Design Server IP, Port & Password)")

  cat <<MDEOF > "$MANUAL_FILE"
# ABCcompany — HashiCorp Vault User Manual & Role Guide

**Prepared For User:** \`${USERNAME}\`  
**Document Generated On:** ${CREATED_DATE}  
**Vault Server URL:** \`${VAULT_ADDR}/ui\`  
**Assigned Role(s):** \`${ROLES_CSV}\`  
**Assigned Security Policies:** \`${POLICIES}\`

> **Security Notice:** For your security, this manual contains **no passwords, TOTP seeds, or secret keys**. Your initial temporary password and Authenticator App QR code are provided separately by your Vault Administrator.

---

## 1. Summary of Your Roles, Policies & Permissions

| Policy Name | Status on Your Account | Permission Summary |
| :--- | :--- | :--- |
| \`must-change-password\` | Active **ONLY** before first password change | Blocks all access to \`myvault/*\` until you change your initial temporary password. |
| \`employee-base\` | Unlocked immediately after password change | Read \`shared/*\`, read your own \`assigned/${USERNAME}/*\`, use \`private-channel/*\`, and update your own password. |
| \`personal-vault\` | Unlocked immediately after password change | Full Read/Write/Create/Delete inside \`personal-vault/${USERNAME}/*\` (100% private to you). |
MDEOF

  [[ "$POLICIES" == *"role-engineer"* ]]   && echo "| \`role-engineer\` | Assigned | Read access to \`devops/local/eda-tools/*\` and \`devices/lab-equipment/*\`. |" >> "$MANUAL_FILE"
  [[ "$POLICIES" == *"role-hr"* ]]         && echo "| \`role-hr\` | Assigned | Full Read/Write management of \`shared/erp/*\`, \`shared/portals/*\`, and employee \`erp\` & \`pc\` records. |" >> "$MANUAL_FILE"
  [[ "$POLICIES" == *"role-network"* ]]    && echo "| \`role-network\` | Assigned | Full Read/Write management of \`devices/*\`, \`shared/wifi/*\`, and employee \`pc\` & \`vnc\` records. |" >> "$MANUAL_FILE"
  [[ "$POLICIES" == *"role-devops"* ]]     && echo "| \`role-devops\` | Assigned | Full Read/Write/Create/Delete across \`devops/cloud/*\`, \`devops/local/*\`, \`devices/*\`, \`shared/*\`, and \`assigned/*\`. |" >> "$MANUAL_FILE"
  [[ "$POLICIES" == *"role-user-admin"* ]] && echo "| \`role-user-admin\` | Assigned | Delegated permission to create new Vault users, assign roles, and reset user MFA/passwords. |" >> "$MANUAL_FILE"
  [[ "$POLICIES" == *"vault-admin"* ]]     && echo "| \`vault-admin\` | Assigned | Full Vault Super-Administrator privileges (System, Policies, Auth, Users, and DR Snapshots). |" >> "$MANUAL_FILE"

  cat <<MDEOF >> "$MANUAL_FILE"

---

## 2. Mandatory First-Login Procedure (MFA + Forced Password Change)

Your account is protected by a **First-Login Password Gate**. Until you change your initial temporary password, Vault **blocks all access** to \`myvault/*\`.

1. **Pair Your Authenticator App:** Scan the MFA QR code provided separately by your administrator using Google Authenticator or Microsoft Authenticator.
2. **Sign In to the Vault Web UI:** Open **\`${VAULT_ADDR}/ui\`**, choose **Method: Username**, enter \`${USERNAME}\` and your initial temporary password, and enter your **6-digit Authenticator App MFA code**.
3. **Change Your Password to Unlock the Vault:**
  - Click the **User Profile Icon** (top-right corner) $\rightarrow$ **Change password** (or run \`vault-change-password\` via CLI) and set your new password.
  - Within 1 second, the Vault Password Gate service unlocks your full policies (\`${POLICIES}\`) and resets your session. Sign back in with your new password and 6-digit MFA code.

---

## 3. How to Use Your Vault Folders (\`myvault/\`)

- **Shared Company Secrets (\`myvault/shared/*\`):** Browse \`shared/wifi/\`, \`shared/erp/\`, and \`shared/portals/\`.
- **Your Assigned Credentials (\`myvault/assigned/${USERNAME}/*\`)**: Click \`assigned/\`, type \`assigned/${USERNAME}/\` (with a trailing slash \`/\`), and click **View list**:
MDEOF

  if [ "${#ASSIGNED_ITEMS[@]}" -gt 0 ]; then
    for ITEM in "${ASSIGNED_ITEMS[@]}"; do
      echo "  * \`$ITEM\`" >> "$MANUAL_FILE"
    done
  else
    echo "  * *(No assigned hardware/ERP paths attached to this role)*" >> "$MANUAL_FILE"
  fi

  cat <<MDEOF >> "$MANUAL_FILE"
- **Your Private Personal Vault (\`myvault/personal-vault/${USERNAME}/*\`)**: Click \`personal-vault/\`, type \`personal-vault/${USERNAME}/\` (with a trailing slash \`/\`), and click **View list**. Only you can access this folder.
- **Peer-to-Peer Secret Sharing (\`myvault/private-channel/*\`)**:
  - Shared engineering secrets: \`private-channel/common/*\`
  - Your inbox: \`private-channel/${USERNAME}/*\`
  - Share privately with a coworker: Create secret at \`private-channel/<RECIPIENT-USERNAME>/${USERNAME}/<secret-name>\`
MDEOF

  if [ -n "$TOTP_BARCODE" ] && [ "$TOTP_BARCODE" != "null" ]; then
    cat <<HTMLEOF > "$CRED_HTML_FILE"
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Confidential Vault Credentials & MFA Setup - ${USERNAME}</title>
  <style>
    body { font-family: Arial, sans-serif; background: #f4f6f9; padding: 30px; color: #1f2937; }
    .card { max-width: 580px; margin: 0 auto; background: #ffffff; border-radius: 10px; padding: 28px; box-shadow: 0 4px 14px rgba(0,0,0,0.1); border-top: 6px solid #dc2626; }
    h2 { margin-top: 0; color: #111827; border-bottom: 2px solid #e5e7eb; padding-bottom: 10px; }
    .qr-box { text-align: center; margin: 20px 0; padding: 15px; background: #f9fafb; border: 1px dashed #d1d5db; border-radius: 8px; }
    code { background: #eef2ff; color: #1e40af; padding: 3px 6px; border-radius: 4px; font-size: 14px; word-break: break-all; }
    .meta { line-height: 1.9; font-size: 14px; }
    .warn { margin-top: 18px; padding: 12px; background: #fef2f2; border-left: 4px solid #dc2626; font-size: 13px; }
  </style>
</head>
<body>
  <div class="card">
    <h2>CONFIDENTIAL — One-Time Login & MFA Handover Card</h2>
    <div class="meta">
      <strong>Vault Web UI:</strong> <code>${VAULT_ADDR}/ui</code><br>
      <strong>Username:</strong> <code>${USERNAME}</code><br>
      <strong>Initial Temporary Password:</strong> <code>${PASSWORD_DISPLAY}</code><br>
      <strong>Assigned Policies (Unlocked After Password Change):</strong> <code>${POLICIES}</code>
    </div>
    <div class="qr-box">
      <p><strong>Step 1: Scan with Google Authenticator or Microsoft Authenticator</strong></p>
      <img src="data:image/png;base64,${TOTP_BARCODE}" alt="TOTP QR Code" width="200" height="200" />
      <p style="font-size:12px; color:#4b5563;">Manual Setup Key (Base32):<br><code>${TOTP_SECRET}</code></p>
    </div>
    <div class="warn">
      <strong>Mandatory First-Login Password Gate:</strong><br>
      Your account is locked in <code>must-change-password</code> mode until you sign in with this temporary password + 6-digit MFA code and change your password.<br><br>
      See <code>${USERNAME}_Vault_User_Manual.md</code> for your complete role and folder guide.
    </div>
  </div>
</body>
</html>
HTMLEOF

    if echo "$TOTP_BARCODE" | base64 -d > "$QR_PNG_FILE" 2>/dev/null; then
      chmod 600 "$QR_PNG_FILE"
    elif command -v qrencode >/dev/null 2>&1 && [[ "$TOTP_URL" == otpauth://* ]]; then
      qrencode -o "$QR_PNG_FILE" "$TOTP_URL" 2>/dev/null || true
      [ -f "$QR_PNG_FILE" ] && chmod 600 "$QR_PNG_FILE"
    fi
  fi

  jq -n \
    --arg username "$USERNAME" \
    --arg created_at "$CREATED_DATE" \
    --arg vault_addr "$VAULT_ADDR" \
    --arg roles "$ROLES_CSV" \
    --arg policies "$POLICIES" \
    '{username: $username, generated_at: $created_at, vault_server: $vault_addr, roles: $roles, target_policies: $policies}' \
    > "$META_JSON_FILE"

  chmod 640 "$MANUAL_FILE" "$META_JSON_FILE"
  [ -f "$CRED_HTML_FILE" ] && chmod 600 "$CRED_HTML_FILE"
  [ -f "$QR_PNG_FILE" ] && chmod 600 "$QR_PNG_FILE"

  mkdir -p "$USER_DIR"
  chmod 750 "$USER_DIR"
  cp -f "$STAGE_DIR"/* "$USER_DIR"/
  chown -R root:root "$USER_DIR"
}

create_user() {
  local USERNAME="$1"
  local PASSWORD="$2"
  local ROLES_CSV="$3"
  local OVERWRITE_MODE="${4:-prompt}"

  validate_username "$USERNAME"

  if [ -z "$PASSWORD" ] || [ "${#PASSWORD}" -lt 8 ]; then
    err "Initial password must be at least 8 characters long."
    exit 1
  fi

  local TARGET_POLICIES
  TARGET_POLICIES=$(parse_roles_to_policies "$ROLES_CSV")

  local ROLES_LOWER
  ROLES_LOWER=$(echo "$ROLES_CSV" | tr '[:upper:]' '[:lower:]')
  local CREATE_PC="false"
  local CREATE_ERP="false"
  local CREATE_VNC="false"

  if [[ "$ROLES_LOWER" == *"engineer"* || "$ROLES_LOWER" == *"devops"* || "$ROLES_LOWER" == *"network"* || "$ROLES_LOWER" == *"hr"* || "$ROLES_LOWER" == *"useradmin"* || "$ROLES_LOWER" == *"general"* || "$ROLES_LOWER" == *"superadmin"* || "$ROLES_LOWER" == *"admin"* ]]; then
    CREATE_PC="true"
    CREATE_ERP="true"
  fi

  if [[ "$ROLES_LOWER" == *"engineer"* || "$ROLES_LOWER" == *"devops"* || "$ROLES_LOWER" == *"intern"* || "$ROLES_LOWER" == *"superadmin"* || "$ROLES_LOWER" == *"admin"* ]]; then
    CREATE_VNC="true"
  fi

  info "Onboarding user '$USERNAME' on $VAULT_ADDR (Target policies: $TARGET_POLICIES)..."

  vault write auth/userpass/users/"$USERNAME" password="$PASSWORD" policies="$TARGET_POLICIES" >/dev/null
  sync_user_identity_and_policies "$USERNAME" "$TARGET_POLICIES" "$TARGET_POLICIES" "false"
  set_entity_mfa_enforcement "$USER_ENTITY_ID" "remove"

  if [ "$CREATE_PC" == "true" ] && ! vault kv get -mount=myvault assigned/"$USERNAME"/pc >/dev/null 2>&1; then
    vault kv put -mount=myvault assigned/"$USERNAME"/pc pc_hostname="" pc_username="$USERNAME" pc_password="" ip_address="" mac_address="" >/dev/null
  fi
  if [ "$CREATE_ERP" == "true" ] && ! vault kv get -mount=myvault assigned/"$USERNAME"/erp >/dev/null 2>&1; then
    vault kv put -mount=myvault assigned/"$USERNAME"/erp employee_id="$USERNAME" erp_url="" erp_username="$USERNAME" erp_password="" >/dev/null
  fi
  if [ "$CREATE_VNC" == "true" ] && ! vault kv get -mount=myvault assigned/"$USERNAME"/vnc >/dev/null 2>&1; then
    vault kv put -mount=myvault assigned/"$USERNAME"/vnc vnc_server_ip="" vnc_port="" vnc_display="" vnc_username="$USERNAME" vnc_password="" >/dev/null
  fi

  local USER_TOK
  USER_TOK=$(vault login -token-only -no-store -method=userpass username="$USERNAME" password="$PASSWORD")
  if ! VAULT_TOKEN="$USER_TOK" vault kv get -mount=myvault private-channel/"$USERNAME"/.init >/dev/null 2>&1; then
    VAULT_TOKEN="$USER_TOK" vault kv put -mount=myvault private-channel/"$USERNAME"/.init owner="$USERNAME" >/dev/null
  fi
  if ! VAULT_TOKEN="$USER_TOK" vault kv get -mount=myvault personal-vault/"$USERNAME"/.init >/dev/null 2>&1; then
    VAULT_TOKEN="$USER_TOK" vault kv put -mount=myvault personal-vault/"$USERNAME"/.init owner="$USERNAME" >/dev/null
  fi
  vault token revoke "$USER_TOK" >/dev/null 2>&1 || true

  vault write auth/userpass/users/"$USERNAME" policies="must-change-password" >/dev/null
  sync_user_identity_and_policies "$USERNAME" "must-change-password" "$TARGET_POLICIES" "false"

  generate_user_totp "$USER_ENTITY_ID"
  set_entity_mfa_enforcement "$USER_ENTITY_ID" "add"

  vault kv put -mount=myvault assigned/"$USERNAME"/.mfa-info \
    totp_secret="$GENERATED_TOTP_SECRET" \
    totp_url="$GENERATED_TOTP_URL" \
    totp_barcode="$GENERATED_TOTP_BARCODE" \
    roles_csv="$ROLES_CSV" \
    intended_policies="$TARGET_POLICIES" >/dev/null 2>&1 || true

  generate_onboarding_files "$USERNAME" "$PASSWORD" "$ROLES_CSV" "$TARGET_POLICIES" "$GENERATED_TOTP_SECRET" "$GENERATED_TOTP_URL" "$GENERATED_TOTP_BARCODE" "$OVERWRITE_MODE"

  ok "User '$USERNAME' created in First-Login Password Quarantine + Mandatory MFA!"
  echo "   -> Per-User Onboarding Dir   : ${ONBOARDING_BASE}/${USERNAME}/"
  echo "   -> Credential-Free Manual    : ${ONBOARDING_BASE}/${USERNAME}/${USERNAME}_Vault_User_Manual.md"
  echo "   -> Confidential Login/MFA QR : ${ONBOARDING_BASE}/${USERNAME}/${USERNAME}_Confidential_Credentials_and_MFA.html"
  echo "   -> Standalone MFA QR PNG     : ${ONBOARDING_BASE}/${USERNAME}/${USERNAME}_mfa_qr.png"
}

modify_user_roles() {
  local ACTION="$1"
  local USERNAME="$2"
  local ROLES_CSV="$3"

  validate_username "$USERNAME"

  if ! vault read auth/userpass/users/"$USERNAME" >/dev/null 2>&1; then
    err "User '$USERNAME' does not exist in userpass!"
    exit 1
  fi

  local ENTITY_JSON
  ENTITY_JSON=$(vault read -format=json identity/entity/name/"$USERNAME" 2>/dev/null || echo "{}")
  local CURRENT_INTENDED
  CURRENT_INTENDED=$(echo "$ENTITY_JSON" | jq -r '.data.metadata.intended_policies // empty')
  local PW_CHANGED
  PW_CHANGED=$(echo "$ENTITY_JSON" | jq -r '.data.metadata.password_changed // "true"')

  if [ -z "$CURRENT_INTENDED" ]; then
    CURRENT_INTENDED=$(vault read -format=json auth/userpass/users/"$USERNAME" | jq -r '.data.policies | join(",")')
  fi

  local TARGET_POLICIES
  TARGET_POLICIES=$(parse_roles_to_policies "$ROLES_CSV")

  local FINAL_POLICIES=""
  if [ "$ACTION" == "set" ]; then
    FINAL_POLICIES="$TARGET_POLICIES"
  elif [ "$ACTION" == "add" ]; then
    FINAL_POLICIES=$(printf "%s,%s" "$CURRENT_INTENDED" "$TARGET_POLICIES" | tr ',' '\n' | awk 'NF && !seen[$0]++' | paste -sd, -)
  elif [ "$ACTION" == "remove" ]; then
    local REMOVE_LIST=()
    IFS=',' read -ra R_ARR <<< "$(echo "$ROLES_CSV" | tr '[:upper:]' '[:lower:]' | tr -d ' ')"
    for R in "${R_ARR[@]}"; do
      case "$R" in
        engineer|role-engineer)       REMOVE_LIST+=("role-engineer") ;;
        devops|role-devops)           REMOVE_LIST+=("role-devops") ;;
        network|role-network)         REMOVE_LIST+=("role-network") ;;
        hr|role-hr)                   REMOVE_LIST+=("role-hr") ;;
        useradmin|user-admin|role-user-admin) REMOVE_LIST+=("role-user-admin") ;;
        superadmin|admin|vault-admin) REMOVE_LIST+=("vault-admin") ;;
        *) REMOVE_LIST+=("$R") ;;
      esac
    done
    local REGEX
    REGEX="^($(IFS='|'; echo "${REMOVE_LIST[*]}"))$"
    FINAL_POLICIES=$(echo "$CURRENT_INTENDED" | tr ',' '\n' | grep -Ev "$REGEX" | paste -sd, -)
    FINAL_POLICIES=$(printf "employee-base,personal-vault,%s" "$FINAL_POLICIES" | tr ',' '\n' | awk 'NF && !seen[$0]++' | paste -sd, -)
  fi

  local ACTIVE_POLS="$FINAL_POLICIES"
  if [ "$PW_CHANGED" != "true" ]; then
    ACTIVE_POLS="must-change-password"
  fi

  vault write auth/userpass/users/"$USERNAME" policies="$ACTIVE_POLS" >/dev/null
  sync_user_identity_and_policies "$USERNAME" "$ACTIVE_POLS" "$FINAL_POLICIES" "$PW_CHANGED"

  if [[ "$FINAL_POLICIES" == *"role-engineer"* || "$FINAL_POLICIES" == *"role-devops"* ]]; then
    if ! vault kv get -mount=myvault assigned/"$USERNAME"/vnc >/dev/null 2>&1; then
      vault kv put -mount=myvault assigned/"$USERNAME"/vnc vnc_server_ip="" vnc_port="" vnc_display="" vnc_username="$USERNAME" vnc_password="" >/dev/null
    fi
  fi

  local MFA_INFO_JSON SAVED_SECRET SAVED_URL SAVED_BARCODE
  MFA_INFO_JSON=$(vault kv get -format=json -mount=myvault assigned/"$USERNAME"/.mfa-info 2>/dev/null || echo "{}")
  SAVED_SECRET=$(echo "$MFA_INFO_JSON" | jq -r '.data.data.totp_secret // "Already Configured"')
  SAVED_URL=$(echo "$MFA_INFO_JSON" | jq -r '.data.data.totp_url // "Already Configured"')
  SAVED_BARCODE=$(echo "$MFA_INFO_JSON" | jq -r '.data.data.totp_barcode // empty')

  generate_onboarding_files "$USERNAME" "(Use your existing password)" "$FINAL_POLICIES" "$FINAL_POLICIES" "$SAVED_SECRET" "$SAVED_URL" "$SAVED_BARCODE" "force"
  ok "Updated permissions & refreshed manual in ${ONBOARDING_BASE}/${USERNAME}/!"
}

reset_user_mfa() {
  local USERNAME="$1"
  validate_username "$USERNAME"

  local ENTITY_JSON
  ENTITY_JSON=$(vault read -format=json identity/entity/name/"$USERNAME" 2>/dev/null || true)
  if [ -z "$ENTITY_JSON" ]; then
    err "Identity Entity for '$USERNAME' not found!"
    exit 1
  fi

  local ENTITY_ID INTENDED_POLS
  ENTITY_ID=$(echo "$ENTITY_JSON" | jq -r '.data.id')
  INTENDED_POLS=$(echo "$ENTITY_JSON" | jq -r '.data.metadata.intended_policies // "employee-base,personal-vault"')

  generate_user_totp "$ENTITY_ID"
  set_entity_mfa_enforcement "$ENTITY_ID" "add"

  vault kv put -mount=myvault assigned/"$USERNAME"/.mfa-info \
    totp_secret="$GENERATED_TOTP_SECRET" \
    totp_url="$GENERATED_TOTP_URL" \
    totp_barcode="$GENERATED_TOTP_BARCODE" \
    roles_csv="$INTENDED_POLS" \
    intended_policies="$INTENDED_POLS" >/dev/null 2>&1 || true

  generate_onboarding_files "$USERNAME" "(Use your existing password)" "$INTENDED_POLS" "$INTENDED_POLS" "$GENERATED_TOTP_SECRET" "$GENERATED_TOTP_URL" "$GENERATED_TOTP_BARCODE" "force"
  ok "Regenerated Authenticator MFA secret in ${ONBOARDING_BASE}/${USERNAME}/!"
}

delete_user() {
  local USERNAME="$1"
  local WIPE_DATA="${2:-prompt}"
  validate_username "$USERNAME"
  local LOGIN_LOWER
  LOGIN_LOWER=$(echo "$USERNAME" | tr '[:upper:]' '[:lower:]')

  info "Offboarding user '$USERNAME'..."

  local ENTITY_ID
  ENTITY_ID=$(vault read -field=id identity/entity/name/"$USERNAME" 2>/dev/null || true)
  if [ -n "$ENTITY_ID" ]; then
    set_entity_mfa_enforcement "$ENTITY_ID" "remove" || true
    vault write identity/entity/id/"$ENTITY_ID" disabled=true >/dev/null 2>&1 || true
    vault delete identity/entity/id/"$ENTITY_ID" >/dev/null 2>&1 || true
  fi

  vault delete auth/userpass/users/"$USERNAME" >/dev/null 2>&1 || true
  vault write -f sys/leases/revoke-prefix/auth/userpass/login/"$USERNAME" >/dev/null 2>&1 || true
  vault write -f sys/leases/revoke-prefix/auth/userpass/login/"$LOGIN_LOWER" >/dev/null 2>&1 || true
  rm -rf "${ONBOARDING_BASE:?}/${USERNAME}"

  if [ "$WIPE_DATA" == "prompt" ]; then
    read -rp "Do you also want to delete assigned/$USERNAME/* (pc, erp, vnc) and private-channel/$USERNAME/.init? [y/N]: " ANS
    [[ "$ANS" =~ ^[Yy]$ ]] && WIPE_DATA="yes" || WIPE_DATA="no"
  fi

  if [ "$WIPE_DATA" == "yes" ]; then
    for SUB in pc erp vnc .init .mfa-info; do
      vault kv metadata delete -mount=myvault assigned/"$USERNAME"/"$SUB" >/dev/null 2>&1 || true
    done
    vault kv metadata delete -mount=myvault private-channel/"$USERNAME"/.init >/dev/null 2>&1 || true
  fi

  ok "User '$USERNAME' and directory '${ONBOARDING_BASE}/${USERNAME}/' have been completely removed."
}

list_users() {
  ensure_mfa_infrastructure
  local MFA_MEMBERS
  MFA_MEMBERS=$(vault read -format=json identity/group/id/"$MFA_GROUP_ID" 2>/dev/null | jq -r '.data.member_entity_ids[]?' || true)

  echo -e "\n${CYAN}=========================== CURRENT VAULT USERS, PASSWORD GATE & ROLES ===========================${NC}"
  printf "%-13s | %-10s | %-18s | %-45s\n" "USERNAME" "MFA" "PASSWORD GATE" "ASSIGNED TARGET POLICIES"
  echo "--------------------------------------------------------------------------------------------------"
  local USERS
  USERS=$(vault list -format=json auth/userpass/users 2>/dev/null | jq -r '.[]' || true)
  for U in $USERS; do
    local E_JSON E_ID PW_CHG INTENDED_POLS ACTIVE_POLS MFA_STATE GATE_STATE
    E_JSON=$(vault read -format=json identity/entity/name/"$U" 2>/dev/null || echo "{}")
    E_ID=$(echo "$E_JSON" | jq -r '.data.id // empty')
    PW_CHG=$(echo "$E_JSON" | jq -r '.data.metadata.password_changed // "true"')
    INTENDED_POLS=$(echo "$E_JSON" | jq -r '.data.metadata.intended_policies // empty')
    ACTIVE_POLS=$(vault read -format=json auth/userpass/users/"$U" 2>/dev/null | jq -r '.data.policies | join(",")' || echo "unknown")
    [ -z "$INTENDED_POLS" ] && INTENDED_POLS="$ACTIVE_POLS"

    MFA_STATE="Exempt"
    if [ -n "$E_ID" ] && echo "$MFA_MEMBERS" | grep -Fxq "$E_ID"; then
      MFA_STATE="ENFORCED"
    fi

    if [ "$PW_CHG" == "false" ] || [[ "$ACTIVE_POLS" == *"must-change-password"* ]]; then
      GATE_STATE="LOCKED (1st Login)"
    else
      GATE_STATE="UNLOCKED"
    fi

    printf "%-13s | %-10s | %-18s | %-45s\n" "$U" "$MFA_STATE" "$GATE_STATE" "$INTENDED_POLS"
  done
  echo -e "==================================================================================================\n"
}

interactive_menu() {
  ensure_admin_auth
  while true; do
    echo -e "\n${CYAN}===========================================================================${NC}"
    echo -e "${GREEN}   ABCcompany VAULT USER, MFA, PASSWORD GATE & MANUAL MANAGER       ${NC}"
    echo -e "${CYAN}===========================================================================${NC}"
    echo "  Active Vault Server : $VAULT_ADDR"
    echo "  Onboarding Base Dir : $ONBOARDING_BASE/<username>/"
    echo "---------------------------------------------------------------------------"
    echo "  1) Create / Onboard New User (Creates /opt/vault-onboarding/<username>/)"
    echo "  2) Add Role(s) to Existing User"
    echo "  3) Remove Role(s) from Existing User"
    echo "  4) Replace / Set Exact Role(s) for Existing User"
    echo "  5) Reset User Temporary Password (Re-locks First-Login Password Gate)"
    echo "  6) Reset / Regenerate User Authenticator MFA Key & QR Card"
    echo "  7) List All Users, Password Gate Status, MFA & Assigned Policies"
    echo "  8) Delete / Offboard User"
    echo "  0) Exit"
    echo "---------------------------------------------------------------------------"
    read -rp "Select an option [0-8]: " CHOICE

    case "$CHOICE" in
      1)
        read -rp "Enter Username (e.g., rahim, karim, EMP-001): " U_NAME
        read -rsp "Enter Initial Temporary Password (min 8 chars): " U_PASS; echo ""
        echo "Available Roles: engineer, devops, network, hr, useradmin, general, intern, superadmin"
        read -rp "Enter Role(s) (comma-separated, e.g. devops,network,engineer): " U_ROLES
        create_user "$U_NAME" "$U_PASS" "$U_ROLES" "prompt"
        ;;
      2)
        list_users
        read -rp "Enter Username to ADD roles to: " U_NAME
        echo "Available Roles: engineer, devops, network, hr, useradmin, superadmin"
        read -rp "Enter Role(s) to ADD (comma-separated, e.g. devops,useradmin): " U_ROLES
        modify_user_roles "add" "$U_NAME" "$U_ROLES"
        ;;
      3)
        list_users
        read -rp "Enter Username to REMOVE roles from: " U_NAME
        echo "Available Roles: engineer, devops, network, hr, useradmin, superadmin"
        read -rp "Enter Role(s) to REMOVE (comma-separated, e.g. network,hr): " U_ROLES
        modify_user_roles "remove" "$U_NAME" "$U_ROLES"
        ;;
      4)
        list_users
        read -rp "Enter Username: " U_NAME
        echo "Available Roles: engineer, devops, network, hr, useradmin, general, intern, superadmin"
        read -rp "Enter NEW full Role list (e.g. engineer,useradmin): " U_ROLES
        modify_user_roles "set" "$U_NAME" "$U_ROLES"
        ;;
      5)
        read -rp "Enter Username to reset temporary password: " U_NAME
        validate_username "$U_NAME"
        read -rsp "Enter NEW Temporary Password for $U_NAME (min 8 chars): " U_PASS; echo ""
        local E_JSON INTENDED_POLS
        E_JSON=$(vault read -format=json identity/entity/name/"$U_NAME" 2>/dev/null || echo "{}")
        INTENDED_POLS=$(echo "$E_JSON" | jq -r '.data.metadata.intended_policies // "employee-base,personal-vault"')
        vault write auth/userpass/users/"$U_NAME" password="$U_PASS" policies="must-change-password" >/dev/null
        sync_user_identity_and_policies "$U_NAME" "must-change-password" "$INTENDED_POLS" "false"
        local MFA_INFO_JSON SAVED_SECRET SAVED_URL SAVED_BARCODE
        MFA_INFO_JSON=$(vault kv get -format=json -mount=myvault assigned/"$U_NAME"/.mfa-info 2>/dev/null || echo "{}")
        SAVED_SECRET=$(echo "$MFA_INFO_JSON" | jq -r '.data.data.totp_secret // "Already Configured"')
        SAVED_URL=$(echo "$MFA_INFO_JSON" | jq -r '.data.data.totp_url // "Already Configured"')
        SAVED_BARCODE=$(echo "$MFA_INFO_JSON" | jq -r '.data.data.totp_barcode // empty')
        generate_onboarding_files "$U_NAME" "$U_PASS" "$INTENDED_POLS" "$INTENDED_POLS" "$SAVED_SECRET" "$SAVED_URL" "$SAVED_BARCODE" "force"
        ok "Temporary password reset! '$U_NAME' must change password on next login to unlock Vault."
        ;;
      6)
        list_users
        read -rp "Enter Username to regenerate Authenticator MFA QR code: " U_NAME
        reset_user_mfa "$U_NAME"
        ;;
      7)
        list_users
        ;;
      8)
        list_users
        read -rp "Enter Username to DELETE / OFFBOARD: " U_NAME
        delete_user "$U_NAME" "prompt"
        ;;
      0)
        echo "Exiting."
        exit 0
        ;;
      *)
        warn "Invalid choice. Please enter 0-8."
        ;;
    esac
  done
}

if [ "$#" -eq 0 ]; then
  interactive_menu
  exit 0
fi

ensure_admin_auth

case "$1" in
  --list|-l)
    list_users
    ;;
  --add-role)
    [ "$#" -lt 3 ] && { err "Usage: create-vault-user --add-role <USERNAME> <ROLES_CSV>"; exit 1; }
    modify_user_roles "add" "$2" "$3"
    ;;
  --remove-role)
    [ "$#" -lt 3 ] && { err "Usage: create-vault-user --remove-role <USERNAME> <ROLES_CSV>"; exit 1; }
    modify_user_roles "remove" "$2" "$3"
    ;;
  --set-role|--update)
    [ "$#" -lt 3 ] && { err "Usage: create-vault-user --set-role <USERNAME> <ROLES_CSV>"; exit 1; }
    modify_user_roles "set" "$2" "$3"
    ;;
  --reset-mfa)
    [ "$#" -lt 2 ] && { err "Usage: create-vault-user --reset-mfa <USERNAME>"; exit 1; }
    reset_user_mfa "$2"
    ;;
  --delete|-d)
    [ "$#" -lt 2 ] && { err "Usage: create-vault-user --delete <USERNAME> [yes|no]"; exit 1; }
    delete_user "$2" "${3:-prompt}"
    ;;
  --help|-h)
    echo "Usage:"
    echo "  Interactive Menu : create-vault-user"
    echo "  Create User      : create-vault-user <USERNAME> <PASSWORD> <ROLES_CSV> [prompt|force]"
    echo "  Add Roles        : create-vault-user --add-role <USERNAME> <ROLES_CSV>"
    echo "  Remove Roles     : create-vault-user --remove-role <USERNAME> <ROLES_CSV>"
    echo "  Set Exact Roles  : create-vault-user --set-role <USERNAME> <ROLES_CSV>"
    echo "  Reset MFA QR     : create-vault-user --reset-mfa <USERNAME>"
    echo "  List Users       : create-vault-user --list"
    echo "  Delete User      : create-vault-user --delete <USERNAME> [yes|no]"
    ;;
  *)
    if [ "$#" -lt 3 ]; then
      err "Usage: create-vault-user <USERNAME> <PASSWORD> <ROLES_CSV>"
      exit 1
    fi
    create_user "$1" "$2" "$3" "${4:-prompt}"
    ;;
esac
EOF

chown root:root /usr/local/bin/create-vault-user
chmod 755 /usr/local/bin/create-vault-user
```

### Step 12.2: Verify `create-vault-user`
**Run on:** Vault server (`root`)

```bash
create-vault-user --list
```

**Expected Output:**
```text
=========================== CURRENT VAULT USERS, PASSWORD GATE & ROLES ===========================
USERNAME      | MFA        | PASSWORD GATE      | ASSIGNED TARGET POLICIES
--------------------------------------------------------------------------------------------------
vaultadmin    | Exempt     | UNLOCKED           | employee-base,personal-vault,role-user-admin,role-devops,role-engineer,role-hr,role-network,vault-admin
==================================================================================================
```

---

## 13. Stage 12: Moving Per-User Onboarding Files to a Linux Home Directory

### Step 13.1: Move Onboarding Package to `/home/<TARGET_LINUX_USER>/vault-onboarding/`
**Run on:** Vault server (`root` or via `sudo`)

```bash
VAULT_USERNAME="<VAULT_USERNAME>"
TARGET_LINUX_USER="<TARGET_LINUX_USER>"

SRC_DIR="/opt/vault-onboarding/${VAULT_USERNAME}"
DEST_BASE="/home/${TARGET_LINUX_USER}/vault-onboarding"
DEST_DIR="${DEST_BASE}/${VAULT_USERNAME}"

sudo mkdir -p "$DEST_BASE"
if [ -d "$DEST_DIR" ]; then
  sudo mv "$DEST_DIR" "${DEST_DIR}.bak.$(date +%Y%m%d_%H%M%S)"
fi

sudo mv "$SRC_DIR" "$DEST_DIR"
sudo chown -R "${TARGET_LINUX_USER}:${TARGET_LINUX_USER}" "$DEST_BASE"
sudo chmod 700 "$DEST_BASE" "$DEST_DIR"
sudo find "$DEST_DIR" -type f -exec chmod 600 {} +
sudo chmod 640 "${DEST_DIR}/${VAULT_USERNAME}_Vault_User_Manual.md" 2>/dev/null || true
```

### Step 13.2: Verify Onboarding Directory Permissions
**Run on:** Vault server (`root`)

```bash
ls -la "/home/<TARGET_LINUX_USER>/vault-onboarding/<VAULT_USERNAME>/"
```

**Expected Output:**
```text
drwx------ 2 jakir jakir 4096 Nov 18 11:00 .
drwx------ 3 jakir jakir 4096 Nov 18 11:00 ..
-rw------- 1 jakir jakir 2410 Nov 18 11:00 rahim_Confidential_Credentials_and_MFA.html
-rw-r----- 1 jakir jakir 3890 Nov 18 11:00 rahim_Vault_User_Manual.md
-rw------- 1 jakir jakir  820 Nov 18 11:00 rahim_mfa_qr.png
-rw------- 1 jakir jakir  215 Nov 18 11:00 onboarding_metadata.json
```

---

## 14. Stage 13: Populating Enterprise Secret Templates & Uploading Key Files

### Step 14.1: Populate Secret Templates in `myvault/`
**Run on:** Vault server (`root`, authenticated as `vaultadmin`)

```bash
# 1. Shared
vault kv put -mount=myvault shared/wifi/office-7th-floor ssid="" password="" security="" vlan=""
vault kv put -mount=myvault shared/wifi/office-11th-floor ssid="" password="" security="" vlan=""
vault kv put -mount=myvault shared/wifi/guest-network ssid="" password=""
vault kv put -mount=myvault shared/erp/portal-info erp_login_url="" hrms_portal_url="" support_email=""
vault kv put -mount=myvault shared/portals/internal-services gitlab_url="" website_url=""

# 2. Private channel
vault kv put -mount=myvault private-channel/common/eda-quick-tips shared_by="" calibre_drc_env=""
vault kv put -mount=myvault private-channel/common/test-server-temp-login shared_by="" server_ip="" temp_user="" temp_pass=""

# 3. DevOps
vault kv put -mount=myvault devops/cloud/aws/production/iam-root account_id="" access_key="" secret_key=""
vault kv put -mount=myvault devops/cloud/aws/production/ec2-calibre-server instance_id="" elastic_ip="" ssh_user=""
vault kv put -mount=myvault devops/local/server/proxmox-host idrac_ip="" admin_user="" admin_password=""

# 4. Devices
vault kv put -mount=myvault devices/network-gear/mikrotik-core-router management_ip="" winbox_port="" admin_user="" admin_password=""
vault kv put -mount=myvault devices/network-gear/omada-wifi-controller controller_url="" admin_user="" admin_password=""
vault kv put -mount=myvault devices/network-gear/tplink-switch-core switch_ip="" admin_user="" admin_password=""
vault kv put -mount=myvault devices/cctv/hikvision-nvr nvr_ip="" admin_user="" admin_password=""
vault kv put -mount=myvault devices/office-gear/printers-and-ups hp_laserjet_ip="" printer_admin_pin="" apc_smart_ups_ip=""

# 5. Optional: Upload SSH key file contents using the '@' prefix
if [ -f /home/ubuntu/key.pem ]; then
  vault kv put -mount=myvault devops/cloud/aws/production/ssh-key pem_file=@/home/ubuntu/key.pem
fi
```

### Step 14.2: Verify Populated Secret Templates
**Run on:** Vault server (`root`, authenticated as `vaultadmin`)

```bash
vault kv list -mount=myvault shared/wifi
vault kv list -mount=myvault devops/local/eda-tools
vault kv list -mount=myvault devices/network-gear
```

**Expected Output:**
```text
Keys
----
.init
guest-network
office-5th-floor
office-6th-floor
Keys
----
.init
license-servers
Keys
----
.init
mikrotik-core-ccr2004
omada-wifi-controller
```

---

## 15. Stage 14: Post-Reboot Unseal & Next Step (Backup Setup)

### Step 15.1: Unseal Vault After a Server Reboot
**Run on:** Vault server (`root`)

```bash
sudo su
export VAULT_ADDR=$(sed -n 's/^[[:space:]]*api_addr[[:space:]]*=[[:space:]]*"\([^"]*\)".*/\1/p' /etc/vault.d/vault.hcl | head -n 1)
export VAULT_CACERT="/etc/vault.d/tls/vault.crt"

# Run 3 times using 3 of your 5 Shamir Unseal Keys:
vault operator unseal
vault operator unseal
vault operator unseal
vault login -method=userpass username=vaultadmin
systemctl restart vault-password-gate.service
```

### Step 15.2: Verify Post-Reboot Unseal Status
**Run on:** Vault server (`root`)

```bash
vault status | grep -E "Sealed|HA Mode"
systemctl status vault-password-gate.service --no-pager
```

**Expected Output:**
```text
Sealed                  false
HA Mode                 active
```

> **Next Step:** Proceed immediately to **`02_vault_backup_setup.md`** to configure automated daily local backups in `/opt/`, automatic S3 bucket uploads, and `msmtp` email notifications.

---

## 16. Troubleshooting Reference

| Common Error / Symptom | Root Cause | Exact Fix |
| :--- | :--- | :--- |
| `x509: certificate has expired or is not yet valid` | The previous certificate was expired or server clock was out of sync. | Verify NTP time (`timedatectl status`) and regenerate the 5-year (`-days 1825`) certificate using **Section 5, Step 5.3**, then run `systemctl reload vault`. |
| `x509: cannot validate certificate for <IP> because it doesn't contain any IP SANs` | Certificate was generated without `-addext "subjectAltName=..."` or the server IP changed. | Re-run **Section 4, Step 4.1** (or **Step 5.3**) so `IP:${PRIMARY_VAULT_IP}` and `IP:127.0.0.1` are included in the SAN extension. |
| `WARNING! VAULT_ADDR and -address unset` | Current shell session did not load `/etc/profile.d/vault.sh`. | Run `source /etc/profile.d/vault.sh` and confirm `/etc/profile.d/vault.sh` has `chmod 644` permissions. |
| `Permission denied` when Vault starts or reads `/etc/vault.d/tls/vault.key` | The `vault` system user does not own `/etc/vault.d/tls/vault.key`. | Run `chown -R vault:vault /etc/vault.d/tls && chmod 750 /etc/vault.d/tls && chmod 600 /etc/vault.d/tls/vault.key && chmod 644 /etc/vault.d/tls/vault.crt`. |
| `error reading file: open /key.pem: no such file or directory` | Used `@/key.pem` (root directory `/`) instead of `@/home/ubuntu/key.pem`. | Always specify the full path after `@`, e.g., `vault kv put -mount=myvault devops/cloud/aws/production/ssh-key pem_file=@/home/ubuntu/key.pem`. |
