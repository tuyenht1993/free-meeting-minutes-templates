# Bilingual Customer Support Escalation & Incident Review MoM (EN / VN)

> MIT-licensed bilingual template from [METRA Open-Source MoM Library](https://github.com/tuyenht1993/free-meeting-minutes-templates).
> Read the deep guide: [**Bilingual Vietnamese–English Code-Switching Meeting Notes on Android**](https://metra-transcripts-ai.web.app/bilingual-meeting-notes-vietnam-english) · Build schedules in [**Meeting Agenda Builder**](https://metra-transcripts-ai.web.app/meeting-agenda-builder).

---

## 1. Escalation Summary / Thông Tin Sự Cố Khách Hàng

- **Ticket / Incident ID:** `[SUP-2026-0412]` — **Severity:** `[P1 / High]`
- **Customer Account & Region:** `[Enterprise Client — APAC / VN]`
- **Date & Duration:** `[YYYY-MM-DD]` | `[45 min]`
- **Attendees:** `@SupportLead` · `@CustomerSuccess` · `@BackendLead` · `@PM`
- **SLA Deadline:** `[YYYY-MM-DD HH:MM UTC+7]`

---

## 2. Executive Bilingual Summary / Tóm Tắt Điều Hành

- **Customer Impact (EN):** `[Describe affected workflow, number of impacted seats, and current workaround status]`
- **Tóm tắt nguyên nhân & mức độ ảnh hưởng (VN):** `[Mô tả ngắn gọn nguyên nhân kỹ thuật, phạm vi ảnh hưởng thực tế và giải pháp tạm thời đã áp dụng]`

---

## 3. Root Cause & Timeline / Nguyên Nhân Gốc & Diễn Biến

| Time (UTC+7) | Event / Sự kiện | Owner | Status |
| :--- | :--- | :--- | :--- |
| `09:10` | Customer reported timeout on export batch >150 items | `@SupportLead` | Logged |
| `09:22` | Reproduced issue on staging; identified DB index lock | `@BackendLead` | Confirmed |
| `09:40` | Approved hotfix + async retry queue deployment | `@PM` | Approved |

---

## 4. Decisions Made / Các Quyết Định Đã Chốt

- **[Engineering Hotfix]:** Deploy patch `v2.4.18` tonight at `22:00 UTC+7` with automated rollback threshold `< 1%` error rate (`@BackendLead`).
- **[Customer Communication]:** Send bilingual RCA summary + 2-week SLA credit review before `17:00` today (`@CustomerSuccess`).

---

## 5. Action Items & Follow-Up / Đầu Việc & Hạn Chót

- `[ ]` **Ship DB index migration & hotfix verification** — Owner: `@BackendLead` — Due: `[YYYY-MM-DD 22:00]`
- `[ ]` **Send clean bilingual status update (EN + VI) to client VP** — Owner: `@CustomerSuccess` — Due: `[YYYY-MM-DD 17:00]`
- `[ ]` **Add automated regression test to CI pipeline** — Owner: `@QA` — Due: `[YYYY-MM-DD +3d]`

> Capture confidential client escalation syncs privately on Android without awkward call bots using [**METRA — Meeting Transcripts AI**](https://metra-transcripts-ai.web.app/) (`300 free offline English mins/mo` via **METRA On-Device Engine**, `3h screen-off` recording & bilingual code-switching MoM via **METRA Super Intelligence**).
