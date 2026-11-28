# Week 4 Penetration Testing Report: Networkwalks Internship

A black-box penetration testing **training project** completed as part of the Networkwalks Cybersecurity & Ethical Hacking Internship (Week 4).



> **Important:** Only public, non-intrusive reconnaissance was performed against the assigned target. No exploitable vulnerability was confirmed, and no restricted or confidential data was accessed. All password-recovery and data-analysis work was done locally on **synthetic files and fictional datasets**.

---

## Overview

| Item | Detail |
|---|---|
| Programme | Networkwalks Internship, Week 4 |
| Assessment type | Black-Box Penetration Testing (training exercise) |
| Assessment period | 27–28 November 2026 |
| Report status | Final training report |

Sensitive technical details (IP address, name servers, certificate subject and fingerprint, and specific restricted paths) are redacted in this public version.

---

## What this project covers

The report keeps two kinds of work clearly separate.

### 1. Public reconnaissance (live target, non-intrusive)

- DNS lookup (`dig`)
- HTTP response and header inspection (`curl`)
- TLS certificate review (`openssl`)
- Security header observation
- `robots.txt` and sitemap review
- Public homepage HTML review

### 2. Local practice exercises (synthetic data only)

- **M2: PDF encryption and decryption.** Three locally created PDFs encrypted with AES-256 (AESv3), inspected with QPDF, then recovered in a controlled wordlist exercise with John the Ripper (3 of 3 hashes recovered). Decrypted files passed QPDF structural validation.
- **M3: Data analysis.** A fictional 8-record employee dataset and a fictional 4-record shareholder dataset analysed with Python.
- **Evidence integrity.** SHA-256 verification of the collected M1, M2 and M3 evidence files (9, 5 and 3 files, all OK).

---

## Key results

**Findings (live target)**

- Homepage returned HTTP 200; the server header identified LiteSpeed.
- Several commonly recommended security headers were not visible in the captured response: `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`.
- **Preliminary rating: Low / Informational.** This is one captured response and does not confirm an exploitable vulnerability.
- No critical, high or medium severity vulnerability was established.

**Local practice results (fictional data)**

| Measure | Result |
|---|---|
| Total employees | 8 |
| Total monthly salary | 575,000 TK |
| Average monthly salary | 71,875 TK |
| Highest / lowest monthly salary | 120,000 TK / 40,000 TK |
| Shareholder records / total shares | 4 / 100,000 (100% ownership) |

---

## Limitations

- The original objectives involving restricted patient documents, employee salary records and shareholder information were **not verified on the live target**.
- Authentication security was not tested. No authentication bypass was attempted and no denial-of-service testing was performed.
- Any further assessment of restricted resources would require explicit authorization, instructor-approved test accounts, synthetic test records and a controlled environment.

---

## Repository structure

```
.
├── README.md
├── LICENSE
├── Week4-Penetration-Testing-Report-Public.pdf   # full report
├── src/
│   └── analyze.py                                # M3 data-analysis script
└── data/
    ├── employees.csv                              # fictional, 8 records
    └── shareholders.csv                            # fictional, 4 records
```

Run the analysis locally:

```bash
python3 src/analyze.py
```

Recon command output (dig/curl/openssl) and the M2 PDF-recovery lab files are not published here, since they correspond to the redacted evidence in the report; only the M3 analysis script and its fictional input data are included as runnable code.

## Tools used

`dig` · `curl` · `openssl` · `QPDF` · `John the Ripper` · `Python 3` · `sha256sum` · Kali Linux

## Skills practised

Reconnaissance · HTTP/TLS analysis · security header review · PDF encryption concepts · controlled password-hash recovery · data analysis · evidence handling and integrity verification · professional pentest reporting

---

## Ethical use and disclaimer

This repository documents an academic and cybersecurity **training** exercise. Nothing here should be used to test systems you do not own or have explicit written permission to assess. Synthetic documents and fictional records were used for all local exercises; no real patient, employee or shareholder information was accessed.



 LinkedIn: https://lnkd.in/p/gqQzJbPt
 
 GitHub: https://github.com/mohaiminul1185/NETWORKWALKS-B084-WK4-INTERNSHIP_PENETRATION_TESTING/tree/main

