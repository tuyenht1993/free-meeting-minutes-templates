# Blameless Incident Postmortem & Sprint Retrospective MoM Template (EN)

Built for engineering leads, SREs, and product squads turning 60–90 minute incident postmortems and sprint retrospectives into clear root causes, corrective safeguards, and non-negotiable action owners.

> **Interactive Tools & Benchmarks:**  
> [Open Free Browser MoM Generator →](https://metra-transcripts-ai.web.app/mom-template-generator) · [Calculate Engineering Sync Cost →](https://metra-transcripts-ai.web.app/meeting-cost-calculator) · [METRA vs Fireflies.ai (2026) →](https://metra-transcripts-ai.web.app/metra-vs-fireflies-ai)

---

## 1. Review Metadata
- **Incident / Sprint ID:** `[INC-2026-12 / Sprint 42 Retrospective]`
- **Date & Severity / Scope:** `[YYYY-MM-DD · SEV-2 / Production Mobile Release]`
- **Facilitator:** `[Name]`
- **Note-Taker:** `[Name]`
- **Participants:** `[Backend, Android, SRE, QA, PM]`

---

## 2. Executive Summary (Blameless Fact Sheet)
- **What happened / Sprint outcome:** `[Concise factual overview of impact window or sprint velocity]`
- **User & SLA impact:** `[Exact duration, affected cohorts, error budget impact]`
- **What saved time / worked well:** `[Fast rollback, clean runbook alerts, cross-team debugging]`

---

## 3. Root Causes & Timeline Signals
| Timestamp (UTC+7) | Event / Contributing Factor | Evidence / Metric |
| :--- | :--- | :--- |
| `[10:12]` | `[Trigger deployed or latency threshold breached]` | `[Alert dashboard / crash rate]` |
| `[10:28]` | `[Mitigation applied — feature flag toggled / hotfix]` | `[Service recovered cleanly]` |
| **Root Cause** | `[Systemic gap — missing canary check / queue saturation]` | `[Preventable via safeguard]` |

---

## 4. Preventive Safeguards & Sprint Decisions Locked
- **[D-01] Engineering Guardrail Approved:** `[e.g., Add automated smoke threshold before promoting release track]`
- **[D-02] Process / Runbook Change:** `[e.g., Freeze non-critical schema edits 24h before partner demo]`

---

## 5. Corrective Action Items (Owner + Hard SLA)
| ID | Action Item | Owner | Priority | Due Date | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `PM-01` | `[Add synthetic alert for background service timeout regression]` | `@[Owner]` | `P0` | `[YYYY-MM-DD]` | In Progress |
| `PM-02` | `[Publish updated deployment runbook to team wiki]` | `@[Owner]` | `P1` | `[YYYY-MM-DD]` | Pending |
| `PM-03` | `[Verify rollback drill in staging before next release cut]` | `@[Owner]` | `P1` | `[YYYY-MM-DD]` | Pending |

---

## Capture High-Stakes War Rooms Privately Without Cloud Bots

During sensitive security incidents or war-room whiteboard sessions, inviting third-party cloud bots into internal rooms creates friction. **[METRA — Meeting Transcripts AI](https://metra-transcripts-ai.web.app/)** (by Starlit Studio) records directly on Android:

- **300 free offline English mins/month** via **METRA On-Device Engine** (Airplane Mode safe — zero live audio leaves confidential rooms).
- **Up to 3 hours continuous screen-off recording** on Pro (90m Standard, 30m Free) with adaptive far-field boost across whiteboard rooms.
- **Ask AI Copilot & 1-Tap Word/PDF Export:** Synthesize crisp Decisions and Action Items via **METRA Super Intelligence** and export `.docx`, PDF, or Markdown immediately after closing the war room.
