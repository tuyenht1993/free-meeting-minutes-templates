# Biên Bản Kick-Off Dự Án & Quản Trị Rủi Ro (Project Launch MoM)

**Tên Dự Án:** `[Tên Dự Án / Hợp Đồng Triển Khai]`  
**Ngày & Địa Điểm:** `[YYYY-MM-DD · Phòng Họp Nội Bộ / Hybrid]`  
**Chủ Trì (PM / Sponsor):** `[Họ tên · Chức danh]`  
**Thành Phần Tham Dự:** `[PM, Tech Lead, QA Lead, BA, Đại diện Khách hàng / Vận hành]`  
**Quy Định Bảo Mật Phòng Họp:** Phiên họp chốt phạm vi, ngân sách & rủi ro không mời bot cloud bên thứ ba vào room; dùng **METRA** ghi âm trực tiếp trên Android (hỗ trợ tắt màn hình 3 giờ, `300` phút offline tiếng Anh miễn phí/tháng qua `METRA On-Device Engine`) và xuất biên bản Word/PDF chuẩn 5 phần bằng `METRA Super Intelligence`.

> **Công Cụ Tạo Tin Nhắn Chốt Họp ($0):** Nhập quyết định 1 lần để xuất định dạng chuẩn Email, Zalo, Slack & Excel CSV tại **[Tạo Email, Slack & Zalo Tổng Kết Họp](https://metra-transcripts-ai.web.app/meeting-follow-up-email-zalo-generator)** · **[METRA Tiếng Việt](https://metra-transcripts-ai.web.app/vi)**.

---

## 1. Mục Tiêu & Phạm Vi Đã Thống Nhất (Scope & Success Criteria)
- **Mục tiêu cốt lõi (Outcome):** `[VD: Đưa hệ thống vào vận hành thử nghiệm (UAT) đúng hạn trước ngày DD/MM với 0 lỗi nghiêm trọng P0]`
- **Trong phạm vi (In-Scope):** `[Liệt kê 3–4 hạng mục chính đã duyệt]`
- **Ngoài phạm vi (Out-of-Scope):** `[Chốt rõ phần không làm ở Giai đoạn 1 để tránh phát sinh scope creep]`

---

## 2. Phân Công Trách Nhiệm RACI & Cột Mốc Chính (Milestones)

| Cột Mốc / Giai Đoạn | Đầu Ra Bàn Giao (Deliverable) | Phụ Trách Chính (R) | Phê Duyệt (A) | Ngày Hoàn Thành |
| :--- | :--- | :--- | :--- | :--- |
| `M1 — Thiết kế & Chốt Nghiệp vụ` | `[Tài liệu BRD + Checklist kiểm thử đã ký]` | `[BA Lead]` | `[PM / Khách hàng]` | `[YYYY-MM-DD]` |
| `M2 — Hoàn thiện Build & QA` | `[Bản build UAT + Biên bản nghiệm thu nội bộ]` | `[Tech Lead / QA]` | `[PM]` | `[YYYY-MM-DD]` |
| `M3 — Go-Live & Bàn giao` | `[Tài liệu hướng dẫn + Nghiệm thu thanh toán]` | `[PM & Ops]` | `[Sponsor]` | `[YYYY-MM-DD]` |

---

## 3. Ma Trận Rủi Ro Dự Án & Phương Án Dự Phòng (Risk Register)

| Mã | Rủi Ro Tiềm Ẩn | Mức Độ | Dấu Hiệu Cảnh Báo Sớm | Phương Án Giảm Thiểu | Chủ Trách Nhiệm |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `R-01` | `[Chậm phản hồi tài liệu / dữ liệu mẫu từ đối tác]` | `Cao (P0)` | `[Trễ quá 48h so với lịch M1]` | `[Dùng bộ dữ liệu giả lập chuẩn & chốt deadline bằng văn bản]` | `[PM]` |
| `R-02` | `[Thay đổi yêu cầu phút chót trước UAT]` | `TB (P1)` | `[Phát sinh >2 task ngoài BRD]` | `[Tách sang Phase 2, chỉ duyệt Change Request có bù thời gian]` | `[PM / BA]` |
| `R-03` | `[Rò rỉ thông tin họp nội bộ / tài liệu nhạy cảm]` | `Cao (P0)` | `[Dùng công cụ ghi âm cloud không kiểm soát]` | `[Bắt buộc họp offline/nội bộ + áp dụng Nghị định 13/2023 PDPA]` | `[Tech Lead]` |

---

## 4. Đầu Việc Hành Động Ngay Sau Kick-Off (Action Items)

| Ưu Tiên | Đầu Việc Cụ Thể | Người Phụ Trách | Hạn Chót | Trạng Thái |
| :--- | :--- | :--- | :--- | :--- |
| `P0` | `[Gửi biên bản Kick-off Word (.docx) & chốt Zalo nhóm dự án]` | `[PM]` | `[YYYY-MM-DD]` | `[Đang mở]` |
| `P1` | `[Mở kho lưu trữ bảo mật và cấp quyền theo vai trò RACI]` | `[Tech Lead]` | `[YYYY-MM-DD]` | `[Đang mở]` |
| `P2` | `[Lên lịch họp rà soát tiến độ tuần đầu tiên (Weekly Sync)]` | `[BA Lead]` | `[YYYY-MM-DD]` | `[Đang mở]` |

---

*Mẫu biên bản mã nguồn mở MIT thuộc dự án [METRA — Meeting Transcripts AI (Việt Nam)](https://metra-transcripts-ai.web.app/vi).*
