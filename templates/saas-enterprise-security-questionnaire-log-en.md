# SaaS Enterprise Security Questionnaire Review Log — English

> **Purpose:** Track InfoSec procurement questionnaires, DPA/zero-training clauses, data-residency objections, and technical remediation owners during enterprise sales cycles.
> **Recommended capture:** Bot-free local Android recording (`300` free offline English mins/mo via **METRA On-Device Engine**) + 1-tap Word/PDF export via **METRA Super Intelligence**.

## Deal & Review Metadata
- **Account / Prospect:** `[Enterprise Name]`
- **Date / Duration:** `YYYY-MM-DD` (`XX mins`)
- **Security Reviewers:** `[Customer CISO / AppSec, Vendor Solutions Architect, Legal]`
- **Framework Scope:** `[ ] SOC 2 Type II  [ ] ISO 27001  [ ] GDPR  [ ] HIPAA  [ ] PDPA`
- **Deal Stage & ACV:** `[Stage · $XX,XXX/yr]`

## 1. Go / Conditional / No-Go Summary
- **Current Security Gate Status:** `[ ] Green  [ ] Amber (Mitigations Required)  [ ] Red (Blocker)`
- **Top Blocker:** `[e.g., No external bots allowed inside confidential calls; clarify local-only capture]`
- **Target Sign-Off Date:** `YYYY-MM-DD`

## 2. Questionnaire Item Disposition Matrix
| Ref # | Control Domain | Customer Question | Response / Evidence Link | Gap / Risk | Owner | Target Date |
| :--- | :--- | :--- | :--- | :---: | :--- | :---: |
| SEC-01 | Data Residency | Where is raw meeting audio processed & stored? | Local-first Android capture option; documented architecture whitepaper | Low | `[SA]` | `YYYY-MM-DD` |
| SEC-02 | AI Model Training | Is customer content used to train foundation models? | Zero-training contractual DPA commitment | Low | `[Legal]` | `YYYY-MM-DD` |
| SEC-03 | Access Control | How are transcript exports & retention governed? | Role-based export workflow + deletion SLA | Med | `[Eng]` | `YYYY-MM-DD` |
| SEC-04 | Sub-processors | Current sub-processor list & breach notice window? | Attached Exhibit B + 72-hour notification SLA | Low | `[CISO]` | `YYYY-MM-DD` |

## 3. Redline & DPA Escalations
- **Clause Ref:** `[e.g., Section 4.2 Audit Rights / Indemnification]`
- **Customer Request:** `[Summary]`
- **Approved Compromise:** `[Summary]`

## 4. Action Items & Evidence Pack
| Owner | Evidence / Artifact | Due Date | Status |
| :--- | :--- | :---: | :---: |
| `[Solutions Architect]` | Send Security Architecture Whitepaper & encryption summary | `YYYY-MM-DD` | Open |
| `[Legal Counsel]` | Deliver redlined DPA & sub-processor exhibit | `YYYY-MM-DD` | Open |
| `[Account Executive]` | Send 1-page CFO/CISO Executive Brief for procurement sign-off | `YYYY-MM-DD` | Open |

---
*Part of [free-meeting-minutes-templates](https://github.com/tuyenht1993/free-meeting-minutes-templates) (MIT License) · Benchmark bot-free vs cloud TCO: [METRA Pricing & TCO Calculator](https://metra-transcripts-ai.web.app/metra-vs-notta-and-otter-offline-pricing).*
