# Scoring method

Risks are scored on a **5×5 likelihood × impact matrix**. *Current* scores reflect the controls in place today.
*Target residual* scores assume the treatment plan is complete. Each NIST CSF 2.0 category is rated on a
**0–5 maturity scale**.

## Likelihood (12-month horizon)
| Score | Rating | Definition |
|---|---|---|
| 1 | Rare | Less than 5% chance in the next 12 months; no recent occurrence at peer organizations. |
| 2 | Unlikely | 5–20% chance; has occurred at peer organizations but conditions here make it harder. |
| 3 | Possible | 20–50% chance; occurs regularly in the healthcare sector. |
| 4 | Likely | 50–80% chance; has happened at Northbridge before or is actively targeted in the sector. |
| 5 | Almost certain | More than 80% chance; expected within the year (e.g., daily phishing attempts). |

## Impact (use the highest dimension that applies)
| Score | Rating | Financial | ePHI records affected | Operational downtime | Patient safety & regulatory |
|---|---|---|---|---|---|
| 1 | Minimal | Under $50K | Fewer than 10 | Under 4 hours | No effect on care; no regulatory interest |
| 2 | Minor | $50K–$250K | 10–499 | 4–24 hours | Minor visit delays; internal breach log entry |
| 3 | Moderate | $250K–$1M | 500–9,999 (HHS + media notice) | 1–3 days | Missed visits; HHS OCR inquiry likely |
| 4 | Major | $1M–$5M | 10,000–49,999 | 3–7 days | Possible patient harm; OCR investigation; state AG interest |
| 5 | Severe | Over $5M | 50,000 or more | More than 7 days | Likely patient harm; OCR/CMS enforcement; loss of payer contracts |

## Risk rating and required response
| Score | Rating | Required response | Who can accept the risk |
|---|---|---|---|
| 1–5 | 🟢 Low | Accept and monitor; review annually. | Risk owner |
| 6–11 | 🟡 Medium | Treat within 12 months; risk owner reviews quarterly. | Department head + vCISO |
| 12–19 | 🟠 High | Treat within 6 months; reported to the executive team monthly. | COO or CFO (time-limited) |
| 20–25 | 🔴 Critical | Immediate action; treatment plan within 30 days, completed within 90 days; CEO and board notified. | CEO with board notice |

**Risk appetite:** Northbridge accepts Low and Medium residual risk (a score of 11 or below) for systems handling ePHI.
Any High or Critical residual risk needs a signed, time-limited acceptance (12 months maximum) from the approver above.

## Maturity scale (CSF 2.0 category level)
| Level | Name | Description |
|---|---|---|
| 0 | Non-existent | No practice in place; the need is not recognized. |
| 1 | Initial | Ad hoc and undocumented; depends on individual effort. |
| 2 | Developing | Partly in place and repeatable, but inconsistent and not fully documented. |
| 3 | Defined | Documented, approved and consistently applied across the organization. |
| 4 | Managed | Measured with metrics; exceptions tracked and corrected. |
| 5 | Optimized | Continuously improved using metrics, threat intelligence and lessons learned. |

> This 0–5 capability scale is applied per category. It is different from the CSF 2.0 Implementation Tiers (1–4),
> which describe the program as a whole.

## Remediation priority
| Priority | Criteria | Start window |
|---|---|---|
| P1 | Gap of 2 or more that drives a Critical or High risk, or a HIPAA / cyber-insurance requirement. | 0–90 days |
| P2 | Gap that drives a High risk, or a foundation other P1 work depends on. | 3–6 months |
| P3 | Gap tied mainly to Medium risks or program maturity. | 6–12 months |

## Treatment options
| Option | When used |
|---|---|
| Mitigate | Add or improve controls to lower likelihood or impact. Default for risks above appetite. |
| Transfer | Shift financial impact to a third party (cyber insurance, contracts). Does not transfer regulatory accountability. |
| Accept | Risk is within appetite, or treatment cost exceeds benefit; requires documented, time-limited approval. |
| Avoid | Stop the activity or retire the system that creates the risk. |
