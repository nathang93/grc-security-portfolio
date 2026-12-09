# Ransomware Incident Response Playbook — Hops & Co.

This project provides a step-by-step ransomware incident response playbook for Hops & Co., a fictional craft beer bar with 10-15 staff, one site, and no dedicated IT staff. It builds directly on the risks identified in the [risk register](../01-risk-register/risk_register_hops_and_co.xlsx) and the [NIST CSF 2.0 mapping](../02-nist-csf-mapping/Hops-Co-NIST-CSF-2.0-Mapping.xlsx).

## What this project shows

- Ability to translate a identified risk into a practical, actionable response procedure.
- Understanding of the incident response lifecycle: detection, containment, eradication, recovery, and post-incident review.
- Awareness of the resource constraints of a small business (no IT staff, owner-led technology) and how to design around them.
- Clear, realistic documentation that a non-technical business owner could follow under pressure.

| File | What it is |
|---|---|
| `Hops-Co-Ransomware-Playbook.docx` | The full editable playbook document |
| `Hops-Co-Ransomware-Playbook.pdf` | PDF version for easy reading/sharing |
| `README.md` | This file |

## Why ransomware?

Ransomware was chosen as the focus scenario because it maps directly to two risks already identified in the risk register:

- **R-11:** Ransomware encrypting POS or booking systems
- **R-12:** No tested backup of critical business data

It also sits under the **Recover** function in the CSF 2.0 mapping, making it a natural next step after identifying and mapping the risk.

## How the playbook was structured

The playbook follows the standard incident response lifecycle:

1. **Trigger and Declaration** — clear criteria for when to activate the playbook.
2. **Immediate Actions** — what to do in the first 15 minutes.
3. **Containment** — isolating the threat within the first hour.
4. **Eradication** — removing the malware and closing the entry point.
5. **Recovery** — restoring from backup and returning to normal operations.
6. **Communication** — who to notify, when, and what to say.
7. **Post-Incident Review** — lessons learned and playbook updates.

## Key design decisions

- **Single-person incident response model.** Since Hops & Co. has no dedicated IT staff, the Business Owner handles all technical decisions. This is a realistic constraint for a micro-business and is flagged as a known limitation.
- **Role-based contacts, not named individuals.** The Roles and Contacts table uses job titles rather than invented names, avoiding the need to fabricate personal details while still showing who needs to be involved.
- **Printable quick reference card.** A condensed one-page version is included for staff to follow in the first few minutes of an incident, when systems may be down.
- **No ransom payment guidance.** The playbook explicitly states not to pay, aligning with NCSC and CISA guidance.

## Scope and limitations

This playbook covers **ransomware only**. Additional playbooks (e.g. phishing/business email compromise, POS compromise, data breach) could be added in future iterations as the portfolio grows. This is a deliberate scope decision to keep the project focused and high-quality rather than broad and shallow.

## Source material

- [NIST SP 800-61 — Incident Response Recommendations](https://nvlpubs.nist.gov/nistpubs/specialpublications/NIST.SP.800-61r3.pdf)
- [CISA — Incident and Vulnerability Response Playbooks](https://www.cisa.gov/news-events/news/incident-and-vulnerability-response-playbooks)
- [NIST CSF 2.0 Small Business Quick-Start Guide](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1300.pdf)
