<div align="center">

# 🔐 IIS Crypto Automation & Templates

**Automating TLS/SSL protocols, Cipher Suites, and SCHANNEL configuration on Windows Server using IIS Crypto.**

[![Windows Server](https://shields.io)](https://microsoft.com)
[![IIS Crypto](https://shields.io)](https://nartac.com)
[![PowerShell](https://shields.io)](https://microsoft.com)
[![License: MIT](https://shields.io)](https://opensource.org)

</div>

---

## 📖 Overview

This repository contains battle-tested configuration templates (`.ictpl`) and PowerShell scripts to standardize cryptography (`SCHANNEL`) settings across Windows Servers. By leveraging the command-line version (`IISCryptoCli.exe`), you can safely enforce security policies at scale without manual GUI intervention.

### ✨ Key Features
* **Ready-to-Use Security Profiles:** Pre-configured templates for PCI DSS compliance, Best Practices, and Strict TLS 1.2/1.3.
* **Automated Registry Backups:** Exports current `SCHANNEL` registry keys prior to applying any modifications.
* **Zero-Touch Deployment:** Built for seamless integration into Ansible, GPO, SCCM, or CI/CD pipelines.

---

## 🚀 Quick Start

### 1. Prerequisites
* **OS:** Windows Server 2012 R2 / 2016 / 2019 / 2022 / 2025
* **Runtime:** [.NET Framework 4.6.2+](https://microsoft.com)
* **Binary:** `IISCryptoCli.exe` (download from the [official Nartac Software website](https://nartac.com))
* **Privileges:** Must be executed as `Administrator`

### 2. Installation via Winget (Optional)
```powershell
winget install -e --id NartacSoftwareInc.IISCryptoCLI
```

### 3. Deploying a Configuration
```powershell
# Clone the repository
git clone https://github.com
cd iis-crypto-automation

# Run the deployment script with automatic registry backup
.\scripts\Deploy-IISCrypto.ps1 -TemplatePath ".\templates\strict-tls12-tls13.ictpl" -Backup
```

---

## 🛡️ Available Templates (`/templates`)

| Template File | Enabled Protocols | Description & Use Case |
| :--- | :--- | :--- |
| `best-practices.ictpl` | TLS 1.2, TLS 1.3 | Optimal balance between modern security and backward compatibility for general web servers. |
| `strict-tls12-tls13.ictpl` | TLS 1.2 / 1.3 Only | Disables legacy SSL 2.0/3.0, TLS 1.0/1.1, and weak ciphers (RC4, 3DES, NULL). |
| `pci-dss-4.0.ictpl` | TLS 1.2, TLS 1.3 | Hardened configuration compliant with PCI DSS v4.0 security standards. |

---

## 💻 CLI Usage Examples

Direct execution using `IISCryptoCli.exe`:

```powershell
# Apply built-in Best Practices template and reboot immediately
IISCryptoCli.exe /template best /reboot

# Apply a custom template file without rebooting
IISCryptoCli.exe /template ".\templates\strict-tls12-tls13.ictpl"

# Create a manual backup of current SCHANNEL registry settings
IISCryptoCli.exe /backup "C:\Backups\schannel_backup.reg"
```

---

## ⚠️ Important Notes Before Deployment

> **Warning:** Changes to `SCHANNEL` settings take effect **only after a server reboot**.

1. **Legacy Compatibility:** Before disabling TLS 1.0/1.1, verify that your dependent applications (e.g., older SQL Server instances or .NET Framework < 4.6 apps) support TLS 1.2.
2. **Rollback Procedure:** If connectivity issues occur after rebooting, import the `.reg` file from your backup directory and restart the server.

---

## 🤝 Contributing

Pull requests are welcome! To contribute a new template or improve the automation scripts:
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/new-template`).
3. Commit your changes (`git commit -m 'Add new TLS 1.3 template'`).
4. Push to the branch (`git push origin feature/new-template`) and open a Pull Request.

---

## 📄 License

The scripts and templates in this repository are licensed under the **MIT License**. IIS Crypto itself is proprietary software developed by [Nartac Software](https://nartac.com).
