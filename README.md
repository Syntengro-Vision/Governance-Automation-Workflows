# CMMC Security Log Review Engine

![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white) ![Adaptive Cards](https://img.shields.io/badge/Adaptive%20Cards-6264A7?style=flat-square) ![Microsoft Teams](https://img.shields.io/badge/Microsoft%20Teams-6264A7?style=flat-square&logo=microsoftteams&logoColor=white) ![SharePoint Online](https://img.shields.io/badge/SharePoint%20Online-0078D4?style=flat-square&logo=microsoftsharepoint&logoColor=white) ![NIST 800-171](https://img.shields.io/badge/NIST%20800--171-2E3440?style=flat-square)

A Power Automate solution that automates the **periodic review of security logs** (sign-in, Microsoft Sentinel and firewall). It prevents *compliance drift* by requiring a documented sign-off from the responsible technician for every review.

## How it works

```mermaid
flowchart LR
    A[Scheduled trigger<br/>at least bi-weekly] --> B[Adaptive Card to technician<br/>Microsoft Teams]
    B -->|Technician reviews logs<br/>and signs off| C[(Review record<br/>SharePoint)]
    B -->|No response in 7 days| D[Escalate to IT leadership]
```

## Engineering highlights

- **No extra app:** Adaptive Card payloads put the whole interface inside Teams
- **Audit-ready schema:** multi-select choices from Teams map back to SharePoint and create a defensible evidence trail
- **Timeout handling:** *Configure run after* logic handles the 7-day expiration and escalates missed reviews
- **Human in the loop:** technicians still analyze the logs by hand before they sign off. The automation enforces the review but doesn't replace it.

## Before and after

| | Manual process | Automated process |
|---|---|---|
| **Frequency** | Monthly | At least bi-weekly |
| **Evidence** | Manual CSV exports | Teams Adaptive Card sign-off |
| **Audit trail** | Scattered Excel files | One central SharePoint list |
| **Fail-safe** | None, relies on memory | 7-day escalation |

## Compliance mapping (CMMC 2.0 / NIST SP 800-171)

| Control | How it's addressed |
|---|---|
| **AC.L2-3.1.12**: Monitor and control remote access | Recurring, documented review of sign-in and access logs |
| **AU.L2-3.3.1**: Audit logging | A central, non-repudiable system of record for every review |

More detail: [Change management write-up](./docs/change-management.md)

## Skills demonstrated

Power Automate (conditions, scopes, parallel branches) · Adaptive Card JSON · SharePoint information architecture · CMMC / NIST SP 800-171 alignment

---

<sub>Built by <b>Alejandro (Alex) Cortez</b> · Founder &amp; Chief Solutions Architect, <a href="https://syntengrovision.com">Syntengro Vision</a> · San Diego, CA</sub>
