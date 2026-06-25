# CentOS 10 Automated Mail & BIND DNS Server

An automated DevOps pipeline using **Ansible** to deploy a production-grade mail ecosystem (**Postfix** for SMTP, **Dovecot** for IMAP) alongside a local **BIND DNS** master stack on a single **CentOS Stream 10** node.


## 🚀 Architectural Blueprint

- **SMTP Delivery Engine**: Postfix configured with non-relaying local safety controls.
- **IMAP/POP3 Sync Daemon**: Dovecot utilizing modern `Maildir/` per-user home structures.
- **Integrated DNS Service**: BIND automation that patches forward zone targets (`A`, `MX`) and reverse pointer routes (`PTR`) while incrementing serial values dynamically.
- **Security Engineering**: Credential hashing, firewalld integration, and Ansible Vault decoupling.

## 📁 Repository Schema

```text
├── inventory                # Infrastructure inventory architecture
├── setup_mail_and_dns.yml   # Master idempotent automation playbook
├── .gitignore               # Security exclusions mapping
└── README.md                # Project architecture documentation
```

## 🛠️ Deployment Instructions

### 1. Define Infrastructure Targets
Update `inventory.ini` with your target node's public or private deployment IP address:

```ini
[mailserver]
192.0.2.100
```

### 2. Encrypt Production Secrets
This project decouples sensitive strings using Ansible Vault. Provision your operational database credentials using the command line:

```bash
ansible-vault create vault.yml
```

Inside the encrypted file, define your target mail user system password:
```yaml
mail_password: "YourHighlySecurePasswordChangeMe"
```

### 3. Execute the Infrastructure Build
Launch the master configuration deployment. Type your vault decryption secret when prompted:

```bash
ansible-playbook setup_mail_and_dns.yml --ask-vault-pass
```

## 🔬 Cross-VM Integration Testing

To verify structural reliability from a secondary client VM node, execute a direct SMTP test payload injection over Port 25:

```bash
echo "Network VM Payload Test" | mail -s "VM Test" -S smtp="smtp://192.0.2.100:25" alice@example.com
```

Confirm arrival inside the isolated file tree on your mail server:
```bash
sudo cat /home/alice/Maildir/new/*
```

