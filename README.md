# NIST CSF 2.0 Gap Assessment & Risk Register: Northbridge Home Health

A full cybersecurity gap assessment and risk register for a 620-employee home health provider. It covers all
**22 NIST CSF 2.0 categories (106 subcategories)**, a **19-risk register**, mappings to **ISO/IEC 27001:2022
and the HIPAA Security Rule**, and an executive report with a **12-month, $675K remediation roadmap**.

> ⚠️ **Northbridge Home Health Services is a fictional organization** I created for this project.
> All findings, figures and costs are illustrative.

📄 **[Read the executive report (PDF)](report/Northbridge_CSF_2.0_Gap_Assessment_and_Risk_Report.pdf)** ·
📊 **[Download the workbook (Excel)](workbook/Northbridge_Risk_Register_and_CSF_2.0_Gap_Assessment.xlsx)**

---

## Headline results
| Metric | Result |
|---|---|
| Current maturity (average, 0–5) | **1.41**, with 14 of 22 categories at level 1 (Initial) |
| 12-month target maturity | **3.05** (level 3 *Defined*; level 4 for identity and access) |
| Critical + High risks today | **13 of 19**, all outside the risk appetite |
| Critical + High risks after treatment | **0**, with every risk at Medium or Low |
| Year-one remediation budget | **~$675,000** (about 0.8% of revenue) |

![Maturity by CSF 2.0 function](images/maturity_by_function.png)

![Current vs target residual risk heat maps](images/risk_heatmap.png)

## The scenario
| | |
|---|---|
| **Organization** | Home health and hospice provider; HIPAA covered entity |
| **Size** | 620 employees (~430 field clinicians); ~$85M revenue; HQ in Columbus, OH + 9 branches |
| **Data** | ePHI for ~60,000 current and former patients |
| **Technology** | SaaS EHR; Microsoft 365 + Entra ID (hybrid AD); on-prem servers; AWS billing data warehouse; ~600 laptops and 180 tablets |
| **Security team** | 1 security analyst on an 18-person IT team; no CISO |

## Approach
1. **Document review:** 14 security policies, the 2019 IR plan, the 2021 HIPAA risk analysis, 41 business associate agreements and network diagrams.
2. **Interviews:** 14 stakeholders, from the CEO and CFO to branch managers and field clinicians.
3. **Technical sampling:** Entra ID MFA registration, Intune compliance, AD privileged groups, patch reports, backup logs and AWS S3 settings.
4. **Scoring:** a current and target maturity score (0–5) for each CSF 2.0 category, and a 5×5 likelihood × impact score for each risk, before and after treatment.
5. **Mapping:** every gap and risk cross-referenced to ISO/IEC 27001:2022 Annex A and the HIPAA Security Rule (45 CFR 164, Subpart C).

Full scales, rating bands, risk appetite and priority rules are in **[METHODOLOGY.md](METHODOLOGY.md)**.

## Key findings
| # | Finding | CSF 2.0 | Recommendation |
|---|---|---|---|
| 1 | ~40% of accounts could be taken over with only a stolen password: MFA excludes field clinicians, legacy auth is on, 14 domain admins, 37 orphaned accounts | PR.AA | Conditional Access MFA for all users; block legacy auth; FIDO2 for admins; HR-driven deprovisioning within 24 hours |
| 2 | An attack wouldn't be detected or contained quickly: no SIEM, 30-day local logs, business-hours alert inbox, untested 2019 IR plan | DE.CM, DE.AE, RS.MA | 24x7 MDR with 12-month log retention; IR plan aligned to NIST SP 800-61r3; annual executive tabletop |
| 3 | No evidence of ransomware recovery: backups on a domain-joined NAS, restores never tested, flat network | RC.RP, PR.IR | BIA with RTO/RPO; immutable offsite backups; quarterly restore tests; network segmentation |
| 4 | Weak endpoint and server protection: 6 end-of-life servers, 47-day median critical patch time, signature-only AV | PR.PS, ID.RA | EDR everywhere; 14-day critical patch SLA; monthly authenticated scans; CIS baselines |
| 5 | No formal security ownership; HIPAA risk analysis 5 years old | GV.RR, GV.RM, GV.OV | Designate a Security Official; fractional vCISO; risk appetite statement; quarterly board KPIs |
| 6 | Vendor risk unmanaged: 41 vendors hold ePHI, none tiered or reviewed | GV.SC | Third-party risk program: tiering, SOC 2/HITRUST review, updated BAAs |

Fixing findings 1–3 brings both Critical risks (ransomware and Microsoft 365 account takeover) down to Medium.

![Gap by CSF 2.0 category](images/gap_by_category.png)

## Remediation roadmap
![12-month remediation roadmap](images/remediation_roadmap.png)

| Function | Year-one cost | Largest items |
|---|---|---|
| Protect | $305,000 | EDR and server upgrades; segmentation and immutable backups; identity hardening |
| Govern | $165,000 | Fractional vCISO; third-party risk program; HIPAA risk analysis |
| Detect | $90,000 | 24x7 MDR/SIEM service |
| Identify | $60,000 | Vulnerability scanning and pen test; asset discovery |
| Respond | $28,000 | IR plan, playbooks and retainer |
| Recover | $27,000 | BIA, DR runbooks and restore testing |
| **Total** | **$675,000** | About $175K (vCISO + MDR) recurs annually |

## Repository contents
```
report/     Executive report (PDF and Word)
workbook/   Excel workbook: overview, risk register, CSF 2.0 gap assessment, scoring method
data/       risk_register.csv and csf_2.0_gap_assessment.csv (the workbook tables, viewable on GitHub)
images/     Charts and the roadmap graphic
METHODOLOGY.md   Likelihood, impact, maturity and priority scales
```

**Related project:** [Risk Register Automation](https://github.com/navya-pittu/risk-register-automation),
a Python tool that scores this register, checks it for governance gaps and generates the heat maps above.

## Assumptions and limitations
- Point-in-time assessment based on documents, interviews and configuration sampling, not a penetration test or full technical audit.
- Costs are planning estimates that would need vendor quotes.
- HIPAA citations follow the current Security Rule. HHS proposed changes in January 2025, so the mapping should be rechecked if they are finalized.

## Frameworks and references
[NIST CSF 2.0](https://www.nist.gov/cyberframework) · [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) ·
[ISO/IEC 27001:2022](https://www.iso.org/standard/27001) · [HIPAA Security Rule](https://www.hhs.gov/hipaa/for-professionals/security/index.html)

## Skills demonstrated
Gap assessment · maturity scoring · risk assessment and treatment · framework crosswalks (NIST CSF 2.0, ISO 27001, HIPAA) ·
remediation planning and budgeting · executive communication
