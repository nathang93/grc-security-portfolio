# Project 1: Risk Register for Hops & Co (Fictional SME)

## Scenario

Hops & Co is a fictional craft beer bar in the Western Algarve, Portugal, with 10-15 staff, no dedicated IT team and a mostly card-based trade. It relies on a cloud POS, guest and staff Wi-Fi, two booking platforms (Calendly and The Fork), CCTV and a shared work phone.

Full details: [Company profile](../00-company-profile/README.md)

*The company is fictional and based on typical small hospitality businesses.*

## Objective

Identify, score and prioritise the information security risks to the business, and recommend practical treatments suited to a small business with a limited budget.

## Method

1. **Define the scope and assets** from the company profile (POS, Wi-Fi, booking platforms, CCTV, shared phone and accounts).
2. **Identify risks** by pairing threats with the weaknesses documented in the profile (for example, open guest Wi-Fi, a POS left unlocked, a CCTV recorder reachable with a USB drive).
3. **Score each risk** using a 5x5 matrix: likelihood (1-5) x impact (1-5). Scales are defined in the Methodology sheet (tab 2)
4. **Rate the risk:** Low (1-7), Medium (8-14), High (15-25).
5. **Choose a treatment** for each risk (mitigate, accept, transfer or avoid), and assign an owner, action and due date.
6. **Re-score residual risk** assuming the planned action is completed.
7. **Map each risk** to a NIST CSF 2.0 category, which feeds Project 2.

## Results at a glance

- **19 risks** identified across 8 asset groups.
- **9 High, 10 Medium, 0 Low** inherent risks.
- Highest inherent scores: R01, R02 and R05 (20 each).
- After the planned actions, the highest residual score is 10 (R01, still Medium).

## Top risks

| ID | Risk | Score | Main treatment |
|---|---|---|---|
| R01 | Open guest Wi-Fi not separated from staff network | 20 | Isolate the guest network |
| R02 | POS usable by anyone once logged in | 20 | Individual PINs, auto-lock |
| R05 | Phishing leading to takeover of owner accounts | 20 | MFA, short awareness session |
| R06 | Shared admin access and password reuse across platforms | 16 | Password manager, MFA |
| R13 | Invoice fraud and social engineering | 16 | Call-back verification, training |
| R17 | Credentials and supplier details in shared WhatsApp | 16 | Remove credentials, manage group |

## Deliverables

- [Risk register (Excel)](risk_register_hops_and_co.xlsx)
- [Risk register (CSV)](risk_register_hops_and_co.csv)
- Methodology (scoring scales and rating bands) in the Methodology sheet of the workbook

## Key observations

- Most High risks come from basic access control gaps (shared logins, no MFA, an unlocked POS). These are cheap to fix.
- GDPR exposure comes from staff records (bank details, ID documents) and customer data, plus CCTV footage kept without a defined retention period.
- Seasonal staff create access and offboarding risks that are easy to overlook.
- Third-party dependence (cloud POS, two booking platforms, two payment providers) is accepted but should be reviewed annually.

## Assumptions and limitations

- Likelihood and impact scores are my own judgement for a fictional business, not measured data.
- PCI DSS is assumed to be handled by the payment providers.
- No formal security policy exists, and no previous incidents are assumed.
- Dates and owners are illustrative.

## What I learned

I was surprised by how much personally identifiable information (PII) this SME holds. The physical security of many of the devices used at the venue is also often overlooked. A major lesson from this portfolio exercise was learning how to use the scoring scales to determine each risk, and how useful it is to re-score residual risk.

## Next steps

- Project 2: Map these risks to NIST CSF 2.0 categories and identify control gaps.
- Project 3: Build an incident response playbook for the phishing / account takeover scenario (R05, R06).
