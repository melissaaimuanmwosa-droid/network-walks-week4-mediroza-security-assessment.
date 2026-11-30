# Network Walks Week 4 – Mediroza Hospital Lab

## What I worked on

This is where I put the work I did for my Network Walks Week 4 cybersecurity lab. I used Kali Linux in VirtualBox and my browser to check the Mediroza Hospital training website. I also worked on the PDF password task and was able to recover all three PDF files.

I added screenshots so it is easier to see some of the steps I took and what I found.

## Tools I used

- Kali Linux
- Oracle VirtualBox
- Firefox
- `curl`
- Wordlists on Kali
- Network Walks Hash Calculator
- Network Walks Password Cracker
- WPS Office (to view one of the PDF reports)

## What I did

### 1. Checked the website's robots.txt

I used `curl` to view the website's `robots.txt` file. It showed some paths, including `/patient/`, `/staff/`, and `/old/`, and it also pointed to a sitemap.

### 2. Checked the /old/ directory

When I opened the `/old/` path, I found that directory listing was enabled. It showed a file called `mediroza_db_backup_2019.sql`.

The backup contained staff and shareholder information. I have not included the full backup or its private records in this repository.

### 3. Worked on the PDF password task

I worked on three password-protected PDF files. I used the Network Walks Hash Calculator and Network Walks Password Cracker, and I successfully recovered all three.

The method I used was a **dictionary attack**, which means I used a wordlist to try possible passwords.

### 4. Checked the wordlists on Kali

I checked the wordlists package on Kali. It was already installed. At first, I tried to unzip a file using a path that was not there, so the command returned a file-not-found message. After checking the wordlists folder, I could see the available wordlist files and links.

## Screenshots

I included these screenshots as evidence of the work:

| Screenshot | What it shows |
|---|---|
| `01-pathology-report-wps-redacted.png` | One of the PDF reports opened in WPS Office |
| `02-patient-portal-login.png` | The Mediroza patient portal login page |
| `03-wordlist-setup.png` | My Kali terminal while checking the wordlists package |
| `04-pathology-report-browser-redacted.png` | A PDF report opened in the browser |
| `05-exposed-old-directory-listing.png` | The `/old/` directory listing and the backup filename |
| `06-database-backup-content-redacted.webp` | The database backup content as viewed in the browser, with private details hidden |

## What I learned

- I learned how to check a website's `robots.txt` file using `curl`.
- I saw why leaving directory listing enabled can expose files that should not be public.
- I got more practice checking wordlists in Kali.
- I completed the PDF password task using a dictionary attack and recovered all three files.
- I also learned that screenshots and reports should be checked for private information before sharing them.

## A note about the screenshots

I have hidden sensitive details in the screenshots before adding them here. I am not uploading the original database backup, unredacted patient reports, personal records, or recovered passwords.

These activities were done as part of the authorized training lab. They should only be repeated on systems or files where permission has been given.

## Author

Network Walks Cybersecurity Training – Week 4
