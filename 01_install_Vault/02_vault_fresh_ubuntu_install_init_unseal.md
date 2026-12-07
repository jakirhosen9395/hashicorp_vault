# HashiCorp Vault on Ubuntu: Installation, TLS, CLI Environment, Initialization & Operations

## 1. Scope and important design choices

This guide covers a fresh, single-node Ubuntu installation of HashiCorp Vault using the `file` storage backend and HTTPS.

- Example Vault version observed during this setup: `2.2.2`.
- Primary Vault address: `192.168.200.94`.
- Additional server interface address: `192.168.65.130`.
- Vault API port: `8200`.
- Vault data directory: `/opt/vault/data`.

**Important:** This is a single-node file-storage setup. `HA Enabled: false` is expected. For production high availability, design a multi-node Integrated Storage (Raft) cluster, tested backups, monitoring, and a trusted TLS certificate.

This guide deliberately uses:
1. `apt-mark hold vault` to prevent routine APT upgrades from changing the Vault package.
2. A system-wide `/etc/environment` configuration instead of editing each user's `~/.bashrc`.
3. A public TLS certificate copy in `/usr/local/share/ca-certificates/` so non-root CLI users can read it without granting them access to Vault's private key directory.
4. A certificate SAN containing every IP address clients may use. The `api_addr` remains one canonical address.

---

## 2. Update Ubuntu and install prerequisites

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl wget gpg lsb-release ca-certificates unzip openssl
```

If a kernel or core system package requires a reboot, schedule it and reconnect:

```bash
sudo reboot
```

---

## 3. Add the official HashiCorp APT repository

```bash
wget -O- https://apt.releases.hashicorp.com/gpg \
  | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" \
  | sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt update
```

---

## 4. Install Vault and freeze its APT package version

Install Vault:

```bash
sudo apt install -y vault
vault version
dpkg-query -W -f='${Package} ${Version}\n' vault
```

Prevent routine `apt upgrade` operations from upgrading Vault:

```bash
sudo apt-mark hold vault
```

Verify the hold:

```bash
apt-mark showhold
```

Expected output should include:

```text
vault
```

Now routine system updates can be run normally:

```bash
sudo apt update
sudo apt upgrade
```

APT will keep the held `vault` package at its installed version while upgrading other eligible packages.

### Unhold and deliberately upgrade Vault later

When you have reviewed the Vault release notes, planned a maintenance window, and taken a verified backup:

```bash
sudo apt-mark unhold vault
sudo apt update
sudo apt install --only-upgrade vault
vault version
```

After confirming the upgrade is successful, hold it again:

```bash
sudo apt-mark hold vault
apt-mark showhold
```

**Operational notes:**
- `apt-mark hold` is a package hold, not a substitute for security maintenance. It also blocks Vault security updates until you deliberately unhold and upgrade it.
- Review HashiCorp security advisories and release notes regularly.
- Do not use `apt-mark unhold` and upgrade a critical Vault server without a tested backup and rollback plan.
- An administrator can intentionally remove/override a hold; it is not an immutable security boundary.

---

## 5. Identify every server IP and choose one canonical Vault address

List all IPv4 addresses:

```bash
ip -4 -brief address
```

For this example:

```text
Primary / canonical address: 192.168.200.94
Additional interface address: 192.168.65.130
```

Set the canonical address for the remaining installation commands:

```bash
export VAULT_IP="192.168.200.94"
export VAULT_ALT_IP="192.168.65.130"
```

Choose the address that clients should normally use as `VAULT_ADDR`. It should be stable and reachable from the intended client network.

### Multiple-IP guidance

- Include **every IP address that clients may use** in the TLS certificate's Subject Alternative Name (SAN).
- Keep one canonical address in Vault's `api_addr`, preferably the management/client address.
- A client may temporarily use another certificate-covered IP by changing `VAULT_ADDR`.
- If an interface IP changes or a new client-facing IP is added, issue a new certificate with the updated SAN list and restart Vault after safely replacing the certificate.
- A stable internal DNS name is preferable when available. If using DNS, include the DNS name in the certificate SAN and use that DNS name consistently.
- The certificate SAN must match the exact IP or DNS name used in the URL. A matching Common Name alone is not sufficient.

---

## 6. Create a TLS certificate containing all client-facing IPs

Create the TLS directory:

```bash
sudo install -d -o vault -g vault -m 0750 /opt/vault/tls
```

For the two example addresses, create a self-signed certificate:

```bash
sudo openssl req -x509 -newkey rsa:4096 -sha256 -nodes -days 825 \
  -keyout /opt/vault/tls/tls.key \
  -out /opt/vault/tls/tls.crt \
  -subj "/CN=${VAULT_IP}" \
  -addext "subjectAltName=IP:${VAULT_IP},IP:${VAULT_ALT_IP},IP:127.0.0.1"
```

If the server has only one client-facing IP, remove `IP:${VAULT_ALT_IP}` from the SAN list. If there are more client-facing IPs, add another `,IP:x.x.x.x` entry for each one.

Set secure permissions:

```bash
sudo chown vault:vault /opt/vault/tls/tls.key /opt/vault/tls/tls.crt
sudo chmod 0640 /opt/vault/tls/tls.key
sudo chmod 0644 /opt/vault/tls/tls.crt
```

Inspect the certificate SAN and validity:

```bash
sudo openssl x509 -in /opt/vault/tls/tls.crt \
  -noout -subject -issuer -dates -ext subjectAltName
```

Verify that the certificate is readable by the Vault service account and that the private key is not made world-readable:

```bash
sudo -u vault test -r /opt/vault/tls/tls.crt && echo "Vault can read certificate: OK"
sudo -u vault test -r /opt/vault/tls/tls.key && echo "Vault can read private key: OK"
sudo stat -c '%A %U:%G %n' /opt/vault/tls/tls.key /opt/vault/tls/tls.crt
```

**Do not copy or expose `/opt/vault/tls/tls.key` to ordinary users.** Only the public certificate needs to be available to CLI clients.

---

## 7. Make the public certificate readable by non-root users

The Vault TLS directory is intentionally restricted. A normal user such as `ubuntu` may receive `Permission denied` when trying to read `/opt/vault/tls/tls.crt`. Do not solve this by making the private TLS directory or private key world-readable.

Instead, install a separate public certificate copy in the operating system's public CA directory:

```bash
sudo install -o root -g root -m 0644 \
  /opt/vault/tls/tls.crt \
  /usr/local/share/ca-certificates/vault-server.crt

sudo update-ca-certificates
```

Verify that an ordinary user can read the public certificate:

```bash
sudo -u ubuntu test -r /usr/local/share/ca-certificates/vault-server.crt \
  && echo "Non-root user can read public certificate: OK"
```

Replace `ubuntu` in that test with the actual non-root account name if different.

The public certificate is not a secret. The private key remains protected under `/opt/vault/tls/`.

When you renew or replace the Vault certificate, update this public copy and run `sudo update-ca-certificates` again.

---

## 8. Configure Vault

Back up the package-provided configuration:

```bash
sudo cp -a /etc/vault.d/vault.hcl \
  "/etc/vault.d/vault.hcl.backup.$(date +%Y%m%d-%H%M%S)"
```

Write the single-node configuration:

```bash
sudo tee /etc/vault.d/vault.hcl > /dev/null <<EOF
ui = true

api_addr = "https://${VAULT_IP}:8200"

storage "file" {
  path = "/opt/vault/data"
}

listener "tcp" {
  address       = "0.0.0.0:8200"
  tls_cert_file = "/opt/vault/tls/tls.crt"
  tls_key_file  = "/opt/vault/tls/tls.key"
}
EOF
```

Set ownership and permissions:

```bash
sudo chown vault:vault /etc/vault.d/vault.hcl
sudo chmod 0640 /etc/vault.d/vault.hcl
sudo install -d -o vault -g vault -m 0750 /opt/vault/data
```

**Configuration validation note:** Some Vault package versions/builds do not support `-verify-only`. Do not treat `flag provided but not defined: -verify-only` as proof that the configuration is invalid. Validate by starting the service and checking its status and logs.

---

## 9. Enable and start Vault

```bash
sudo systemctl enable vault
sudo systemctl restart vault
sudo systemctl status vault --no-pager
```

Confirm that Vault is listening:

```bash
sudo ss -lntp | grep ':8200'
```

Review service logs if necessary:

```bash
sudo journalctl -u vault -n 100 --no-pager
```

Expected service state:

```text
Active: active (running)
```

The listener uses `0.0.0.0:8200`, so it listens on all IPv4 interfaces. Restrict access with the host/network firewall; do not expose Vault directly to the public internet.

---

## 10. Configure Vault CLI variables system-wide (no per-user .bashrc edits)

Do **not** add Vault environment variables separately to `/root/.bashrc`, `/home/ubuntu/.bashrc`, or every user's shell file if all users should use the same Vault endpoint.

On Ubuntu, `/etc/environment` is a system-wide environment configuration file read by PAM login sessions. Edit it as root:


```bash
sudo tee -a /etc/environment > /dev/null <<EOF
VAULT_ADDR="https://192.168.200.94:8200"
VAULT_CACERT="/usr/local/share/ca-certificates/vault-server.crt"
EOF
```

System-wide Bash configuration

```bash
sudo tee /etc/profile.d/vault.sh > /dev/null <<'EOF'
export VAULT_ADDR="https://192.168.200.94:8200"
export VAULT_CACERT="/usr/local/share/ca-certificates/vault-server.crt"
EOF

sudo chmod 644 /etc/profile.d/vault.sh
```

Interactive Bash shell automatically load

```bash
sudo tee -a /etc/bash.bashrc > /dev/null <<'EOF'

# Load HashiCorp Vault environment variables
if [ -r /etc/profile.d/vault.sh ]; then
    . /etc/profile.d/vault.sh
fi
EOF
```

Save and exit. Then **log out completely and log back in** for the new system-wide environment to be applied to the login session.

Check as the normal user:

```bash
source /etc/environment
source /etc/profile.d/vault.sh
echo "$VAULT_ADDR"
echo "$VAULT_CACERT"
vault status
```

Check as root as well, using a fresh root login shell:

```bash
sudo -i
echo "$VAULT_ADDR"
echo "$VAULT_CACERT"
vault status
exit
```

Expected variable values:

```text
https://192.168.200.94:8200
/usr/local/share/ca-certificates/vault-server.crt
```

### Apply the variables immediately in the current shell (without logging out)

For the current Bash shell only:

```bash
export VAULT_ADDR="https://192.168.200.94:8200"
export VAULT_CACERT="/usr/local/share/ca-certificates/vault-server.crt"
```

This is temporary. `/etc/environment` will provide the values in new PAM login sessions.

### Use a different server IP for a particular command/session

If the alternate IP is included in the certificate SAN, a user can temporarily override the address:

```bash
VAULT_ADDR="https://192.168.65.130:8200" vault status
```

This changes the address only for that command. The system-wide default remains unchanged.

### Important permissions and sudo notes

- `/etc/environment` is managed by root and applies to PAM login sessions; ordinary users do not need permission to edit it.
- `/usr/local/share/ca-certificates/vault-server.crt` is public and readable by non-root users.
- `/opt/vault/tls/tls.key` must remain restricted to the Vault service account/authorized administrators.
- If a command is run through `sudo` and the environment is not preserved, use a fresh `sudo -i` login shell or explicitly set the variables for that command. Avoid broadly enabling `sudo` environment preservation as a workaround.
- If a user connects through a service or non-PAM session, verify how that session receives environment variables. `/etc/environment` is intended for PAM-managed login sessions.

---

## 11. Firewall configuration

First inspect UFW:

```bash
sudo ufw status verbose
```

If UFW is active, allow only trusted client networks. For example, if clients from both listed subnets need access:

```bash
sudo ufw allow from 192.168.200.0/24 to any port 8200 proto tcp
sudo ufw allow from 192.168.65.0/24 to any port 8200 proto tcp
sudo ufw status numbered
```

Only add the second rule if that network is genuinely trusted and requires access. If your actual client subnet differs, replace the example subnet with the correct one.

Do not expose port `8200` to the public internet. Port `8201` is for cluster communication and is not required by clients for this single-node setup.

---

## 12. Pre-initialization validation checklist

Run these checks before initializing Vault:

```bash
sudo systemctl is-enabled vault
sudo systemctl is-active vault
sudo ss -lntp | grep ':8200'

sudo openssl x509 -in /opt/vault/tls/tls.crt \
  -noout -ext subjectAltName

sudo -u vault test -r /opt/vault/tls/tls.crt && echo "Vault certificate permission: OK"
sudo -u vault test -r /opt/vault/tls/tls.key && echo "Vault private key permission: OK"
sudo -u vault test -w /opt/vault/data && echo "Vault storage permission: OK"

sudo -u ubuntu test -r /usr/local/share/ca-certificates/vault-server.crt \
  && echo "Non-root CA certificate permission: OK"

vault status
```

Replace `ubuntu` with the intended non-root CLI user if necessary.

Before initialization, `vault status` should report:

```text
Initialized        false
Sealed             true
```

This is normal for a fresh, not-yet-initialized Vault.

---

## 13. Initialize Vault — run only once

Only after confirming that the service, TLS, environment variables, permissions, and firewall are correct, initialize the storage:

```bash
vault operator init -key-shares=5 -key-threshold=3
```

Vault displays five unseal key shares and one initial root token.

**CRITICAL — Protect the output:**
- Store each unseal share securely and separately according to your organization's key-custody procedure.
- Ensure at least three authorized key holders can access their shares when recovery is required.
- Store the initial root token in an approved secure location and use it only for initial administration.
- Never paste unseal keys or tokens into tickets, chat, shell scripts, source control, or this documentation.
- Do not run `vault operator init` again against an already initialized storage backend. Initialization is not a reset operation.

---

## 14. Unseal Vault

With five shares and a threshold of three, three different shares are required.

Run the command and enter the first share at the prompt:

```bash
vault operator unseal
```

Repeat with two other distinct shares:

```bash
vault operator unseal
vault operator unseal
```

Do not put the unseal key directly in the command argument or shell history.

Verify:

```bash
vault status
```

Expected important fields:

```text
Initialized     true
Sealed          false
Storage Type    file
HA Enabled      false
```

---

## 15. Log in and verify

```bash
vault login
```

Enter the initial root token at the prompt. Avoid placing the token directly on the command line.

Verify the authenticated token:

```bash
vault token lookup
```

The root token is highly privileged. Create least-privilege policies and named admin identities for routine work. Secure or revoke the initial root token according to your organization's access procedure.

---

## 16. Open the Vault UI

Open the canonical URL from a client that can reach the server:

```text
https://192.168.200.94:8200
```

If using another IP, it must be present in the certificate SAN and allowed by the firewall.

Because this guide uses a self-signed certificate, clients must trust the certificate. For production, use a certificate issued by your organization's trusted internal CA or a public CA.

---

## 17. Useful operational commands

```bash
# Service
sudo systemctl status vault --no-pager
sudo systemctl restart vault
sudo systemctl stop vault
sudo systemctl start vault
sudo journalctl -u vault -f

# Vault status and version
vault status
vault version

# APT package hold
apt-mark showhold
sudo apt-mark hold vault
sudo apt-mark unhold vault

# Check environment
echo "$VAULT_ADDR"
echo "$VAULT_CACERT"

# Check public certificate permissions
ls -l /usr/local/share/ca-certificates/vault-server.crt
```

---

## 18. Important operational notes

- **Restart and unseal:** With Shamir seal, Vault normally starts sealed after a service or server restart. Enter three distinct unseal shares again.
- **Data persistence:** Vault data is stored under `/opt/vault/data`. Protect this directory and include it in a tested backup plan.
- **Backups:** This guide uses the `file` backend. Do not use the Raft snapshot command as a backup for this configuration. Arrange consistent, tested backups using a Vault-appropriate procedure.
- **TLS:** A self-signed certificate is suitable only for controlled bootstrap/testing. Use a trusted CA certificate for real users and systems.
- **Certificate renewal:** When replacing the server certificate, preserve the SAN entries for every client-facing IP/DNS name. Update the public certificate copy, refresh the OS trust store if needed, and restart Vault during a maintenance window.
- **High availability:** A single file-backend node has no HA. For production HA, design a multi-node Integrated Storage (Raft) cluster and test recovery before storing critical secrets.
- **Unseal keys:** Losing the required number of unseal shares can make the Vault data unrecoverable. Maintain protected, tested recovery procedures.
- **APT hold:** A held Vault package will not receive routine APT security/version upgrades. Review advisories regularly and deliberately unhold, upgrade, validate, and re-hold it.
- **Access control:** Since the listener binds to all IPv4 interfaces, enforce network restrictions with UFW and upstream firewalls/security groups.

---

## Official documentation

- Installation: https://developer.hashicorp.com/vault/docs/install
- Configuration: https://developer.hashicorp.com/vault/docs/configuration
- Initialize: https://developer.hashicorp.com/vault/docs/commands/operator/init
- Unseal: https://developer.hashicorp.com/vault/docs/commands/operator/unseal
- Production hardening: https://developer.hashicorp.com/vault/docs/concepts/production-hardening
- APT package hold: https://manpages.ubuntu.com/manpages/jammy/en/man8/apt-mark.8.html
