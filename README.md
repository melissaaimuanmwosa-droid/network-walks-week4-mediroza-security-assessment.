# Network Walks – Week 4: Mediroza Hospital Security Assessment

## Overview
This repository documents practical work carried out in the Network Walks cybersecurity training lab against the Mediroza General Hospital training target. The evidence covers basic web reconnaissance, review of exposed resources, inspection of a supplied database-backup exposure, and work involving password-protected PDF reports.

> **Scope and safety:** This is a training-lab write-up. Only perform these activities on systems and files for which you have explicit authorization. The original screenshots contained patient and employee information. The versions in this repository have been redacted; do not upload unredacted screenshots, database dumps, patient reports, credentials, or recovered passwords.

## Objectives
- Review the target's publicly visible web resources.
- Inspect the site's `robots.txt` and sitemap references.
- Identify and document an exposed directory listing.
- Record the discovery of a database backup file without publishing its contents.
- Document the PDF password-recovery exercise and its outcome.

## Tools and environment
- Kali Linux running in Oracle VirtualBox
- Web browser and `curl`
- Wordlist package (`wordlists`) on Kali
- Network Walks Hash Calculator
- Network Walks Password Cracker

## Work performed

### 1. Web reconnaissance
The target's `robots.txt` was reviewed. It listed disallowed paths including `/patient/`, `/staff/`, and `/old/`, and referenced a sitemap.

### 2. Exposed directory listing
The `/old/` path displayed a directory listing containing a file named `mediroza_db_backup_2019.sql`. The screenshot evidence records the listing. The backup's contents are not reproduced here because the file was marked confidential and contained staff and shareholder records.

### 3. PDF password-recovery exercise
Three password-protected PDF files were processed as part of the lab. The user reported that all three were successfully completed using the Network Walks Hash Calculator and Network Walks Password Cracker.

**Attack method:** Dictionary attack. A wordlist was used during the password-recovery exercise with the Network Walks Hash Calculator and Network Walks Password Cracker. All three PDF files were successfully processed.

### 4. Wordlist setup
The Kali `wordlists` package was checked and found to already be installed. An attempted extraction command referenced a file path that was not present; the package check confirmed the wordlists package was installed.

## Evidence

| Screenshot | Description |
|---|---|
| `01-pathology-report-wps-redacted.png` | Example pathology report displayed in WPS Office; patient and clinical details redacted |
| `02-patient-portal-login.png` | Patient portal login page visible in the lab environment |
| `03-wordlist-setup.png` | Kali terminal showing wordlist package checks and setup attempts |
| `04-pathology-report-browser-redacted.png` | Example PDF report displayed in the browser; patient and clinical details redacted |
| `05-exposed-old-directory-listing.png` | `/old/` directory listing showing the backup filename |
| `06-database-backup-content-redacted.webp` | Database backup page with schema and personal records redacted |

## Key observations
- The website's `robots.txt` disclosed several application paths.
- The `/old/` directory was browsable and exposed a database-backup filename.
- The exposed backup was labelled as containing confidential staff and shareholder records.
- Three protected PDF files were successfully processed in the password-recovery exercise, according to the lab results.

## Recommendations
- Disable directory listing on web directories.
- Remove database backups and obsolete files from publicly accessible web roots.
- Store backups outside the web root with strict access controls.
- Review `robots.txt` disclosures; remember that `robots.txt` is not an access-control mechanism.
- Protect patient reports and other sensitive records with appropriate access controls.
- Review and rotate any credentials or secrets that may have been exposed.
- Maintain an evidence-handling process that redacts personal and health information before public sharing.

## Limitations
This repository contains selected, redacted screenshots rather than the original database backup or unredacted patient PDFs. No passwords, patient identifiers, national ID numbers, phone numbers, or full database records are included.

## Author
Network Walks Cybersecurity Training – Week 4 Lab
