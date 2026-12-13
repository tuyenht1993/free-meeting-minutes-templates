# Bilingual Agile Sprint Capacity Planning MoM (Song Ngữ Anh–Việt)

> **Dành cho đội Kỹ thuật / Product họp chêm thuật ngữ Anh–Việt:** Bảo toàn trọn vẹn câu nói pha trộn EN–VN trên Android bằng [**METRA**](https://play.google.com/store/apps/details?id=com.meetingtranscripts.app&referrer=utm_source%3Dgithub%26utm_medium%3Dtemplate_sprint_capacity) (bóc băng song ngữ Code-Switching qua **METRA Super Intelligence**, tặng 300 phút Tiếng Anh Offline/tháng với **METRA On-Device Engine**). Kiểm tra thời lượng, dung lượng & pin Android trước buổi họp với [**Audio Time & Battery Estimator →**](https://metra-transcripts-ai.web.app/audio-transcription-time-estimator) và chia timebox tại [**Agenda Builder →**](https://metra-transcripts-ai.web.app/meeting-agenda-builder).

---

## 1. Thông Tin Cuộc Họp / Sprint Metadata
- **Sprint Cycle:** `Sprint XX (YYYY-MM-DD → YYYY-MM-DD)`
- **Meeting Duration & Format:** `e.g., 90 phút · M4A 128 kbps (~86.4 MB)`
- **Host & Attendees:** `Product Owner (PO), Scrum Master, Backend Lead, Mobile Lead, QA Lead`
- **Historical 3-Sprint Velocity Avg:** `42 Story Points`

---

## 2. Quân Số & Quỹ Thời Gian Thực Tế / Team Availability & PTO Capacity Matrix

| Role / Member | Working Days (10d max) | Planned Leave / PTO | Focus Factor | Net Capacity (SP / Hrs) | Notes (English / Tiếng Việt) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Backend Engineer #1 | `10 ngày` | `0` | `0.8` | `10 SP` | Hỗ trợ code review API & schema migration |
| Android Engineer | `8 ngày` | `2 ngày phép` | `0.8` | `8 SP` | Tập trung WakeLock & background import telemetry |
| QA Automation | `9 ngày` | `1 ngày holiday` | `0.85` | `9 SP` | Phụ trách regression build trên Android 13–15 |
| Product Designer | `10 ngày` | `0` | `0.75` | `6 SP` | Hoàn thiện UI flow cho onboarding & export `.docx` |

---

## 3. Rủi Ro Nợ Tồn Đọng / Carryover Debt & Risk Register
- **Carryover Tickets from Previous Sprint:** `ENG-204 (Offline model cache verification — 3 SP remaining)`
- **External Dependencies / Blockers:** Chờ partner xác nhận webhook payload sandbox trước thứ Tư; nếu trễ 2 ngày sẽ dời sang Sprint kế tiếp.
- **Unplanned Buffer Reserved:** Giữ `15%` tổng quỹ giờ (`~6 SP`) cho hotfix production và support escalation.

---

## 4. Cam Kết Mục Tiêu Sprint / Committed Sprint Goals
1. **Goal 1:** Hoàn thành 100% flow import file ghi âm dài và tự động cảnh báo khi file nén vượt giới hạn gói.
2. **Goal 2:** Đảm bảo zero regression cho màn hình khóa ghi âm 3 giờ liên tục trên thiết bị tầm trung.
3. **Goal 3:** Đóng trọn 3 bug UI P1 từ user feedback tại thị trường VN & APAC.

---

## 5. Quyết Định & Đầu Việc / Decisions & Action Items

| Action Item / Decision | Owner | Deadline | Bilingual Context Note |
| :--- | :--- | :--- | :--- |
| Chốt tổng cam kết Sprint ở mức `34 SP` (chừa `15%` buffer) | `PO & Tech Lead` | `Ngay tại buổi họp` | Agree to lock capacity at `34 SP` with zero scope creep |
| Cập nhật checklist test pin screen-off cho máy tầm trung | `QA Lead` | `Thứ Ba 17:00` | Verify WakeLock draw `< 3%/hr` across 3-hour runs |
| Tự động xuất Word/Zalo tổng kết ngay sau sprint planning | `Scrum Master` | `Sau buổi họp 15p` | Use [MoM Generator](https://metra-transcripts-ai.web.app/mom-template-generator) or [Bilingual EN–VN Guide](https://metra-transcripts-ai.web.app/bilingual-meeting-notes-vietnam-english) |

---

*Part of [`tuyenht1993/free-meeting-minutes-templates`](https://github.com/tuyenht1993/free-meeting-minutes-templates) (MIT License) · Tools: [Audio Estimator](https://metra-transcripts-ai.web.app/audio-transcription-time-estimator) · [Agenda Builder](https://metra-transcripts-ai.web.app/meeting-agenda-builder) · [Meeting Cost ROI](https://metra-transcripts-ai.web.app/meeting-cost-calculator)*
