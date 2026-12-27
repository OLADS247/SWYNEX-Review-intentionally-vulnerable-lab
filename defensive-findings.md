# Defensive Findings Report
## Task 3 – Review Intentionally Vulnerable Lab
**SWYNEX Cybersecurity Internship | ID: SWX-2026-006371**  
**Intern:** OLADS247  
**Date:** December 2026  
**Scope:** Local authorized practice lab only (synthetic data)

---

## Executive Summary

A defensive review was performed on the supplied configuration observations (`practice-data.csv` – 24 records).  
Four findings were identified. All findings are supported by specific event records. No live testing or exploitation was conducted.

---

## Findings

### Finding 1 – High-Severity Events Explicitly Allowed
**Severity:** High  
**Category:** Policy / Access Control Inconsistency  

**Description**  
Events marked with severity = high were recorded with a final decision of “allow”.

**Evidence**  
- EVENT-0004 | LAB-02 | Consultation | high | login | **allow**  
- EVENT-0022 | LAB-02 | Installation | high | configuration_change | **allow**

**Potential Impact**  
High-severity actions (login and configuration changes) were permitted instead of being denied or escalated for review. This weakens intended access controls.

**Recommended Remediation**  
- Enforce a policy rule that high-severity events must result in “deny” or mandatory “review”.  
- Add automated validation to reject “allow” decisions on high-severity records.

---

### Finding 2 – “access_denied” Events Later Allowed
**Severity:** Medium  
**Category:** Logical Decision Inconsistency  

**Description**  
Events whose event_type is “access_denied” were still given a final decision of “allow”.

**Evidence**  
- EVENT-0001 | LAB-02 | Installation | low | access_denied | **allow**  
- EVENT-0024 | LAB-01 | Installation | medium | access_denied | **allow**

**Potential Impact**  
An event classified as an access denial was subsequently allowed, indicating inconsistent decision logic or override without proper audit trail.

**Recommended Remediation**  
- Implement a business rule that prevents “allow” when event_type = access_denied.  
- Require explicit justification and dual approval for any override.

---

### Finding 3 – Inconsistent Decisions for Identical Context
**Severity:** Medium  
**Category:** Configuration / Policy Inconsistency  

**Description**  
The same combination of asset + service + event_type received contradictory decisions.

**Evidence**  
- EVENT-0001 | LAB-02 | Installation | access_denied → **allow**  
- EVENT-0002 | LAB-02 | Installation | access_denied → **deny**

**Potential Impact**  
Identical conditions produce different outcomes, reducing predictability and reliability of access control enforcement.

**Recommended Remediation**  
- Standardize decision logic for each unique asset/service/event_type combination.  
- Introduce a decision matrix or policy engine that guarantees consistent outcomes.

---

### Finding 4 – High Volume of Unresolved “review” Decisions
**Severity:** Low–Medium  
**Category:** Process / Escalation Gap  

**Description**  
50 % of all events (12 of 24) ended with decision = “review”.

**Evidence**  
EVENT-0006, EVENT-0008, EVENT-0009, EVENT-0012, EVENT-0013, EVENT-0014,  
EVENT-0017, EVENT-0018, EVENT-0019, EVENT-0020, EVENT-0021, EVENT-0023

**Potential Impact**  
A large backlog of review decisions may indicate missing automated enforcement, incomplete escalation procedures, or insufficient staffing for timely resolution.

**Recommended Remediation**  
- Define clear SLAs and ownership for “review” decisions.  
- Where possible, convert high-confidence cases into automated allow/deny rules.  
- Track review aging and escalate overdue items.

---

## Summary Table

| ID | Finding | Severity | Evidence Count |
|----|---------|----------|----------------|
| F1 | High-severity events allowed | High | 2 |
| F2 | access_denied events allowed | Medium | 2 |
| F3 | Inconsistent decisions for same context | Medium | 2 |
| F4 | High volume of unresolved reviews | Low–Medium | 12 |

---

## Notes

- All findings are derived exclusively from the supplied practice-data.csv.  
- No additional synthetic data was created.  
- Severity ratings reflect the observed data patterns only.  
- This is a defensive configuration review; no offensive testing was performed.
