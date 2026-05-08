# Territorial Scope — Whiteboard AI
**Date:** 08/05/2026

---

# Câu hỏi 1: User EU?

- Có user EU hiện tại: 0
- Kế hoạch mở rộng EU 12 tháng: NO

## Kết luận
EU AI Act áp dụng = NO (ở giai đoạn hiện tại)

### Giải thích
Startup hiện chỉ target:
- Sinh viên Việt Nam
- Knowledge workers tại Việt Nam

Chưa:
- Marketing vào EU
- Onboard user EU
- Xử lý compliance cho EU market

Tuy nhiên:
Nếu sau này deploy public/global SaaS → cần reassess ngay vì AI Act có territorial effect.

---

# Câu hỏi 2: Dữ liệu Việt Nam?

## Loại dữ liệu cá nhân đang xử lý

1. Email đăng nhập
2. Tên người dùng
3. Ảnh upload bảng trắng
4. Metadata hành vi:
   - Thời gian upload
   - Số lần sử dụng
5. Địa chỉ IP / device information

---

## Có chuyển dữ liệu ra nước ngoài?

YES

### Vì:
- Dùng GPT-4o API từ [OpenAI Platform](https://platform.openai.com/?utm_source=chatgpt.com)
- Cloud/inference có thể đặt tại US region

→ Dữ liệu upload có khả năng được transfer ra ngoài Việt Nam.

---

## Kết luận

### PDPL áp dụng:
YES 

### CTIA:
YES 

### Vì:
- Xử lý dữ liệu cá nhân người Việt Nam
- Có cross-border data transfer
- Dùng third-party AI provider nước ngoài

Cần:
- Consent rõ ràng
- Privacy policy
- Data retention policy
- Rà soát nghĩa vụ CTIA khi scale

---

# Câu hỏi 3: Tầng rủi ro Luật AI VN?

## Phân loại:
Trung bình

---

## Vì:
Whiteboard AI là công cụ AI số hóa dữ liệu bảng trắng nên thuộc vào nhóm AI tạo nội dung theo phân loại tầng trung bình của dự thảo Luật AI Việt Nam. Sản phẩm không thuộc lĩnh vực y tế, tài chính, tuyển dụng hay hành pháp (tầng cao), nhưng có AI tự động tạo ra nội dung mà người dùng tin tưởng và dùng vào quyết định thật (họp, học) nên không thuôc tầng thấp.

---

## Nghĩa vụ tương ứng
- Minh bạch AI-generated output
- Có fallback khi AI sai
- Có cơ chế user correction
- Không claim misleading capability
- Log AI interaction để audit khi cần

---

# 4 Deadlines Đã Note vào Notion

- [ ] 1/1/2026 — PDPL hiệu lực 
- [ ] 1/3/2026 — Luật AI VN hiệu lực 
- [ ] 2/8/2026 — EU AI Act high-risk
- [ ] 1/3/2027 — Hết ân hạn

---

