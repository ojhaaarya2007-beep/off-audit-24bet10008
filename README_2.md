# 🐍 OSS Audit — Python

**The Open Source Audit | VITyarthi Capstone Project**

---

## 👤 Student Details

| Field | Details |
|---|---|
| **Name** | Aarya Ojha |
| **Registration Number** | 24BET10008 |
| **Course** | Open Source Software |
| **Chosen Software** | Python (PSF License) |
| **Repository** | `oss-audit-24BET10008` |

---

## 📁 Repository Structure

```
oss-audit-24BET10008/
│
├── README.md                  ← You are here
├── report/
│   └── OSS_Audit_Report.pdf   ← Full project report (12–16 pages)
│
└── scripts/
    ├── script1_system_identity.sh       ← System Identity Report
    ├── script2_package_inspector.sh     ← FOSS Package Inspector
    ├── script3_disk_permission.sh       ← Disk and Permission Auditor
    ├── script4_log_analyzer.sh          ← Log File Analyzer
    └── script5_manifesto_generator.sh   ← Open Source Manifesto Generator
```

---

## 📜 About the Chosen Software — Python

Python is a high-level, interpreted, general-purpose programming language created by **Guido van Rossum** and first released in **1991**. It is licensed under the **Python Software Foundation (PSF) License**, a permissive open-source license that allows free use, modification, and distribution. Python's design philosophy emphasizes code readability and simplicity, making it one of the most widely used programming languages in the world today.

---

## 💻 Shell Scripts — Description & Usage

### Prerequisites

All scripts must be run on a **Linux system** (Ubuntu/Debian or RHEL/Fedora based). Ensure the following are available:

```bash
# Check bash version
bash --version

# For Script 2 — ensure python3 is installed
python3 --version

# For Script 4 — a log file is needed (e.g., /var/log/syslog)
ls /var/log/
```

---

### Script 1 — System Identity Report

**File:** `scripts/script1_system_identity.sh`

**Description:** Displays a formatted welcome screen showing the Linux distribution, kernel version, current user, home directory, system uptime, current date/time, and a note about the OS license.

**Concepts Used:** Variables, `echo`, command substitution `$()`, basic output formatting.

**How to Run:**
```bash
chmod +x scripts/script1_system_identity.sh
./scripts/script1_system_identity.sh
```

**Expected Output:**
```
================================
 Open Source Audit — Aarya Ojha
================================
Kernel  : 5.15.0-91-generic
User    : aarya
Uptime  : up 2 hours, 14 minutes
Distro  : Ubuntu 22.04.3 LTS
Date    : Tuesday 31 March 2026
License : Linux Kernel is licensed under GPL v2
```

---

### Script 2 — FOSS Package Inspector

**File:** `scripts/script2_package_inspector.sh`

**Description:** Checks whether Python is installed on the system, retrieves its version and package details using `dpkg` or `rpm`, and uses a `case` statement to print a philosophy note about the software.

**Concepts Used:** `if-then-else`, `case` statement, `dpkg -l` / `rpm -qi`, pipe with `grep`.

**How to Run:**
```bash
chmod +x scripts/script2_package_inspector.sh
./scripts/script2_package_inspector.sh
```

**Expected Output:**
```
python3 is installed.
Version : 3.10.12
License : PSF License
Summary : An interactive high-level object-oriented language
Python: a language shaped entirely by community — free, open, and powerful.
```

---

### Script 3 — Disk and Permission Auditor

**File:** `scripts/script3_disk_permission.sh`

**Description:** Loops through key system directories (`/etc`, `/var/log`, `/home`, `/usr/bin`, `/tmp`) and prints the permissions, owner, group, and disk usage for each. Also checks Python's config directory.

**Concepts Used:** `for` loop, `du`, `ls -ld`, `awk`, `cut`.

**How to Run:**
```bash
chmod +x scripts/script3_disk_permission.sh
./scripts/script3_disk_permission.sh
```

**Expected Output:**
```
Directory Audit Report
----------------------
/etc       => Permissions: drwxr-xr-x root root | Size: 3.4M
/var/log   => Permissions: drwxrwxr-x root syslog | Size: 45M
/home      => Permissions: drwxr-xr-x root root | Size: 1.2G
/usr/bin   => Permissions: drwxr-xr-x root root | Size: 456M
/tmp       => Permissions: drwxrwxrwt root root | Size: 8.0K
```

---

### Script 4 — Log File Analyzer

**File:** `scripts/script4_log_analyzer.sh`

**Description:** Reads a log file line by line, counts occurrences of a given keyword (default: `error`), and prints a summary along with the last 5 matching lines.

**Concepts Used:** `while read` loop, `if-then`, counter variables, command-line arguments (`$1`, `$2`).

**How to Run:**
```bash
chmod +x scripts/script4_log_analyzer.sh

# Basic usage (searches for 'error' by default)
./scripts/script4_log_analyzer.sh /var/log/syslog

# Custom keyword
./scripts/script4_log_analyzer.sh /var/log/syslog WARNING
```

**Expected Output:**
```
Keyword 'error' found 12 times in /var/log/syslog
--- Last 5 matching lines ---
Mar 31 10:22:01 kernel: [error] disk timeout detected
...
```

---

### Script 5 — Open Source Manifesto Generator

**File:** `scripts/script5_manifesto_generator.sh`

**Description:** Interactively asks the user 3 questions, then generates a personalised open-source philosophy statement and saves it to a `.txt` file named after the current user.

**Concepts Used:** `read` for user input, string concatenation, file writing with `>` and `>>`, `date` command.

**How to Run:**
```bash
chmod +x scripts/script5_manifesto_generator.sh
./scripts/script5_manifesto_generator.sh
```

**Expected Interaction:**
```
Answer three questions to generate your manifesto.

1. Name one open-source tool you use every day: Python
2. In one word, what does 'freedom' mean to you? Openness
3. Name one thing you would build and share freely: a data toolkit

Manifesto saved to manifesto_aarya.txt
```

---

## 🔗 Dependencies

| Dependency | Purpose | Install Command |
|---|---|---|
| `bash` | Run all scripts | Pre-installed on Linux |
| `python3` | Script 2 package check | `sudo apt install python3` |
| `dpkg` / `rpm` | Package info | Pre-installed (distro-specific) |
| `awk`, `du`, `df` | Disk/permission audit | Pre-installed on Linux |
| `grep` | Log keyword search | Pre-installed on Linux |

---

## 📋 Submission Checklist

- [x] Public GitHub repository named `oss-audit-24BET10008`
- [x] `README.md` present in repository root
- [x] All 5 shell scripts in `scripts/` directory
- [x] Project Report PDF in `report/` directory
- [x] Submitted on VITyarthi portal with GitHub link

---

## 📚 References

- [Python Official Website](https://www.python.org)
- [PSF License](https://docs.python.org/3/license.html)
- [GNU Free Software Definition](https://www.gnu.org/philosophy/free-sw.html)
- [Open Source Initiative](https://opensource.org/osd)
- [The Linux Command Line — William Shotts](http://linuxcommand.org)

---

*Submitted as part of the Open Source Software Capstone Project — VITyarthi*
