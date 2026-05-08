# Document Trail — Whiteboard AI
**Date:** 08/05/2026
 
## Bảng đối chiếu 5 loại hồ sơ
 
| # | Loại | Status | Link/Path | Deadline build |
|---|------|:---:|---|---|
| 1 | Nhật ký kiểm thử claim AI | ✓ | `marketing_claims_audit.md` (08/05/2026) | Cập nhật hằng quý + mỗi feature mới |
| 2 | Hồ sơ rà soát điều khoản vendor | ✗ | Chưa có | **15/05/2026** |
| 3 | Nhật ký giám sát giao dịch bất thường | ✗ | Chưa có | **22/05/2026** |
| 4 | DPIA / CTIA | ✗ | Chưa có — `territorial_scope.md` là tiền đề nhưng chưa đủ | **31/05/2026** |
| 5 | Phê duyệt nội dung marketing | ✗ | Chưa có quy trình ký duyệt chính thức | **15/05/2026** |
 
---
 
## TOP 1 ưu tiên
 
**Loại:** #4 — DPIA / CTIA (Data Protection Impact Assessment / Cross-border Transfer Impact Assessment)
 
**Lý do:** PDPL đã có hiệu lực từ 1/1/2026 và Whiteboard AI đang chuyển ảnh chứa dữ liệu cá nhân sang OpenAI server tại Mỹ mà không có CTIA — đây là vi phạm trực tiếp Điều 30 PDPL, không phải rủi ro tiềm năng mà là vi phạm đang diễn ra ngay hôm nay.
 
---
 
## Template build trong 1 tuần
 
### Người chịu trách nhiệm: Phạm Minh Trí — Founder (kiêm Data Controller)
### Tần suất cập nhật: 1 lần khởi tạo + cập nhật mỗi khi thay đổi luồng dữ liệu (đổi vendor, thêm tính năng mới xử lý dữ liệu cá nhân)
 
### Sample DPIA / CTIA — 5 dòng tối thiểu:
 
```
DPIA / CTIA — Whiteboard AI
Ngày lập: 08/05/2026 | Người lập: Phạm Minh Trí
 
1. MÔ TẢ LUỒNG DỮ LIỆU
   - Loại dữ liệu: Ảnh bảng trắng (có thể chứa tên, SĐT, nội dung họp)
   - Nguồn thu thập: User upload qua web/mobile app
   - Nơi xử lý: OpenAI API (server tại Mỹ) + Tesseract (local)
   - Lưu trữ: Không lưu ảnh gốc sau 24h (cần implement)
 
2. CƠ SỞ PHÁP LÝ XỬ LÝ
   - Căn cứ: Sự đồng ý của chủ thể dữ liệu (Điều 17 PDPL)
   - Consent mechanism: Checkbox "Tôi đồng ý" trước khi upload
     (deadline implement: 15/05/2026)
 
3. ĐÁNH GIÁ RỦI RO CHUYỂN DỮ LIỆU XUYÊN BIÊN GIỚI
   - Quốc gia nhận: Hoa Kỳ
   - Vendor: OpenAI L.L.C.
   - Biện pháp bảo vệ: OpenAI Data Processing Agreement (DPA)
     + Cần ký: https://openai.com/policies/data-processing-addendum
     + Status: CHƯA KÝ — deadline 10/05/2026
   - Đánh giá mức bảo vệ tương đương: Mỹ có Executive Order AI Safety
     (10/2023); OpenAI SOC 2 Type II certified → chấp nhận được
 
4. BIỆN PHÁP GIẢM THIỂU RỦI RO
   - Không lưu ảnh gốc sau khi xử lý xong (>24h tự xóa)
   - Thêm warning: "Không upload ảnh chứa thông tin mật"
   - Cho phép user xóa toàn bộ data theo yêu cầu (right to erasure)
 
5. KẾT LUẬN & PHÊ DUYỆT
   - Rủi ro còn lại: Trung bình (chấp nhận được với biện pháp trên)
   - Người phê duyệt: Phạm Minh Trí
   - Ngày phê duyệt: 07/05/2026
   - Review tiếp theo: 08/08/2026 (hằng quý)
```