# NETWORKWALKS-Djama-B084-WK4-PM1-Penestration-Project-LAB-SETUP
**Author:** Djama Dayib Ahmed. 
**Client:** Mediroza General Hospital.
**Target:** `medirozahospital.com`.
**Assessment Type:** Authorized black-box web application penetration test.
**Scope:** `medirozahospital.com` 
**Program:** Networkwalks Internship (Batch B084), Week 4 Practical Assessment.

## 1. Executive Summary

A black-box penetration test of `medirozahospital.com` identified **four confirmed vulnerabilities**, two of which are rated **Critical**. The assessment progressed through reconnaissance, enumeration, exploitation of an exposed backup file, SQL injection testing on the patient portal, and password recovery on confidential patient PDF reports.

The most severe finding is a publicly accessible backup directory (`/old/`) exposing a full database dump containing hospital staff compensation records and shareholder ownership details — data with no business reason to be internet-facing. A second critical finding is a SQL injection flaw in the patient portal login page, confirmed via an unhandled database error returned to an unauthenticated user.

In addition, three confidential patient lab report PDFs were retrieved and found to be protected only by weak, dictionary-crackable passwords.Taken together, these findings show that an unauthenticated external attacker could, with low effort, obtain patient medical records, employee compensation data, and hospital ownership information. Immediate remediation is recommended.

## 2. Tools Used

- `curl` — HTTP header inspection
- `sql injectinon` — Sql injection 
- `whois` — Domain registration lookup
- `wget` — Retrieval of exposed files
- Networkwalks Hash Calculator — Extraction of crackable hashes from encrypted PDFs (pdf2john-compatible)
- Networkwalks Password Cracker — Dictionary-based password recovery
- John the Ripper — Local hash cracking
- `qpdf` — for decryption 
- `exiftool` — for unlocking the pdf
- `https://medirozahospital.com/old/` - Opening the old folder , the directory listing.

- ## 3. Methodology

  1. **Reconnaissance** — passive/active information gathering on the target domain (headers, WHOIS).
  2. **Enumeration** — identifying exposed directories, files, and application entry points.
  3. **Exploitation** — retrieving exposed confidential data; testing authentication input handling.
  4. **Post-exploitation analysis** — cracking recovered file encryption and reviewing extracted data for further exposure.
 
 ## 4. Recommendations

 1. **Remove exposed backups immediately.** Delete `/old/` and any other backup/legacy directories from the public web root.
 2. **Fix the SQL injection vulnerability.**
 3. **Enforce strong password policies on protected documents.**

## 5. Conclusion
This engagement substantially met the objectives defined in scope: a critical data exposure revealing staff salaries and shareholder details was fully identified and documented (M3), a SQL injection vulnerability was confirmed on the patient portal (part of M1), and encryption on patient lab report PDFs was shown to be crackable, with three passwords recovered .
All the practical evidence are also uploaded additional with the two excel sheet form indicating the hospital staff and shareholder percentages . 
