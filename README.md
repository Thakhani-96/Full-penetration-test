# Mediroza Web Application Penetration Testing (Training Project)

> **Author:** Thakhani Rambuda  
> **Assessment date:** 2 December 2026  
> **Environment:** Kali Linux  
> **Target:** `medirozahospital.com`  
> **Assessment type:** Web application security assessment / training project

## Important scope and privacy notice

This repository is a sanitised training portfolio. It contains redacted screenshots only. Patient and staff names, contact details, national identifiers, report contents, passwords and salary values are deliberately excluded. Do not publish raw database backups, medical records, credentials or unredacted evidence. Only perform testing on systems for which you have explicit written authorisation and within the agreed scope.

## Executive summary

The supplied evidence indicates several security observations, most notably a publicly accessible directory containing a SQL database backup. The visible SQL schema indicates that the backup contains a staff table with personal and employment-related fields. A separate observation shows directory listing under `/staff/` exposing a `login.php` resource. Patient-report download workflow evidence was also captured; however, the screenshots provided do not by themselves prove cross-patient access or an authorisation bypass.

## Assessment workflow and tools

- WHOIS: domain registration and nameserver information.
- WhatWeb: web technology fingerprinting.
- Wafw00f: web application firewall identification.
- Browser developer tools: observation of the report download request/response.
- PDF utilities: inspection of encrypted sample PDFs and password-protection behaviour.
- Manual review: directory listing and exposed SQL backup observation.

## Key findings

| ID | Finding | Preliminary severity |
|---|---|---|
| F-01 | Publicly exposed database backup | High |
| F-02 | Staff directory listing exposes login resource | Medium |
| F-03 | Patient report download workflow requires access-control verification | Medium / scope-dependent |
| F-04 | Technology and perimeter information disclosure | Low / Informational |

Severity ratings are preliminary qualitative assessments based on the evidence supplied. No CVSS score has been calculated.

## Evidence gallery

### M1 — Reconnaissance

**WHOIS observation**

![Redacted WHOIS evidence](Images/whois_redacted.jpg)

**Technology fingerprinting (WhatWeb)**

![WhatWeb evidence](Images/technology_fingerprint.webp)

**WAF identification (Wafw00f)**

![Wafw00f evidence](Images/waf_detection.webp)

### M2 — PDF and patient portal review

Patient-linked content is masked. These screenshots are included only to document that a report listing/download workflow was observed. They do not establish that one patient could access another patient's records.

![Redacted portal screenshot](Images/patient_portal_redacted.jpg)

![Redacted network response screenshot](Images/network_response_redacted.jpg)

### M3 — Web exposure review

**Portal source observation (page content redacted)**

![Redacted portal source](Images/portal_source_redacted.jpg)

### M4 — Database backup exposure

**Public `/old/` directory listing**

![Old directory listing](Images/old_directory_listing.webp)

**SQL backup structure (staff row values redacted)**

![Redacted SQL backup](Images/sql_backup_redacted.jpg)

## Detailed findings and remediation

### F-01 — Publicly exposed database backup (High, preliminary)

The `/old/` directory listing showed `mediroza_db_backup_2019.sql`. The displayed SQL content included a `staff` table with fields for full name, job title, department, email, phone, national ID, monthly salary and date joined. The record values are intentionally not reproduced.

**Impact:** Potential disclosure of staff personal and employment information, which may support identity fraud, phishing and privacy violations.

**Remediation:** Remove the backup from the public web directory, disable directory indexing, store backups outside the web root, restrict access using least privilege, review logs for access, and rotate any secrets found in the backup.

### F-02 — Staff directory listing (Medium, preliminary)

The captured M3 notes record directory listing at `/staff/` and an accessible `login.php` resource (HTTP 200).

**Impact:** Exposure of application structure and authentication entry points. No login bypass is established by this evidence.

**Remediation:** Disable directory listing, restrict web-accessible files, enforce MFA and rate limiting, and review authentication logs.

### F-03 — Patient report download workflow (Medium, scope-dependent)

Screenshots show a patient portal listing reports and a PDF download request. Password protection was observed on sample PDFs. The supplied evidence does not prove that a user could access another patient's report.

**Impact:** If server-side authorisation is missing, sensitive medical information could be disclosed.

**Remediation:** Enforce server-side ownership checks on every download, test access control using only approved test accounts and synthetic records, and log report access.

### F-04 — Technology fingerprinting (Low / Informational)

Reconnaissance tools identified LiteSpeed and a LiteSpeed WAF. This is contextual information rather than a demonstrated vulnerability.

**Remediation:** Patch the server and CMS, minimise unnecessary banners and maintain WAF monitoring.

## Limitations

- Findings are based on the screenshots and notes supplied for this portfolio.
- No independent retest or source-code review is represented here.
- No evidence provided establishes remote code execution, database authentication compromise, or cross-patient report access.
- Risk ratings are provisional and should be validated by the system owner.

## Conclusion

The most significant evidence-backed issue is the public exposure of a SQL database backup containing a staff table with personal and employment-related fields. The priority should be to remove public access, secure backup storage, investigate access logs and assess any exposure obligations. Directory listing should also be disabled and patient report downloads should be verified for strict server-side authorisation.

## Repository structure

```text
M4_Penetration_Testing_Portfolio/
├── README.md
├── Penetration_Testing_Report.pdf
├── Penetration_Testing_Report.docx
├── Images/
├── Evidence/
└── Findings/
```
