# Interview Explanations

## 1. 30-second explanation

I built a synthetic PCI DSS security operations evidence pack to show how endpoint security, malware protection, vulnerability management, access reviews, MFA, logging, incident response, exceptions, and corrective actions can be organized into an audit-ready evidence model. The public GitHub version is a safe sample, while the complete dashboard workbook and extended evidence pack are kept private for interview demonstration.

## 2. 2-minute explanation

In many organizations, the tools exist, but the PCI evidence story is scattered. Endpoint teams have EDR reports, SOC has SIEM evidence, IAM has access reviews, vulnerability teams have scanner exports, and GRC has policies and trackers. The problem is that nobody can quickly answer: what evidence do we have, who owns it, what is missing, and what risk does it create?

I built this project around a fictional fintech called GulfPay Card Services. I created synthetic datasets for PCI requirement mapping, evidence registers, endpoint coverage, malware status, vulnerability remediation, access review findings, MFA coverage, log source coverage, incident response, exceptions, corrective actions, and management KPIs/KRIs.

The value is that it connects operational security work to governance reporting. A vulnerability finding is not just a scanner row; it has a PCI reference, SLA, owner, remediation ticket, exception status, and management comment. A log source is not just a SIEM entry; it has coverage, retention, alert use case, owner, and gap status.

## 3. Technical deep-dive explanation

The private pack uses a linked evidence model. The PCI mapping register defines the PCI reference, paraphrased requirement name, control intent, evidence needed, source tool, owner, status, risk rating, and remediation requirement. The evidence register then indexes evidence by ID, source tool, collection frequency, last collected date, review date, evidence status, gap notes, and QSA-style comments.

For security operations, I created detailed synthetic tables for EDR/malware coverage, vulnerability remediation, access review/MFA, SIEM log source coverage, incident response, risk exceptions, and corrective actions. The dashboard summarizes KPIs and KRIs such as endpoint protection coverage, malware protection coverage, vulnerability SLA compliance, overdue critical/high vulnerabilities, access review completion, MFA coverage, SIEM log source coverage, RCA completion, corrective action closure, overdue actions, and expiring exceptions.

## 4. Management-level explanation

This project helps management see whether security operations evidence is ready for review. Instead of showing raw technical exports, the dashboard translates them into readiness indicators, KRIs, overdue items, ownership gaps, and remediation priorities.

## 5. What problem did this solve?

It solved the evidence fragmentation problem. It shows how to take tool-level security data and convert it into structured compliance evidence with ownership, status, risk, and remediation visibility.

## 6. What did you learn?

I learned how to connect operational security evidence to governance outcomes: the evidence must be current, owned, reviewable, linked to a requirement reference, and connected to remediation when gaps exist.

## 7. How did you measure value?

I measured value using evidence completeness, endpoint protection coverage, malware protection coverage, vulnerability SLA compliance, access review completion, MFA coverage, SIEM log source coverage, incident RCA completion, corrective action closure rate, overdue corrective actions, and expiring risk exceptions.

## 8. How does this connect to your real experience?

It connects to my real experience because I have worked with endpoint security, EDR operations, Defender, SentinelOne, Intune, vulnerability tracking, SIEM/logging coordination, access control evidence, remediation follow-up, and management reporting in regulated environments. This project converts that practical experience into a safe portfolio artifact using only synthetic data.

## 9. Why did you keep the complete version private?

The public version is intentionally limited because a complete evidence model and dashboard workbook can be reusable operationally. I wanted recruiters to see the quality and structure without publishing a full internal-style evidence pack.

## 10. How would this help during a PCI DSS assessment?

It would help by organizing evidence before assessment discussions. It does not replace a formal assessment, but it helps teams understand what evidence exists, who owns it, what is missing, which items are overdue, and what needs remediation before a formal review.
