# OSS Audit Project — Git

## 👤 Student Details

- **Name:** Vatsal Mahajan
- **Software Chosen:** Git (Version Control System)

## 📜 Project Overview

This project is an audit of the open-source software Git, focusing on its philosophy, Linux usage, and practical scripting tasks. The repository includes 5 shell scripts demonstrating Linux and open-source concepts.

## 📄 Project Report

[View Report](https://github.com/VatsalCodes44/OSS-Audit-24BCE10256/blob/main/Project_Report/OSS_Audit_24BCE10256.pdf)

## 📂 Scripts Description

### 1. system_identity.sh — System Identity Report

**What it does:**

- Displays system information:
  - Kernel version
  - Current user
  - System uptime
  - Date and time

**Concepts used:**

- `uname`, `whoami`, `uptime`, `date`
- `echo`

### 2. package_inspector.sh — FOSS Package Inspector

**What it does:**

- Checks if Git is installed
- Displays package details

**Concepts used:**

- `dpkg -l`
- `grep`

### 3. disk_auditor.sh — Disk Usage Auditor

**What it does:**

- Shows disk usage of:
  - `/etc`
  - `/var/log`
  - `/home`
  - `/usr/bin`
  - `/tmp`

**Concepts used:**

- `du`

### 4. log_analyzer.sh — Log File Analyzer

**What it does:**

- Reads a log file
- Counts lines containing "error"

**Concepts used:**

- `grep`
- `wc -l`

### 5. manifesto.sh — Open Source Manifesto Generator

**What it does:**

- Takes user input
- Generates a personalized statement

**Concepts used:**

- `read`
- String handling

## ⚙️ How to Run

Navigate to your project directory and set execute permissions:

```bash
cd path/to/project
chmod +x scripts/*.sh
```

Run individual scripts:

```bash
./scripts/system_identity.sh
./scripts/package_inspector.sh
./scripts/disk_auditor.sh
./scripts/log_analyzer.sh /var/log/syslog
./scripts/manifesto.sh
```

## 📦 Dependencies

- Linux / WSL
- Bash
- Core utilities: `grep`, `du`, `wc`, `uname`, `uptime`
- `dpkg` (Debian-based systems)

## ⚠️ Notes

- Use Linux / WSL environment
- Some scripts may require `sudo` privileges
- Ensure log file exists before running log_analyzer.sh

## 🚀 Conclusion

This project demonstrates how Git integrates with Linux and how shell scripting automates system tasks.
