# Bilingual Engineering Architecture Decision (ADR) & Technical Sync MoM Checklist (EN / VI)

Designed for global or Vietnam-based product engineering teams debating technical trade-offs where conversation mixes Vietnamese discussion and English system terminology (code-switching).

> **Interactive Browser Generator (Word `.doc`, Markdown, Slack/Zalo):**  
> [Open Free MoM Template Generator →](https://metra-transcripts-ai.web.app/mom-template-generator) · [Calculate Engineering Meeting Cost (VND / USD) →](https://metra-transcripts-ai.web.app/meeting-cost-calculator)

---

## 1. Session Header / Thông Tin Phiên Họp Kiến Trúc
- **RFC / ADR ID:** `ADR-[001]` — [e.g., Offline-First Audio Sync & Schema Migration]
- **Date & Duration / Ngày & Thời lượng:** [YYYY-MM-DD · 60 mins]
- **Tech Lead / Chủ trì:** [Name]
- **Attendees / Thành phần:** [Backend, Mobile Android/iOS, QA, Security, PM]

---

## 2. Context & Problem Statement / Bối Cảnh & Vấn Đề Cần Giải Quyết
- **Current bottleneck / Điểm nghẽn hiện tại:** [Describe latency, battery drain, schema lock, or reliability gap]
- **Non-functional constraints / Ràng buộc phi chức năng:** [Offline tolerance, memory budget < X MB, P99 latency, compliance/privacy boundary]

---

## 3. Options Evaluated / Các Phương Án Đã Đánh Giá
| Option / Phương án | Pros / Ưu điểm | Cons & Risks / Nhược điểm & Rủi ro | Est. Effort |
| :--- | :--- | :--- | :--- |
| Option A — [Local Queue + Idempotent Batch] | [Resilient offline; low battery] | [Requires schema migration + retry backoff] | [3 days] |
| Option B — [Real-Time Streaming Only] | [Minimal client state] | [Drops data on poor elevator/conference Wi-Fi] | [2 days] |

---

## 4. Technical Decisions Locked / Quyết Định Kiến Trúc Đã Chốt
- **[D-01] Selected Approach:** [e.g., Option A approved for Android foreground worker & idempotent replay]
- **[D-02] Rollback & Telemetry Plan:** [Feature flag name, crash/ANR alert threshold, rollback trigger]
- **[D-03] Security & Privacy Sign-off / Xác nhận bảo mật:** [No PII in plain logs; encrypted sandbox storage verified]

---

## 5. Implementation & Verification Checklist / Danh Sách Triển Khai & Kiểm Thử
- [ ] **[A-01]** Author schema migration & backward-compatibility test — `@Owner` *(Due: YYYY-MM-DD)*
- [ ] **[A-02]** Benchmark 3-hour background battery/memory profile on target devices — `@Owner` *(Due: YYYY-MM-DD)*
- [ ] **[A-03]** Update runbook + deploy behind staged rollout flag — `@Owner` *(Due: YYYY-MM-DD)*
- [ ] **[A-04]** Share exported PDF/Markdown ADR summary in team Slack/Zalo — `@Owner` *(Due: YYYY-MM-DD)*

---

## Capture Bilingual Engineering Reviews Automatically Without Bots

In fast-moving Vietnamese–English engineering architecture meetings, cloud bots often mangled mixed terminology or fail inside quiet whiteboard rooms. **[METRA — Meeting Transcripts AI](https://metra-transcripts-ai.web.app/)** (by Starlit Studio) runs natively on Android:

- **300 free offline English mins/month** via **METRA On-Device Engine** (zero live audio stream during confidential whiteboard sessions).
- **Up to 3 hours continuous screen-off recording** on Pro (90 min Standard, 30 min Free) so Android Doze mode never kills long architecture reviews.
- **Preserves bilingual code-switching cleanly** and synthesizes structured 5-part MoM in your chosen language via **METRA Super Intelligence**, ready to export as `.docx`, PDF, or Markdown.
