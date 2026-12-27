# AGENTS.md

Site thương mại điện tử bán khoá học QA/Testing: **WordPress + WooCommerce**, theme **Botiga**, tiền tệ **USD**, nội dung tiếng Việt. Domain `thuchanhtest.com` là môi trường **test/demo** phục vụ luyện tập và kiểm thử tự động.

## 1. Môi trường

| Môi trường | URL | Tài khoản | Mật khẩu | Role |
| --- | --- | --- | --- | --- |
| PROD | https://ecom.thuchanhtest.com/ | `${PROD_USER}` | `${PROD_PASS}` | Shop manager |
| DEV | https://ecom-dev.thuchanhtest.com/ | `${DEV_USER}` | `${DEV_PASS}` | Shop manager |

> Không lưu tài khoản/mật khẩu trong repo. Giá trị thật nằm ở `.env` (local, đã gitignore) hoặc biến môi trường cùng tên.

## 2. Đường dẫn chính (dùng chung cho cả 2 môi trường)

| Trang | Đường dẫn | Ghi chú |
| --- | --- | --- |
| Trang chủ | `/` | |
| Shop | `/shop/` | 10 sản phẩm, có sort + "Add to cart" |
| Danh mục | `/product-category/chung-chi/`, `/product-category/cong-cu/`, `/product-category/playwright/` | 3 danh mục trên menu |
| Chi tiết SP | `/product/{slug}/` | Hiển thị giá gốc (gạch ngang) + giá sale |
| Giỏ hàng | `/cart/` | |
| Thanh toán | `/checkout/` | |
| Tài khoản | `/my-account/` | Đăng nhập, đơn hàng |
| Blog | `/blog/` | Danh sách bài viết |
| Sitemap | `/wp-sitemap.xml` | Liệt kê toàn bộ URL của site |

# 3. Cấu trúc 

| Đường dẫn | Mô tả |
|---|---|
| `docs/` | Tài liệu dự án (nghiệp vụ, test case, API docs, ghi chú) |
|`AGENT.md`| File tổng quan dự án cho Agent |
|`.agent/skills/`| Skill của agent (1 thư mục/skill: `SKILL.md` + `references/` + `assets/`) |
|`.agent/skills/SKILL.md`| **Router — đọc file này TRƯỚC** khi viết/review test case: chọn `ui-test-case-writer` (giao diện) hay `api-test-case-writer` (REST/GraphQL/webhook) |
|`.agent/skills/ui-test-case-writer/`| Sinh test case giao diện chuẩn ISTQB: RTM trước, bảng TC 11 cột, giới hạn 15–20 AC / 50 TC, chống hallucination (`[ASSUMPTION]`) |
|`.agent/skills/api-test-case-writer/`| Sinh test case API (REST/GraphQL/webhook) chuẩn ISTQB: RTM trước, bảng TC 10 cột, ma trận status/error, EP/BVA/Decision Table/State Transition/Error Guessing, giới hạn 15–20 AC hoặc 50 TC |

# 4. Quy ước
- **PROD**: Không ghi tài khoản/mật khẩu vào docs; chỉ ghi tên biến môi trường; hạn chế xoá dữ liệu (cần có xác nhận của user); không commit credential, session, cookie hoặc dữ liệu nhạy cảm, Không lưu mật khẩu vào repo.
- **DEV**: Nơi test chính, thoải mái tạo/xoá.
- Khi viết/review test case: **luôn đọc `.agent/skills/SKILL.md` (router) trước** để chọn đúng skill UI hay API.
- Khi viết tài liệu, phong cách ngắn gọn dễ hiểu khoảng 40 dòng, dùng gạch đầu dòng hoặc bảng, 
- Khi có kiến thức hoặc viết xong test case mới luôn hỏi người dùng có cần cập nhật/tạo docs không.
- Mỗi khi chat nếu tôi không đồng ý và phải làm lại, hãy tự nghĩ xem phải cập nhật/ tạo mới gì trong docs liên quan, đề xuất để lần sau không làm sai nữa.