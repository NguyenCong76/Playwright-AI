# Module: Chi tiết sản phẩm — `/product/{slug}/`

> Mục lục: [AGENTS.md](../AGENTS.md) · [README](./README.md) · Liên quan: [shop](./shop.md) · [product-category](./product-category.md) · [cart](./cart.md)

## 1. Tổng quan

Sản phẩm đơn (`simple`), không biến thể, không tuỳ chọn gói/bundle.

| Thành phần | Selector / Text |
| --- | --- |
| Breadcrumb | `Home / Chứng chỉ` — **thiếu tên sản phẩm** |
| Tiêu đề | `h1.product_title` (vd `ISTQB Foundation Tiếng Việt`) + nhãn `Sale!` |
| Giá | `<del>` `$ 24.00` + `<ins>` `$ 11.00`; screen-reader `Original price was: …` / `Current price is: …` |
| Mô tả ngắn | `Luyện thi chứng chỉ quốc tế – Kiểm thử phần mềm, Kỹ thuật test case, Quy trình QA, Quản lý kiểm thử` |
| Số lượng | `input.qty[name="quantity"]` value `1`, `min="1"`, `step="1"`, `inputmode="numeric"`; nút `Decrease product quantity.` / `Increase product quantity.` |
| Thêm giỏ | `button.single_add_to_cart_button.button.alt[name="add-to-cart"][value="2869"]` |
| Meta | `SKU: COURSE-01`, `Category: Chứng chỉ` (`.product_meta`) |

## 2. Tab nội dung

| Tab | Nội dung |
| --- | --- |
| Description | Mô tả ngắn + các dòng `Khoá học gốc: Udemy`, `Playlist video giới thiệu`, `Diễn đàn thảo luận` |
| Reviews (`Reviews (0)`) | `There are no reviews yet. Be the first to review “…”` |
| Additional information | **Không có** (chỉ 1 thuộc tính nên không render tab) |

## 3. Form đánh giá

`Your rating *` (Rate…, Perfect, Good, Average, Not that bad, Very poor) · `Your review *` · `Name *` · `Email *` · checkbox `Save my name, email, and website in this browser for the next time I comment.` · nút `Submit`.

## 4. Sản phẩm liên quan

Khối `Related products` — 3 sản phẩm cùng danh mục, card giống shop (`Sale!` + `Add to cart`).

## 5. Điểm cần test

- [ ] Cặp giá gốc/sale đúng; `SKU` đúng theo từng sản phẩm (`COURSE-01`…`COURSE-10`).
- [ ] Nút `+`/`−` tăng giảm, không xuống dưới `1`; thêm giỏ với số lượng > 1 → cart đúng.
- [ ] `Add to cart` ở trang chi tiết là form POST (không AJAX) → có thể điều hướng, khác luồng shop.
- [ ] Chuyển tab Description/Reviews; `Reviews (0)` khớp số đánh giá thực tế.
- [ ] Breadcrumb thiếu tên sản phẩm → ghi nhận bug UX/SEO.
- [ ] Slug không tồn tại → 404 (chưa xác minh).

## 6. Ghi chú / rủi ro

- Có 2 luồng thêm giỏ (AJAX ở shop, POST ở trang chi tiết) → automation phải xử lý riêng.
- Review cần duyệt (chưa xác minh) → không assert review xuất hiện ngay sau khi submit.
