# NETWORKWALKS-B084-WEEK4-PENETRATION-TESTING-PROJECT


# Penetration Testing Report — Mediroza General Hospital

**Full Black-Box Engagement | B084 Cybersecurity Internship (Networkwalks)**


| | |
|---|---|
| **Pentester** | Abdikani Mohamud Jeite |
| **Program / Batch** | B084 – Networkwalks Cybersecurity Internship |
| **Date** | 26 November 2026 |
| **Client / Target** | Mediroza General Hospital (`https://medirozahospital.com`) |
| **Permission Secured from Client?** | Yes – written authorisation granted by Networkwalks for the full scope of this engagement (M1–M3) |
| **Engagement Type** | Full Black-Box Penetration Test & Vulnerability Assessment |

### Modules Completed
- **M1** – Initial Access
- **M2** – Data Extraction (Cracking)
- **M3** – Attack: Critical Data Exposure
- **M4** – Penetration Testing Report

> ⚠️ **Liability Disclaimer:** This penetration test was conducted by an intern of the Networkwalks Cybersecurity Internship Program (Batch B084) as a supervised, educational engagement against the designated training target, Mediroza General Hospital (`https://medirozahospital.com`), under written authorisation from Networkwalks for the scope defined in Milestones M1–M3 of this project.
>
> All testing activities described in this report were limited strictly to the agreed scope and rules of engagement: testing was confined to the target domain only, no social engineering or denial-of-service techniques were used, and no testing was performed outside the agreed scope. No technique described in this document was, or should be, applied to any system without explicit written permission from that system's owner.
>
> This report is produced solely for educational and internal assessment purposes as part of the author's internship evaluation. It is not a commercial security audit, does not constitute legal or compliance advice, and should not be relied upon as a complete assessment of the target's overall security posture. Findings are limited to what was discoverable within the engagement timeframe (5 days) using the tools and techniques permitted under the agreed rules of engagement.
>
> The author, Networkwalks, and any instructors or reviewers associated with this internship accept no liability for actions taken by any third party who applies the techniques, tools, or findings described in this report to any system without that system's owner having granted explicit, written authorisation. Unauthorised use of these techniques against any system may be unlawful.

## 🎯 Executive Summary

Networkwalks conducted a full black-box penetration test and vulnerability assessment against Mediroza General Hospital's web infrastructure, hosted at `https://medirozahospital.com`, concluding 26 November 2026. The engagement was carried out as the final project of the B084 Cybersecurity Internship Program and followed a structured, milestone-based approach covering initial access, data extraction, critical data exposure analysis, and reporting.

**Objective:** Assess the real-world security posture of Mediroza General Hospital's public-facing web application from the perspective of an unauthenticated external attacker, identify exploitable vulnerabilities, demonstrate their impact in a controlled manner, and provide the client with clear, actionable remediation guidance.

**Summary of Modules Completed:**
- **M1 — Initial Access:** Reconnaissance of the target domain led to discovery of a disallowed `/old/` path in `robots.txt`, an exposed `/patient/` directory listing, and three password-protected patient lab report PDFs.
- **M2 — Data Extraction (Cracking):** All three encrypted PDFs were successfully cracked using `pdf2john` and John the Ripper with the RockYou wordlist, exposing confidential pathology laboratory reports.
- **M3 — Critical Data Exposure:** The `/old/` directory exposed a full SQL database backup containing employee salary/personal information and hospital shareholder records.

## 📋 Scope and Methodology

| Field | Detail |
|---|---|
| **Project Type** | Penetration Testing & Vulnerability Assessment |
| **Client Name** | Mediroza General Hospital |
| **Target** | `https://medirozahospital.com` |
| **Scope** | Full black-box penetration test. Identify vulnerabilities, exploit them to demonstrate real impact, and document all findings in a professional report. |
| **Rules** | Testing limited to the target domain only. No social engineering. No denial of service. No testing outside agreed scope. |
| **Authorization** | The client has provided written authorisation to conduct security testing on their web infrastructure. |
| **Timeline** | 5 days. Work independently. Do not discuss findings with other participants until the reveal session. |

### Methodology

The penetration testing assessment followed a structured methodology based on the **Penetration Testing Execution Standard (PTES)** to identify vulnerabilities, validate security weaknesses, assess their potential impact, and provide appropriate remediation recommendations.

| No. | Testing Phase | Description |
|---|---|---|
| 1 | Reconnaissance | Gather information about the target and identify publicly available information. |
| 2 | Enumeration | Identify accessible services, directories, application pages and potential entry points. |
| 3 | Vulnerability Identification | Identify potential security weaknesses in the web application. |
| 4 | Manual Validation | Review and verify identified weaknesses using controlled testing. |
| 5 | Controlled Exploitation | Demonstrate the impact of verified vulnerabilities within the authorised scope. |
| 6 | Impact Assessment | Evaluate the potential consequences of identified vulnerabilities. |
| 7 | Evidence Collection | Capture screenshots, outputs and other relevant testing evidence. |
| 8 | Risk Rating | Classify findings as Critical, High, Medium or Low. |
| 9 | Remediation | Provide recommendations to address identified security weaknesses. |

### Tools Used

| Tool | Purpose |
|------|---------|
| Kali Linux | Operating system used to perform penetration testing activities. |
| WHOIS | Retrieves domain registration details, including registrar, registration dates and name servers. |
| WhatWeb | Identifies website technologies, web servers and other publicly detectable components. |
| DIG | Retrieves DNS information, including IP addresses and DNS records. |
| cURL | Retrieves HTTP response headers, website content, `robots.txt` and `sitemap.xml`, and examines connection details. |
| Firefox | Used to browse the target website and manually inspect web pages and portal interfaces. |
| Networkwalks Hash Calculator | Calculates hash values of files for identification and integrity verification. |
| Networkwalks Password Cracker | Attempts to recover passwords protecting the authorised project files. |

---

## Milestone 1 — Initial Access and Retrieval of Patient Reports

### Footprinting & Reconnaissance

The objective of this phase was to passively and actively gather information about the target, `https://medirozahospital.com`, to build an accurate picture of its attack surface prior to any active exploitation attempt. This phase maps directly to Milestone 1 (Initial Access) of the engagement scope.

### Findings Summary

**DNS Resolution (`dig`)**
A DNS A-record lookup against `medirozahospital.com` resolved successfully (NOERROR), returning a single A record mapping the domain to the IP address **199.188.201.16**, with a **TTL of 5 seconds**. The short TTL and single returned address suggest the domain is likely served through a reverse proxy or CDN/load-balancing layer rather than pointing directly at a static origin server.

```
;; ANSWER SECTION:
medirozahospital.com.  5  IN  A  199.188.201.16
```

**Domain Registration (`whois`)**
A WHOIS lookup showed the domain is registered through **NameCheap, Inc.**, created on **14 August 2026** and set to expire on **14 August 2027**. Registrant, admin, and technical contact details are all redacted behind NameCheap's "Withheld for Privacy" proxy service, so no registrant-identifying information was obtainable through this channel. The domain uses NameCheap's own name servers (`dns1/dns2.namecheaphosting.com`) and **is not DNSSEC-signed**. The domain's relatively recent creation date (within the last few months, as of the engagement date) is consistent with a dedicated/purpose-built site rather than a long-established production domain.

**HTTP Headers (`curl -I`)**
An HTTP HEAD request against `medirozahospital.com` returned a **301 Moved Permanently** response, redirecting to the HTTPS version of the site. The `Server` header identifies the web server as **LiteSpeed**, and an `x-turbo-charged-by: LiteSpeed` header confirms LiteSpeed's caching layer is active. This indicates the application is hosted on a LiteSpeed web server (commonly paired with cPanel/shared or VPS hosting environments) rather than the more common Apache or Nginx, which narrows the range of relevant version-specific vulnerabilities and default configuration issues to investigate during deeper technology fingerprinting.

```
HTTP/1.1 301 Moved Permanently
keep-alive: timeout=5, max=100
date: Thu, 26 Nov 2026 08:39:39 GMT
server: LiteSpeed
location: https://medirozahospital.com/
x-turbo-charged-by: LiteSpeed
```

**Technology Fingerprinting (`whatweb`)**
A WhatWeb scan was run against the domain to corroborate and extend the header findings. The plain-HTTP endpoint confirmed the same 301 redirect, LiteSpeed server, and IP address already observed. Notably, following that redirect to the HTTPS endpoint returned an **HTTP 403 Forbidden** response when requested without a browser-like User-Agent string. This was initially flagged for follow-up rather than treated as a real access-control finding.

The 403 was resolved by repeating the request with a standard User-Agent header (`curl -v https://medirozahospital.com/ -A "Mozilla/5.0..."`). With this change, the server returned **HTTP/2 200 OK** and the full page body. This confirms the earlier 403 was a **User-Agent-based filtering rule** (a common anti-scraper/anti-bot measure) rather than a genuine access-control or authentication barrier, and that the site is reachable and fully functional to any client presenting a typical browser User-Agent.

This request also surfaced several points of interest for the attack surface:

- **TLS certificate:** Issued by SSL.com (SSL Corporation), valid from 14 Aug 2026 to 28 Feb 2027, CN matching `medirozahospital.com`. Certificate verification succeeded with no anomalies.
- **CMS fingerprint:** The page's `<meta name="generator">` tag and footer both identify the platform as **"Mediroza CMS" (version 1.4.2)** — an apparently custom or bespoke CMS rather than a well-known platform (e.g. WordPress, Joomla). This has implications for exploitation: public CVE databases are unlikely to have pre-existing advisories for this platform, so vulnerability identification depends on direct testing rather than version-matching known CMS exploits.
- **Authentication entry points:** Two login forms were identified in the page markup — a **staff login** at `/staff/login.php` and a separate **patient portal login** at `/patient/login.php`. Both are strong candidates for authentication-mechanism analysis, directly relevant to Milestone 1's goal of gaining access to a restricted area of the site.
- **Server stack:** Content-length and last-modified headers, combined with the `.php` extensions on the login pages, indicate a **PHP-based backend served by LiteSpeed**.

**`robots.txt` Disclosure (`curl -sS`)**
The site's `robots.txt` file was retrieved — a standard and fully passive reconnaissance step, since `robots.txt` is a publicly served file whose purpose is to advertise which paths should not be indexed by search engines; site owners publish it expecting it to be read. It listed **three disallowed paths**:

```
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/

Sitemap: https://medirozahospital.com/sitemap.xml
```

`/patient/` and `/staff/` corroborate the two login endpoints already found in the homepage markup. Notably, **`/old/`** is a path not referenced anywhere in the page source. This is a significant finding: directories named "old", "backup", "bak", or similar are commonly used by administrators to store superseded files during a migration or update and are a frequent source of unintentional exposure, since `robots.txt` only requests that search engines not crawl a path — **it provides no actual access control**, and the directory remains reachable by anyone who requests it directly.

**`sitemap.xml` Review**
The referenced sitemap was retrieved for completeness. It lists only four public marketing pages — `index.html`, `about.html`, `doctors.html`, and `contact.html` — all of which were already identified from the homepage navigation. It does not reference `/patient/`, `/staff/`, or `/old/`, which is expected: a sitemap exists to help search engines index a site's intended public content, so an administrator would not deliberately list a staff area, a patient portal, or an old/backup directory in it. The sitemap therefore corroborates the site's intended public surface without adding new entry points beyond those already found.

### Initial Access — Patient Portal

Manual browsing of the disclosed paths confirmed the `/patient/` directory was **not properly access-controlled**: navigating directly to `https://medirozahospital.com/patient/` returned a full directory listing rather than redirecting to the login page or returning a 403/404.

The directory listing exposed:

```
Index of /patient/
├── reports/           (2026-09-04)
├── download.php       (2026-09-04, 1k)
├── error_log          (2026-11-25, 251k)
├── login.php          (2026-09-04, 4k)
├── logout.php         (2026-09-04, 1k)
└── portal.php         (2026-09-04, 3k)
```

Browsing into the exposed `reports/` directory and `portal.php` endpoint surfaced the **Patient Portal** "My lab reports" page, which listed and allowed download of three password-protected PDF lab reports:

- `patient_report_1.pdf`
- `patient_report_2.pdf`
- `patient_report_3.pdf`

### Evidence

![DNS dig lookup](screenshots/01-dns-dig-lookup.jpg)
*`dig` output confirming DNS A-record resolution.*

![WHOIS, curl headers, and WhatWeb output](screenshots/02-whois-curl-whatweb.jpg)
*`whois` output confirming registrar, dates, and DNSSEC status; `curl -I` confirming the 301 redirect and LiteSpeed server header; `whatweb` output.*

![curl verbose, robots.txt and sitemap.xml](screenshots/03-curl-verbose-robots-sitemap.jpg)
*TLS/certificate detail from `curl -v`, plus the disclosed `robots.txt` (showing `/old/`) and `sitemap.xml`.*

![Patient portal login and exposed directory listing](screenshots/04-patient-portal-login-dirlisting.jpg)
*Patient Portal login page, the exposed `/patient/` directory listing, and a failed login attempt.*

![Patient lab reports download page](screenshots/05-patient-lab-reports-page.jpg)
*"My lab reports" page listing the three password-protected PDFs available for download.*

![Downloaded PDFs and login page zoom](screenshots/06-downloaded-pdfs-login-zoom.jpg)
*File explorer showing the three downloaded encrypted PDF reports.*

---

## Milestone 2 — PDF Encryption Analysis and Password Recovery

### 1. Objective

The objective of Milestone 2 was to analyse the encryption applied to the three retrieved PDF files, select appropriate password-auditing tools and wordlists, and recover the contents of all three files.

### 2. Tools Used

- **Kali Linux:** Testing environment.
- **pdfinfo:** PDF metadata inspection.
- **qpdf:** Analysis of PDF encryption settings.
- **pdf2john:** Extraction of PDF password hashes.
- **John the Ripper (JTR):** Password-auditing tool.
- **RockYou Wordlist:** Password wordlist used during testing.

### 3. Encryption Analysis

The three PDF files were examined individually using PDF analysis tools. The initial analysis identified **encryption revision 3 (R=3)** and a **128-bit encryption key length** across all files.

The files were:
1. `patient_report_1.pdf`
2. `patient_report_2.pdf`
3. `patient_report_3.pdf`

### 4. Hash Extraction and Password Recovery

The `pdf2john` utility was used to extract password hashes from the three PDF documents. The extracted hashes were saved separately for each file. John the Ripper was selected for password auditing, with the RockYou wordlist prepared for testing. Each PDF was treated as an individual case — the password-auditing process was performed separately because the same recovery method was not assumed to work for all three files. The recovered passwords were then used to verify access to the corresponding PDF documents.

### 5. Results

| PDF file | Encryption Analysis | Hash Extraction | Password Recovery |
|----------|:---:|:---:|:---:|
| `patient_report_1.pdf` | ✅ Completed | ✅ Completed | ✅ **`123456`** |
| `patient_report_2.pdf` | ✅ Completed | ✅ Completed | ✅ **`password`** |
| `patient_report_3.pdf` | ✅ Completed | ✅ Completed | ✅ **`!@#$%^&`** |

All three passwords were confirmed against their respective PDFs, successfully decrypting:

- **`patient_report_1.pdf`** → Patient: Sipho Dlamini, Patient ID: MG-P-10231, Report Date: 2024-11-04. Pathology results included an elevated White Cell Count (flagged HIGH).
- **`patient_report_2.pdf`** → Patient: Priya Reddy, Patient ID: MG-P-10244, Report Date: 2024-11-05. Pathology results showed elevated Total Cholesterol, LDL Cholesterol, and Triglycerides (all flagged HIGH).
- **`patient_report_3.pdf`** → Patient: Emily Thompson, Patient ID: MG-P-10258, Report Date: 2024-11-06. Pathology results showed low Haemoglobin, low Ferritin, and low Vitamin D (flagged LOW).

Each report was a confidential "Pathology Laboratory Report" marked **CONFIDENTIAL**, including patient name, ID, date of birth, gender, referring doctor, specimen type, and lab reference number.

### 6. Evidence

![patient_report_1.pdf cracked password](screenshots/07-pdf1-cracked-password.jpg)
*Password-auditing session showing `123456` matched for `patient_report_1.pdf`.*

![patient_report_1.pdf hash calculator and opened report](screenshots/08-pdf1-hash-calculator-opened.jpg)
*Hash Calculator output for `patient_report_1.pdf` and the successfully decrypted pathology report.*

![patient_report_2.pdf cracked password and hash](screenshots/09-pdf2-cracked-password-hash.jpg)
*Password-auditing session showing `password` matched, and the Hash Calculator output for `patient_report_2.pdf`.*

![patient_report_2.pdf opened report](screenshots/10-pdf2-opened-report.jpg)
*The successfully decrypted pathology report for `patient_report_2.pdf`.*

![patient_report_3.pdf cracking attempts](screenshots/11-pdf3-cracking-attempts.jpg)
*Password-auditing session in progress, then successful match of `!@#$%^&` for `patient_report_3.pdf`.*

![patient_report_3.pdf hash calculator and opened report](screenshots/12-pdf3-hash-calculator-opened.jpg)
*Hash Calculator output for `patient_report_3.pdf` and the successfully decrypted pathology report.*

### 7. Conclusion

Milestone 2 involved analysing three encrypted PDF documents, extracting their password hashes, and conducting password-auditing tests using appropriate tools and wordlists. The exercise demonstrated practical experience with PDF encryption analysis, hash extraction, password auditing, and verification of document access. All three PDFs used weak, dictionary-crackable passwords (`123456`, `password`, and a short special-character string), none of which would withstand even a basic wordlist attack.

---

## Milestone 3 — Critical Data Exposure on the Client Server

### 1. Objective

The objective of Milestone 3 was to conduct a thorough analysis of the information retrieved during the previous milestones, examine file properties, and identify further critical data exposure on the hospital server. The assessment focused on identifying:

- Employee salary information.
- Hospital shareholder details.
- Additional confidential information exposed through the server.

### 2. Discovery of the Database Backup

During the investigation, the exposed directory named `/old/` (disclosed earlier in `robots.txt`) was accessed directly. The directory displayed an index listing containing the following file:

| Field | Value |
|---|---|
| **Filename** | `mediroza_db_backup_2019.sql` |
| **Filetype** | SQL database backup |
| **Last modified** | 4 September 2026, 02:02 |

The directory listing revealed that a database backup file was accessible through the web server with no authentication required. Further examination of the backup revealed database structures and records containing confidential hospital information, providing a route to the additional data exposure required by Milestone 3.

### 3. Finding 1 — Employee Salary Information Exposure

Analysis of the SQL database backup revealed a database table named `staff`. The table structure contained the following fields:

- Employee ID
- Full name
- Job title
- Department
- Email address
- Phone number
- **National identification number**
- **Monthly salary (ZAR)**
- Date joined

The database records contained employee information across multiple hospital departments, including: Diagnostics, Finance, Management, Cardiology, Internal Medicine, Emergency and Trauma, Human Resources, Information Technology, Pharmacy, Nursing, and Radiology. The presence of the `monthly_salary_zar` field confirmed that the backup contained confidential employee compensation information.

**Security impact:** Exposure of employee salary records creates significant confidentiality risks. The information could be misused for identity-related fraud, targeted social engineering, financial scams, employee profiling, or other privacy violations. The exposure of national identification numbers, contact details, and employment information further increases the potential impact.

### 4. Finding 2 — Hospital Shareholder Information Exposure

Further examination of the database backup revealed another table named `shareholders`. The table contained the following fields:

- Shareholder ID
- Shareholder name
- Share percentage
- Shares held
- Share class

The records included shareholder ownership information and classifications, including **Ordinary** and **Preferential** shares. This demonstrated that the exposed database backup contained confidential information about the hospital's ownership structure.

**Security impact:** Unauthorised exposure of shareholder information may reveal confidential ownership arrangements and financial interests. Such information could be misused for targeted fraud, impersonation, business intelligence gathering, or other malicious activities.

### 5. Evidence Collected

| Evidence | Description |
|---|---|
| 1 | Directory listing of `/old/`, showing the exposed SQL database backup. |
| 2 | SQL database backup showing the structure and records of the `shareholders` table. |
| 3 | SQL database backup showing the structure and records of the `staff` table, including salary-related fields. |

![Exposed /old/ directory and shareholders table dump](screenshots/13-old-directory-shareholders-dump.jpg)
*Directory listing of `/old/` exposing `mediroza_db_backup_2019.sql`, and the `shareholders` table structure and records from the SQL dump.*

![Staff table dump](screenshots/14-staff-table-dump.jpg)
*The `staff` table structure and records from the SQL dump, including salary-related fields.*

The screenshots demonstrate the presence of the database backup and the confidential information stored within its tables. **Personal identifiers and individual financial details have been redacted in this report.**

### 6. Security Findings and Risk Assessment

| Finding | Risk Level | Reason |
|---|:---:|---|
| Exposed SQL database backup | 🔴 **Critical** | Confidential database information was accessible through a web directory. |
| Employee salary information exposure | 🟠 **High** | Employee compensation and personal information were present in the backup. |
| Shareholder information exposure | 🟠 **High** | Confidential ownership and shareholding information was exposed. |
| Exposure of employee personal information | 🟠 **High** | Contact details and national identification fields were present in the database. |

### 7. Recommendations

1. Remove database backups from publicly accessible web directories.
2. Store database backups outside the web root in restricted storage.
3. Disable directory listing on the web server.
4. Review the server for other exposed backup files, temporary files, and old database copies.
5. Apply strong access controls and authentication to confidential administrative resources.
6. Encrypt database backups containing employee and shareholder information.
7. Restrict access to employee salary and shareholder records based on job responsibilities.
8. Review web server access logs to determine whether the exposed backup was accessed by unauthorised parties.
9. Establish a regular backup management and security review process.

### 8. Milestone 3 Conclusion

Milestone 3 identified a significant information exposure on the Mediroza General Hospital server. The discovery of the `/old/` directory revealed an accessible SQL database backup named `mediroza_db_backup_2019.sql`. Analysis of the backup identified two important database tables: `staff` and `shareholders`. The `staff` table contained employee information, including monthly salary fields and personal identification details. The `shareholders` table contained shareholder names, share percentages, numbers of shares held, and share classifications.

These findings demonstrate the potential impact of improperly securing database backups and confidential information on a publicly accessible web server. The assessment therefore recommends immediate removal or restriction of the exposed backup, a review of other publicly accessible files, and stronger protection of confidential hospital information.

---

## 📂 Consolidated Findings and Proof of Exploitation

### Finding 1: Exposed Patient Portal Directory Listing

**Description:** The patient portal directory exposed its contents through directory listing, revealing files and application resources, including `login.php`, `portal.php`, `download.php`, `reports/`, and `error_log`.

**Proof of exploitation:** Screenshot showing the accessible `/patient/` directory and its listed contents.

### Finding 2: Encrypted Patient PDF Reports

**Description:** Three password-protected PDF reports were identified and retrieved during the exercise. Their encryption settings were examined, and password hashes were extracted using `pdf2john`.

**Proof of exploitation:** Screenshots showing the three PDF files, encryption analysis using `qpdf`, password-auditing results, and successful document access.

### Finding 3: Exposed Database Backup

**Description:** An accessible `/old/` directory revealed a database backup named `mediroza_db_backup_2019.sql`. Examination of the backup revealed confidential hospital database information.

**Proof of exploitation:** Screenshot showing the `/old/` directory and the exposed SQL backup file.

### Finding 4: Employee Salary and Personal Information Exposure

**Description:** The exposed SQL backup contained a `staff` table with employee names, job titles, departments, contact details, national identification fields, and monthly salary information.

**Proof of exploitation:** Screenshot showing the `staff` table structure and database records.

### Finding 5: Hospital Shareholder Information Exposure

**Description:** The database backup also contained a `shareholders` table with shareholder names, share percentages, number of shares held, and share classifications.

**Proof of exploitation:** Screenshot showing the `shareholders` table structure and records.

## 🧮 Risk Rating

### Risk Evaluation Criteria

| Likelihood ↓ / Impact → | Low Impact | Medium Impact | High Impact |
|---|:---:|:---:|:---:|
| **High Likelihood** | Medium | High | 🔴 **Critical** |
| **Medium Likelihood** | Low | Medium | High |
| **Low Likelihood** | Note | Low | Medium |

![Risk rating matrix](screenshots/15-risk-rating-matrix.jpg)
*Risk evaluation criteria matrix as used in the assessment.*

### Risk Summary Table

| # | Risk / Finding | Evidence / Observation | Potential Impact | Risk Level |
|---|---|---|---|:---:|
| 1 | Exposed Patient Portal Directory | Directory listing revealed `login.php`, `portal.php`, `download.php`, `reports/`, `error_log` | Attackers could map application structure and locate additional sensitive files | Medium |
| 2 | Weak PDF Report Passwords | Three PDFs protected with `123456`, `password`, and `!@#$%^&` — all cracked via dictionary attack in seconds | Confidential patient pathology data exposed to anyone who obtains the file | High |
| 3 | Exposed SQL Database Backup | `/old/` directory listing exposed `mediroza_db_backup_2019.sql` with no authentication | Full compromise of confidential hospital database content | **Critical** |
| 4 | Employee Salary & Personal Info Exposure | `staff` table with national ID, contact details, and salary (ZAR) fields | Identity fraud, social engineering, financial scams, employee profiling | High |
| 5 | Shareholder Information Exposure | `shareholders` table with names, share percentage, shares held, share class | Fraud, impersonation, business intelligence misuse | High |
| 6 | DNSSEC Not Enabled | WHOIS reported DNSSEC as unsigned | Increased exposure to DNS spoofing / cache-poisoning risk | Medium |
| 7 | Technology/Version Disclosure | WhatWeb identified LiteSpeed, custom "Mediroza CMS" v1.4.2 | Assists attacker reconnaissance and targeted exploit research | Low |

## ✅ Recommendations and Remediation

The following actions are recommended to address the identified vulnerabilities:

1. **Disable directory listing:** Configure the web server to prevent public browsing of directory contents.
2. **Secure the patient portal:** Implement strong authentication, proper session management, and server-side access controls.
3. **Protect PDF reports:** Restrict report downloads to authorised users, enforce strong unique passwords instead of dictionary-guessable ones, and enforce appropriate document access controls.
4. **Secure database backups:** Remove SQL backup files from publicly accessible directories and store them outside the web root.
5. **Protect employee information:** Restrict access to staff records, salary information, and personal identifiers.
6. **Protect shareholder records:** Apply role-based access controls and encryption to confidential ownership information.
7. **Review server logs:** Investigate access to exposed directories and backup files to identify possible unauthorised access.
8. **Enable DNSSEC** to provide cryptographic validation of DNS responses and improve DNS security.
9. **Regular security assessments:** Conduct periodic vulnerability assessments and authorised network/web scans to identify security weaknesses on an ongoing basis.

**Overall Recommendation:** Mediroza General Hospital should prioritise removing publicly accessible database backups, securing the patient portal, and implementing stronger access controls to protect confidential information.

## 🏁 Conclusion

This engagement demonstrated a complete black-box penetration testing workflow — from passive reconnaissance through to critical data exposure — against Mediroza General Hospital's web infrastructure.

Starting from a disclosed `/old/` path in `robots.txt`, the assessment progressed from an exposed patient portal directory, to cracking weak dictionary passwords protecting confidential lab reports, to discovering a publicly accessible SQL database backup containing sensitive employee and shareholder records. This chain of findings illustrates how small, individually low-risk oversights — a disclosed path, a weak password, a forgotten backup — can combine into a **critical** real-world data exposure.

This practical exercise provided valuable hands-on experience in reconnaissance, controlled exploitation, password auditing, and critical data exposure analysis as the final project of the B084 Cybersecurity Internship Program at Networkwalks. All activities were performed under written authorisation, within the agreed scope, and for educational purposes.

---

## 👤 Author

**Abdikani Mohamud Jeite**
Cybersecurity Student | Student ID: B084
🔗 LinkedIn: [Insert your LinkedIn profile URL](https://www.linkedin.com/in/your-profile)

## 📌 Project Information

| | |
|---|---|
| **Program** | Cybersecurity Training Program – Networkwalks |
| **Week** | 04 |
| **Practical Topics** | Penetration Testing, PDF Password Cracking, Critical Data Exposure Analysis |
| **Repository** | GitHub |
