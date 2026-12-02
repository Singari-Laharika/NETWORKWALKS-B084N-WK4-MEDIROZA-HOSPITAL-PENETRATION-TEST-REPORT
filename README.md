<div align="center">

# NETWORKWALKS-WEEK4-MEDIROZA-GENERAL-HOSPITAL-PENETRATION-TESTING

## WEEK 4 | PROJECT MODULE

# PENETRATION TESTING REPORT
### BLACK-BOX ASSESSMENT OF MEDIROZA GENERAL HOSPITAL

<p>
  <img src="https://img.shields.io/badge/Skill-Cybersecurity-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Platform-Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Focus-Web%20App%20Pentesting-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Type-Black--Box%20Pentest-238F89?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/NetworkWalks-Internship-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/GitHub-Project-181717?style=flat-square&logo=github&logoColor=white" />
</p>

**A black-box penetration test of a training target — initial access, SQL injection authentication bypass, encrypted PDF hash extraction and cracking, and a metadata-driven pivot to a confidential database backup.**

</div>

---

> ⚠️ **Disclaimer**: This penetration testing engagement was conducted in a controlled, simulated environment for educational purposes as part of the NetworkWalks Cybersecurity Internship. Written authorization for testing `medirozahospital.com` was explicitly granted by NetworkWalks for this exercise only. Unauthorized application of these techniques against any system without explicit written consent from its owner is illegal and strictly prohibited.

---

## 📋 Table of Contents
- [📌 Project Overview](#-project-overview)
- [🎯 Objectives](#-objectives)
- [🧭 Scope & Rules of Engagement](#-scope--rules-of-engagement)
- [🛠️ Tools Used](#️-tools-used)
- [🧩 Methodology](#-methodology)
- [01. Executive Summary](#01-executive-summary)
- [02. Findings and Proof of Exploitation](#02-findings-and-proof-of-exploitation)
  - [M1 — Initial Access & SQL Injection](#m1--initial-access--sql-injection)
  - [M2 — Encrypted PDF Hash Extraction & Cracking](#m2--encrypted-pdf-hash-extraction--cracking)
  - [M3 — Metadata Pivot & Critical Data Exposure](#m3--metadata-pivot--critical-data-exposure)
- [03. Risk Rating](#03-risk-rating)
- [04. Recommendations and Remediation](#04-recommendations-and-remediation)
- [📚 Key Concepts Learned](#-key-concepts-learned)
- [🏁 Conclusion](#-conclusion)
- [👤 Author](#-author)

---

## 📌 Project Overview

| Field | Details |
|---|---|
| **Project** | Week 4 – Web Application Penetration Testing |
| **Project Title** | Black-Box Penetration Test of Mediroza General Hospital |
| **Intern Name** | Singari Laharika |
| **Program** | NetworkWalks Cybersecurity Internship |
| **Client (Simulated)** | Mediroza General Hospital |
| **Target** | `https://medirozahospital.com` |
| **Engagement Type** | Black-box Penetration Test |
| **Testing OS** | Kali Linux |
| **Authorization** | Written authorization granted by NetworkWalks for this training engagement |

---

## 🎯 Objectives

- Perform initial reconnaissance and footprinting on the target domain.
- Gain initial access to the Patient Portal and identify input-validation flaws.
- Exploit the SQL injection flaw to bypass authentication.
- Extract password hashes from the confidential PDF files retrieved through the portal.
- Crack the extracted hashes using the NetworkWalks Password Cracker and a JTR default wordlist.
- Analyse decrypted PDF metadata for unintentional information disclosure.
- Pivot from a metadata clue to a critical, unauthenticated database backup leak.
- Document every step with evidence and deliver a report with actionable remediation.

---

## 🧭 Scope & Rules of Engagement

| Rule | Detail |
|---|---|
| **Scope** | Testing limited strictly to `medirozahospital.com` and its subpaths |
| **Social Engineering** | Not permitted |
| **Denial of Service** | Not permitted |
| **Out-of-scope testing** | Not permitted |
| **Authorization** | Confirmed in writing by NetworkWalks prior to engagement |
| **AI Tooling** | Permitted and used for data analysis and report-writing assistance |

---

## 🛠️ Tools Used

| Category | Tools |
|---|---|
| **Reconnaissance** | `dig`, `whois`, `whatweb` |
| **Web Exploitation** | Web browser, manual SQL injection |
| **File Metadata Analysis** | `exiftool` |
| **PDF Decryption** | `qpdf` |
| **Hash Extraction & Cracking** | NetworkWalks Hash Calculator, NetworkWalks Password Cracker (built-in 100-password list + JTR default wordlist) |
| **Operating System** | Kali Linux |

> *Additional recon output (e.g. `robots.txt`) was reviewed during the engagement; full command-line evidence for later-stage enumeration will be added once uploaded.*

---

## 🧩 Methodology

1. **Reconnaissance & Footprinting** — domain/DNS lookups, IP resolution, server fingerprinting.
2. **Initial Access** — browsing the public site and locating the Patient Portal login.
3. **Web Application Testing** — probing the Patient Portal login for input-handling flaws.
4. **Exploitation** — bypassing authentication via SQL injection to reach restricted patient data.
5. **Hash Extraction & Cracking** — extracting crackable hashes from the retrieved PDFs and recovering their passwords.
6. **Post-Exploitation Analysis** — inspecting decrypted PDF metadata for secondary exposure, leading to discovery of a confidential database backup.
7. **Reporting** — consolidating all evidence into this report with risk ratings and remediation guidance.

---

## 01. Executive Summary

This assessment was performed as a black-box penetration test against **Mediroza General Hospital** (`medirozahospital.com`) under NetworkWalks' authorized training engagement. The objective was to evaluate the target's external attack surface, demonstrate real-world impact through proof-of-concept exploitation, and provide remediation guidance.

### Key Findings Summary

| # | Finding | Severity |
|---|---|---|
| 1 | Unauthenticated SQL Injection in Patient Portal login enabling full authentication bypass | **Critical** |
| 2 | Publicly exposed, unlinked database backup (`/old/mediroza_db_backup_2019.sql`) leaking full staff PII, salaries and shareholder data | **Critical** |
| 3 | Weak passwords protecting encrypted patient PDF reports, recoverable via dictionary attack | **High** |
| 4 | Sensitive internal comment embedded in PDF metadata revealing the backup's location | **Medium** |
| 5 | Verbose SQL error messages disclosing backend database structure | **Medium** |

---

## 02. Findings and Proof of Exploitation

### M1 — Initial Access & SQL Injection

#### 1. Reconnaissance

Basic domain reconnaissance was carried out before active testing:

```bash
dig medirozahospital.com
whois medirozahospital.com
whatweb medirozahospital.com
```

![dig lookup](dig.png)
![whois lookup](whois.png)
![whatweb fingerprint](whatweb.png)

`robots.txt` was also reviewed during enumeration.

![robots.txt](robots.png)

#### 2. Initial Access to the Patient Portal

The public site was browsed to locate the **Patient Portal**, which became the focus of exploitation.

![Initial access to the portal](initial_accessing_portal.png)

#### 3. SQL Injection & Authentication Bypass

Submitting a single quote into the login form triggered an unhandled database exception:

> `Warning: mysqli_query(): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ''' at line 1`

![SQL error exposed on login](sqli-found.png)

This confirmed the login form was vulnerable to **SQL Injection**. A classic boolean-based bypass payload was then submitted:

* **Username**: `admin'--`
* **Password**: `password`

![Authentication bypass payload submitted](sql-injection.png)

This completely bypassed authentication, granting unauthorized access to the **"My lab reports"** section of the portal, exposing three downloadable, encrypted patient PDF files.

![Three confidential PDFs exposed](3pdfs.png)

---

### M2 — Encrypted PDF Hash Extraction & Cracking

Each of the three retrieved PDFs was password-protected. A crackable hash was extracted from the first PDF using the **NetworkWalks Hash Calculator**:

![Hash extraction from PDF 1](hash-extraction.png)

The extracted hashes were submitted to the **NetworkWalks Password Cracker**:

| File | Cracking Method | Recovered Password |
|---|---|---|
| `patient_report_1.pdf` | NetworkWalks built-in 100-password list | `123456` |
| `patient_report_2.pdf` | NetworkWalks built-in 100-password list | `password` |
| `patient_report_3.pdf` | JTR default wordlist | `!@#$%^&` |

![PDF 1 password cracked](hash_cracked-1.png)
![PDF 2 password cracked](hash_cracked-2.png)
![PDF 3 password cracked](hash_cracked-3.png)

All three PDFs were then decrypted with `qpdf` using the recovered passwords:

```bash
qpdf --password='123456' --decrypt patient_report_1.pdf report1.pdf
qpdf --password='password' --decrypt patient_report_2.pdf report2.pdf
qpdf --password='!@#$%^&' --decrypt patient_report_3.pdf report3.pdf
```

![Decrypting the three PDFs with qpdf](qpdf_decrypting_123.png)

---

### M3 — Metadata Pivot & Critical Data Exposure

With the PDFs decrypted, `exiftool` was run against each file to inspect metadata:

```bash
exiftool report1.pdf
exiftool report2.pdf
exiftool report3.pdf
```

![exiftool on PDF 1](exiftool1.png)
![exiftool on PDF 2](exiftool2.png)

Nothing suspicious was found in the metadata of the first two files. The **third file**, however, revealed a critical anomaly:

```
Author    : j.malik
Comments  : DB backup moved to /old before site migration, do not delete
```

![Metadata leak in PDF 3 — comment left by j.malik](exiftool3.png)

This internal comment — left behind by an IT staff member — directly disclosed the existence and location of a database backup at `/old`. Navigating to it confirmed an unauthenticated, directly downloadable SQL dump.

![Old backup directory found](old_backup_found.png)

#### Exfiltrated Database Contents

The dump (`mediroza_db_backup_2019.sql`), accessed at `https://medirozahospital.com/old/mediroza_db_backup_2019.sql`, contained two tables with highly sensitive, confidential data: full staff records (PII and salaries) and shareholder equity records.

![Database backup data exposed](old_backup_accessed_data_page.png)

> ⚠️ **Confidential data — kept out of this README.** The full staff and shareholder records recovered from the dump are documented separately, not inline here, so sensitive PII/salary data isn't rendered on the repo's public landing page.
>
> **➡️ [View the confidential staff & shareholder records](CONFIDENTIAL-STAFF-SHAREHOLDER-DATA.md)**

---

## 03. Risk Rating

| Vulnerability Title | Affected Component | Risk Rating | Justification |
| :--- | :--- | :---: | :--- |
| **SQL Injection — Authentication Bypass** | Patient Portal login | `CRITICAL` | Allows any unauthenticated attacker to bypass login and access restricted patient data. |
| **Unprotected Database Backup Leak** | `/old/mediroza_db_backup_2019.sql` | `CRITICAL` | Publicly exposes full employee PII, national IDs, salaries, and shareholder equity data without authentication. |
| **Weak PDF Encryption Passwords** | Patient lab report PDFs | `HIGH` | Protected health records secured with trivially weak, dictionary-crackable passwords. |
| **Sensitive Comment in File Metadata** | `patient_report_3.pdf` | `MEDIUM` | Internal staff comment in document metadata disclosed the location of a confidential backup. |
| **Verbose Database Error Output** | Patient Portal login | `MEDIUM` | Raw MySQL exceptions reveal backend database structure, aiding further attack. |

---

## 04. Recommendations and Remediation

### 1. Fix SQL Injection (Critical)
Replace dynamic string concatenation with **parameterized queries / prepared statements** in the login logic.

### 2. Remove Exposed Backups (Critical)
* Immediately delete `/old/mediroza_db_backup_2019.sql` and any other backup files from web-accessible directories.
* Store backups outside the webroot, encrypted at rest, with access restricted to authorized administrators only.
* Enforce a secure, documented process for handling backups during site migrations.

### 3. Strip Sensitive Metadata Before Distribution (Medium)
* Scrub document metadata (author, comments, internal notes) from any file before it is published or made downloadable, using tools such as `exiftool -all=`.
* Review internal processes that leave operational notes inside production documents.

### 4. Enforce Strong Document Passwords (High)
* Require long, randomly generated passwords for all password-protected patient documents.
* Move toward token-based or MFA-verified download links instead of static PDF passwords.

### 5. Disable Verbose Database Errors (Medium)
* Log errors server-side and show generic error pages to users in production.

---

## 📚 Key Concepts Learned

| Concept | Learning |
|---|---|
| Reconnaissance | Building a picture of a target through DNS, WHOIS, and fingerprinting before any exploitation |
| SQL Injection | How unsanitized input in authentication logic can be manipulated to bypass login entirely |
| PDF Hash Extraction & Cracking | How document password hashes can be extracted and cracked against a wordlist |
| Metadata Analysis | How forgotten metadata (comments, authorship) can silently leak critical operational information |
| Chained Exploitation | How a minor artifact (a one-line PDF comment) can pivot into a critical, full-scale data breach |

---

## 🏁 Conclusion

This engagement demonstrated a complete attack chain against Mediroza General Hospital's training environment — from initial reconnaissance through to a critical, unauthenticated data breach. A SQL injection flaw in the Patient Portal allowed full authentication bypass, exposing three encrypted patient lab reports. Weak passwords protecting those PDFs were recovered via hash extraction and dictionary-based cracking. Critically, metadata left behind in one of the recovered documents disclosed the exact location of an unprotected, publicly downloadable database backup containing full staff PII, salary data, and shareholder records.

This reinforces how individually "minor" findings — a verbose error message, a leftover metadata comment, a weak password — can chain together into a complete compromise of sensitive data, and underscores the importance of defense-in-depth across application security, file handling, and metadata hygiene.

---

## ⚠️ Ethical Disclaimer

This project was performed strictly for educational purposes as part of the NetworkWalks Cybersecurity Internship, against a designated training target with explicit written authorization. Penetration-testing techniques demonstrated here should only ever be used on systems you own or have explicit written permission to assess.

---

## 🛠️ Technologies & Tools

- Kali Linux
- dig · whois · whatweb
- exiftool · qpdf
- NetworkWalks Hash Calculator
- NetworkWalks Password Cracker
- Manual SQL Injection

---

## 👤 Author

**Singari Laharika**\
B.Tech Student | Cybersecurity Intern, Networkwalks (Batch B084N) 

GitHub: [https://github.com/Singari-Laharika/](https://github.com/Singari-Laharika/)\
LinkedIn: [https://www.linkedin.com/in/singari-laharika/](https://www.linkedin.com/in/singari-laharika/)

------------------------------------------------------------------------

## 📌 Project Information

**Program Name:** Cybersecurity at NetworkWalks | **Week:** 04 | **Project:** Web Application Penetration Testing | **Repository:** GitHub
