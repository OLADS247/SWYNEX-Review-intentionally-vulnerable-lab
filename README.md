# SWYNEX Technologies – Task 3: Review Intentionally Vulnerable Lab

**Internship:** Cyber Security Internship  
**Internship ID:** SWX-2026-006371  
**Intern:** OLADS247  
**Task:** Review Intentionally Vulnerable Lab  
**Project:** Authorized Practice Lab Audit (Simulated)  
**Date:** December 2026

---

## 1. Purpose

This repository contains the complete deliverables for Task 3 of the SWYNEX Cybersecurity Internship.  
The work is a **defensive review** of supplied configuration observations from an intentionally vulnerable but fully authorized and fictional practice lab.

No real systems were scanned, attacked, or accessed.

---

## 2. Inputs Used

| File | Description |
|------|-------------|
| `practice-data.csv` | Official practice dataset (24 records, 6 fields) |
| `data-dictionary.csv` | Field definitions and meaning |
| `validation-template.csv` | Official validation template |

All inputs are synthetic and supplied by SWYNEX.

---

## 3. Tools & Environment

- Analysis performed locally in a sandbox environment
- Tools: Python 3 (csv module), standard text editor
- No external network access, no live systems, no scanning tools

---

## 4. Methodology (Original → Output Workflow)

1. Opened and reviewed `practice-data.csv` and `data-dictionary.csv`.
2. Created a working copy of the practice data (no silent value changes).
3. Performed manual and scripted cross-tabulation of:
   - severity vs decision
   - event_type vs decision
   - asset + service + event_type consistency
4. Identified only those inconsistencies directly supported by the data.
5. Documented findings with exact event_id evidence.
6. Executed three validation cases (normal, missing/empty, constraint violation).
7. Recorded expected vs observed results with evidence.
8. Produced final deliverables listed below.

---

## 5. Deliverables

| File | Purpose |
|------|---------|
| `README.md` | This file – tools, steps, assumptions, limitations |
| `defensive-findings.md` | Core required output: defensive findings with evidence |
| `validation.csv` | Completed validation cases (T01–T03) |
| `practice-data.csv` | Original supplied input (unchanged) |
| `working-data.csv` | Working copy used during analysis |

---

## 6. Assumptions

- The `decision` field represents the final enforcement outcome.
- Severity values (low / medium / high) are authoritative for prioritization.
- No additional logs, rule sets, or prior-task output were provided.
- All asset and service names are fictional practice values.

---

## 7. Limitations

- Analysis is limited to the 24 supplied records only.
- No live testing, vulnerability scanning, or exploitation was performed.
- Findings are based solely on observable inconsistencies in the configuration observations.
- Severity ratings of findings are derived from the data patterns, not from external CVSS scores.

---

## 8. Reproducibility

A reviewer can reproduce the work by:

1. Placing the original `practice-data.csv` in the same folder.
2. Following the methodology steps in Section 4.
3. Comparing results against `defensive-findings.md` and `validation.csv`.

---

## 9. Security & Hygiene Notes

- No passwords, API keys, real credentials, or personal data are present.
- All data is labeled synthetic / fictional.
- Work performed exclusively in a local authorized practice lab context.
