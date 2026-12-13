# Engineering On-Call Incident Handover Minutes (MoM) — English

> **Zero-Bot War-Room Capture:** Record bridge-room or war-room handovers continuously up to 3 hours screen-off on Android with [**METRA**](https://play.google.com/store/apps/details?id=com.meetingtranscripts.app&referrer=utm_source%3Dgithub%26utm_medium%3Dtemplate_oncall_handover) (`300` free offline English mins/month via **METRA On-Device Engine**). Estimate recording file size & battery usage beforehand with the [**Free Audio Transcription Time & Battery Estimator →**](https://metra-transcripts-ai.web.app/audio-transcription-time-estimator).

---

## 1. Shift Handover Metadata
- **Date & Time (UTC / Local):** `YYYY-MM-DD HH:MM – HH:MM`
- **Outgoing On-Call Engineer:** `@name`
- **Incoming On-Call Engineer:** `@name`
- **Secondary Escalation / Incident Commander:** `@name`
- **Service / Cluster Scope:** `e.g., Core Payments API, Auth Gateway, EU-West Workers`
- **Handover Recording Duration & Codec:** `e.g., 45 mins · M4A 64 kbps (~21.6 MB via METRA Screen-Off)`

---

## 2. Active Alerts & Severity Queue

| Severity | Incident ID | Component / Alert Rule | Current State | Monitoring Link / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `SEV-2` | `INC-418` | Latency spike on checkout webhook queue | Mitigated / Watching | Worker concurrency raised from 16 to 32 |
| `SEV-3` | `INC-421` | Nightly billing retry DLQ warnings | Investigating | Replay batch scheduled at 02:00 UTC |
| `WARN` | `MON-094` | Disk usage 78% on read-replica-02 | Scheduled cleanup | Snapshot purge queued for weekend maintenance |

---

## 3. Ongoing Incident Timeline & Root-Cause Hypotheses
1. **`03:12 UTC`** — Spike in HTTP 502 responses observed after upstream partner timeout dropped below 1500ms.
2. **`03:24 UTC`** — Outgoing engineer verified DB connection pool saturation remained stable; hypothesis narrowed to unthrottled webhook retry storm.
3. **`03:41 UTC`** — Applied circuit-breaker backoff override (`retry-jitter-v2`), dropping 502 rate below `0.2%`.

---

## 4. Temporary Mitigations & Feature Flags Toggled

| Flag / Config Key | Temporary Value | Reverted After Incident? | Owner | Target Expiration |
| :--- | :--- | :--- | :--- | :--- |
| `ff_webhook_exponential_backoff` | `enabled (cap 30s)` | No — keep active 24h | `@incoming-sre` | `YYYY-MM-DD 12:00 UTC` |
| `worker_pool_checkout_max` | `32` (default `16`) | Pending soak test | `@payments-lead` | Next release window |

---

## 5. Incoming Owner Sign-Off Checklist
- [ ] Confirmed pager rotation switched to incoming primary (`@name`) and test alert verified.
- [ ] Reviewed open `SEV-2` / `SEV-3` dashboards and feature flag expiration owners above.
- [ ] Scheduled postmortem link using [Project Postmortem & Retrospective MoM](project-postmortem-retrospective-mom-en.md).
- [ ] Exported signed handover minutes to engineering portal / Word (`.docx`) / Markdown (via [**Free MoM Generator**](https://metra-transcripts-ai.web.app/mom-template-generator) or [**METRA Super Intelligence**](https://metra-transcripts-ai.web.app/)).

---

*Part of [`tuyenht1993/free-meeting-minutes-templates`](https://github.com/tuyenht1993/free-meeting-minutes-templates) (MIT License) · Free Browser Tools: [Audio Time & Battery Estimator](https://metra-transcripts-ai.web.app/audio-transcription-time-estimator) · [Agenda Timebox Builder](https://metra-transcripts-ai.web.app/meeting-agenda-builder)*
