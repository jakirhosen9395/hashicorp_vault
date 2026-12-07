# HashiCorp Vault – Manual Installation on Ubuntu

## 1. Update and Upgrade System

Update package repositories and upgrade installed packages:

```bash
sudo apt update
sudo apt upgrade -y
```

## 2. Install Prerequisites

Install the required packages before downloading Vault:

```bash
sudo apt install -y curl unzip ca-certificates
```

## 3. Download HashiCorp Vault

Switch to the /opt directory:

```bash
cd /opt
```

Download Vault version 2.2.2:

```bash
sudo curl -Lo /opt/vault.zip https://releases.hashicorp.com/vault/2.2.2/vault_2.2.2_linux_amd64.zip
```

## 4. Extract and Install Vault

Extract the downloaded archive:

```bash
sudo unzip vault.zip
```

Move the Vault binary to the system PATH:

```bash
sudo install -m 0755 vault /usr/local/bin/vault
```

Clean up downloaded and extracted files:

```bash
sudo rm -f /opt/vault.zip /opt/vault /opt/LICENSE.txt
```

## 5. Verify Installation

Check the installed Vault version:

```bash
vault version
```

Expected output:

```text
Vault v2.2.2
```

## 6. Start Vault in Development Mode

Start the Vault development server:

```bash
vault server -dev
```

**Note:** Development mode uses in-memory storage, automatically unseals Vault, and generates a root token. It is intended for testing and learning only, NOT for production.

## 7. Configure Vault CLI

Open another terminal and configure the Vault API address:

```bash
export VAULT_ADDR='http://127.0.0.1:8200'
```

Verify connectivity:

```bash
vault status
```

Check authentication:

```bash
vault token lookup
```

---

**Installation completed:** HashiCorp Vault v2.2.2

**Default API Address:** http://127.0.0.1:8200

**Installation Directory:** /usr/local/bin/vault

**Download Source:** https://releases.hashicorp.com/vault/