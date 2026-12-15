# QA Bug Triage & Release War-Room Minutes (MoM)

> **Purpose:** Fast, zero-ambiguity triage for release-blocking defects across QA, Engineering, Mobile, Backend, and Product. Pairs cleanly with [Free Action Item & Excel CSV Tracker](https://metra-transcripts-ai.web.app/meeting-action-item-tracker?utm_source=github_template&utm_medium=qa_war_room) and [Transcript Speaker Cleaner](https://metra-transcripts-ai.web.app/speaker-diarization-transcript-cleaner?utm_source=github_template&utm_medium=qa_war_room).

## 1. Release Context & Go / No-Go Gate
- **Release Candidate / Build:** `v__._._ (Build #____)`
- **Target Rollout Window:** `YYYY-MM-DD HH:MM UTC+7`
- **Triage Commander / Scribe:** `[Name — QA Lead / Release Manager]`
- **Attendees:** `[Android]`, `[iOS]`, `[Backend]`, `[QA Automation]`, `[DevOps]`, `[Product]`
- **Current Gate Status:** `[ ] GO  |  [ ] CONDITIONAL GO  |  [x] HOLD UNTIL P0 RESOLVED`

---

## 2. Severity Decision Log (Blocker Matrix)
| Ticket / Bug ID | Severity | Affected Surface / OS | Reproduction Rate & Root Cause Notes | Decision (`Fix Now` / `Defer` / `Feature Flag`) | Assigned Owner | Verification ETA |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `BUG-1042` | `P0` | Android 14 Audio Import (`> 200 MB`) | OOM warning skipped when importing lossless WAV stream | `Fix Now (Hotfix)` | `[Trang — Android]` | `YYYY-MM-DD 15:00` |
| `BUG-1048` | `P1` | Checkout Webhook Retry Queue | 1.8% duplicate timeout log under burst traffic | `Fix Now` | `[Nam — Backend]` | `YYYY-MM-DD 18:00` |
| `BUG-1051` | `P2` | Dark-mode spacing overlap on 360px screens | Non-functional visual polish | `Defer to v+1` | `[Linh — UI]` | `Next Sprint` |

---

## 3. Rollback Plan & Telemetry Watchlist (First 4 Hours Post-Deploy)
- **Primary Crash-Free Target:** `>= 99.7%` within 2 hours of staged rollout (`10% -> 50% -> 100%`).
- **Automated Halt Condition:** Any spike in foreground-service kill rate, HTTP 5xx `> 0.5%`, or failed export rate.
- **Rollback Owner & Command:** `[DevOps Lead]` — revert traffic split / unpublish staged track within 10 mins.

---

## 4. Action Items & Sign-Off Owners
| Action Item | Single Owner | Priority | Due Time | Status |
| :--- | :--- | :--- | :--- | :--- |
| Merge patch PR for `BUG-1042` & attach APK regression test log | `[Trang]` | `P0` | `Today 15:00` | `[ ]` |
| Run 200-minute stress verification suite (screen locked + Airplane Mode) | `[QA Lead]` | `P0` | `Today 17:00` | `[ ]` |
| Lock release notes & notify customer support team of deferred `P2` items | `[PM]` | `P1` | `Today 19:00` | `[ ]` |

---

## 5. Offline Recording Note for Confidential Release Reviews
- Keep security/vulnerability triage rooms private—avoid admitting unknown third-party cloud bots into internal war-rooms ([Offline Meeting Privacy Checklist](https://metra-transcripts-ai.web.app/offline-meeting-privacy-checklist?utm_source=github_template)).
- Record live on Android with [METRA](https://play.google.com/store/apps/details?id=com.meetingtranscripts.app&referrer=utm_source%3Dgithub%26utm_medium%3Dtemplate_qa_triage) (300 free offline English mins/mo via *METRA On-Device Engine* + structured Word/Markdown MoM via *METRA Super Intelligence*).
