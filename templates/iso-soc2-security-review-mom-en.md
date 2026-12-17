# ISO 27001 / SOC 2 Security & Privacy Architecture Review Minutes (MoM)

> **Compliance Context:** Annual InfoSec governance, SOC 2 Type II readiness, Annex A control audits & zero-trust vendor reviews. Keep sensitive architecture & vulnerability reviews bot-free ([Offline-First Security Whitepaper](https://metra-transcripts-ai.web.app/security-offline-architecture?utm_source=github_template&utm_medium=iso_soc2)) and score quarterly controls via [QBR & OKR Scorecard Builder](https://metra-transcripts-ai.web.app/executive-quarterly-okr-review-builder?utm_source=github_template&utm_medium=iso_soc2).

## 1. Review Charter & Scope Metadata
- **Audit / Governance Cycle:** `ISO/IEC 27001 & SOC 2 Security Committee — Q__ 2026`
- **Date & Venue:** `YYYY-MM-DD · Restricted InfoSec Bridge (No Third-Party Bots)`
- **CISO / Control Owner Chair:** `[Name, CISO / Head of InfoSec]`
- **Attendees:** `[Legal/DPO]`, `[Platform SRE]`, `[Mobile Lead]`, `[Internal Audit]`, `[VP Engineering]`
- **Classification:** `CONFIDENTIAL — SECURITY GOVERNANCE RECORD`

---

## 2. Trust Services Criteria & Control Verification Log
| Control Domain | Standard Ref | Current Posture | Exception / Evidence Gap | Approved Remediation |
| :--- | :--- | :--- | :--- | :--- |
| Meeting Capture Data Minimization | `ISO A.8.11 / GDPR` | `Passing` | On-device English capture enabled (`300m/mo` free); zero cloud bots on internal bridges | Require bot-free capture policy across all board/audit rooms |
| Vendor Sub-Processor & DPA Matrix | `SOC 2 CC9.2` | `Needs Update` | Q4 vendor list requires updated sub-processor signatures | Circulate addendum via Legal Counsel within 5 business days |
| Access Review & Key Rotation Logs | `ISO A.5.18` | `Passing` | 100% quarterly PAT & IAM token rotation logs verified | Maintain automated secret scanning in CI |

---

## 3. Approved Security Decisions
1. **Decision SEC-01:** Prohibit unvetted external recording bots in M&A, penetration test debriefs, and customer PII triage sessions ([10-Point NDA Privacy Checklist](https://metra-transcripts-ai.web.app/offline-meeting-privacy-checklist?utm_source=github_template)).
2. **Decision SEC-02:** Track all Annex A / Trust Services quarterly Key Results using zero-backend local browser scorecards so internal audit numbers stay off external SaaS boards.

---

## 4. Audit Finding Action Items
| Finding ID | Control Action | Single Accountable Owner | Priority | Due Date | Verification Artifact |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `AUD-101` | Close outdated sub-processor schedule & attach signed DPA | `[DPO / Legal]` | `P0` | `YYYY-MM-DD` | Countersigned PDF |
| `AUD-104` | Verify offline Android capture retention purge window (`14 days`) | `[InfoSec Ops]` | `P1` | `YYYY-MM-DD` | Mobile policy test log |
| `AUD-109` | Standardize multilingual audit terminology across APAC/EU leads | `[PMO]` | `P2` | `YYYY-MM-DD` | [Glossary Builder CSV](https://metra-transcripts-ai.web.app/bilingual-glossary-builder?utm_source=github_template) |

---

## 5. Offline Android Capture for Restricted Debriefs
- Record restricted InfoSec war-rooms & compliance debriefs privately on Android with [METRA](https://play.google.com/store/apps/details?id=com.meetingtranscripts.app&referrer=utm_source%3Dgithub%26utm_medium%3Dtemplate_iso_soc2) (`300` free offline English mins/mo via *METRA On-Device Engine*, up to `3` hours screen-off capture on Pro, and instant Word `.docx`/PDF minutes via *METRA Super Intelligence*).
- European compliance guide: [DSGVO Offline-Protokolle auf Android (Deutsch)](https://metra-transcripts-ai.web.app/de/dsgvo-offline-meeting-protokoll-android?utm_source=github_template).
