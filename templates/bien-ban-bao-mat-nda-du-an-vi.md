# Biên Bản Họp Bảo Mật Dự Án NDA & Kiểm Toán An Toàn Dữ Liệu (Tiếng Việt)

> **Chuẩn phòng họp kín — Zero Cloud Call Bots:** Tuyệt đối không đưa bot lạ vào các buổi họp rà soát NDA, M&A hoặc chiến lược giá. Ghi âm kín trực tiếp trên điện thoại Android bằng [**METRA**](https://play.google.com/store/apps/details?id=com.meetingtranscripts.app&referrer=utm_source%3Dgithub%26utm_medium%3Dtemplate_nda_vi) (lưu cục bộ sandbox, `300` phút Tiếng Anh Offline/tháng bằng **METRA On-Device Engine**, xuất Word/PDF chuẩn Executive bằng **METRA Super Intelligence**). Chấm điểm tuân thủ trước buổi họp tại [**Checklist Bảo Mật NDA / PDPA / GDPR →**](https://metra-transcripts-ai.web.app/offline-meeting-privacy-checklist).

---

## 1. Thông Tin Cuộc Họp Mật (NDA Classification)
- **Mức độ bảo mật:** `MẬT — RESTRICTED (Chỉ lưu hành trong danh sách tham dự)`
- **Ngày & Thời lượng:** `DD/MM/YYYY · HH:MM – HH:MM`
- **Khách hàng / Đối tác NDA:** `[Tên doanh nghiệp & Mã hợp đồng NDA]`
- **Chủ trì & Thư ký biên bản:** `[Tên PM / Pháp chế]`, `[Tên Thư ký]`
- **Điểm Checklist An Toàn Đầu Vào:** `90+/100` (kiểm tra tại [METRA Privacy Checklist](https://metra-transcripts-ai.web.app/offline-meeting-privacy-checklist))

---

## 2. Xác Nhận Đồng Thuận & Biện Pháp Bảo Vệ Dữ Liệu
- [x] Đã thông báo công khai đầu buổi họp về mục đích ghi biên bản nội bộ (tuân thủ Nghị định 13/2023 PDPA & NDA song phương).
- [x] Tắt toàn bộ bot tự động tham gia Zoom / Google Meet / Microsoft Teams.
- [x] Thiết bị ghi âm chạy tắt màn hình trên Android, tệp âm thanh giữ nguyên trong sandbox nội bộ (hoặc Google Drive AppData riêng).
- [x] Cam kết không đẩy dữ liệu cuộc họp đi huấn luyện mô hình AI công cộng.

---

## 3. Các Điểm Pháp Lý & Thương Mại Đã Thống Nhất

| Hạng mục / Điều khoản NDA | Yêu cầu từ Đối tác / Pháp chế | Quyết định chốt tại phòng họp | Người chịu trách nhiệm |
| :--- | :--- | :--- | :--- |
| Phạm vi thông tin mật (Confidential Scope) | Bao gồm tài liệu kiến trúc, bảng giá & roadmap Q1 | Chấp thuận bổ sung Phụ lục A.2 vào NDA gốc | `Pháp chế` |
| Thời hạn lưu trữ bản ghi âm gốc | Không giữ audio thô quá 14 ngày | Tự động xóa file `.m4a` sau khi 2 bên duyệt Word `.docx` | `PM / Bảo mật` |
| Quyền truy cập biên bản MoM | Chỉ cấp quyền View/Export cho ban lãnh đạo 2 bên | Phát hành file PDF có watermark danh sách người nhận | `Thư ký dự án` |

---

## 4. Rủi Ro Phát Sinh & Đầu Việc Hành Động (Action Items)

| Đầu việc (Action Item) | Chủ sở hữu (Owner) | Hạn hoàn thành | Trạng thái / Lưu ý |
| :--- | :--- | :--- | :--- |
| Gửi bảnWord `.docx` đã rà soát thông tin PII cho Pháp chế | `@thu-ky` | `Trong 2 giờ` | Không gửi file audio thô qua nhóm chat chung |
| Xác nhận lịch xóa vĩnh viễn âm thanh gốc sau khi ký | `@bao-mat-it` | `+14 ngày` | Lưu log kiểm tra tại hồ sơ tuân thủ NDA |

---

*Thuộc thư viện mã nguồn mở [`tuyenht1993/free-meeting-minutes-templates`](https://github.com/tuyenht1993/free-meeting-minutes-templates) (MIT License) · Công cụ miễn phí: [Checklist Bảo Mật NDA / PDPA](https://metra-transcripts-ai.web.app/offline-meeting-privacy-checklist) · [Tạo Word MoM](https://metra-transcripts-ai.web.app/mom-template-generator)*
