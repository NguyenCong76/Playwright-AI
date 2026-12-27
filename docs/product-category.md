# Module: Danh mục sản phẩm — `/product-category/{slug}/`

> Mục lục: [AGENTS.md](../AGENTS.md) · [README](./README.md) · Liên quan: [shop](./shop.md) · [product-detail](./product-detail.md)

## 1. Danh mục hiện có

| Danh mục | Slug | ID (Store API) | Số sản phẩm | Chuỗi kết quả |
| --- | --- | --- | --- | --- |
| Chứng chỉ | `chung-chi` | 49 | 6 | `Showing all 6 results` |
| Playwright | `playwright` | 20 | 3 | `Showing all 3 results` |
| Công cụ | `cong-cu` | 50 | 1 | `Showing the single result` |

Tổng 6 + 3 + 1 = 10 → khớp Shop, không sản phẩm nào thuộc 2 danh mục.

## 2. Bố cục

| Thành phần | Selector / Text |
| --- | --- |
| Breadcrumb | `Home / Chứng chỉ` (`nav.woocommerce-breadcrumb`) |
| Tiêu đề | `h1.woocommerce-products-header__title.page-title` = tên danh mục |
| Lưới | `ul.products.columns-4`; `site-main no-sidebar product-category-item-layout1 product-grid` |
| Sort | `select.orderby[name="orderby"]` — 6 option như [shop.md](./shop.md) |
| Mô tả danh mục | Không render (archive không có description) |

## 3. Sản phẩm theo danh mục

| Danh mục | Sản phẩm |
| --- | --- |
| Chứng chỉ (6) | CTAL-TAE, AI Testing, Finance Testing (CT-FT), ISTQB Foundation, Test Manager, Generative AI (CT-GenAI) |
| Playwright (3) | API automation Testing, FullStack Automation QA, Playwright TypeScript BDD |
| Công cụ (1) | Regular Expression cho Tester |

## 4. Hành vi

- Lọc theo taxonomy `product_cat`, URL dạng path (không tham số).
- Không phân trang ở cả 3 danh mục (số sản phẩm ≤ 6).
- `Add to cart` AJAX giống shop; breadcrumb bấm về trang chủ được.

## 5. Điểm cần test

- [ ] Số lượng mỗi danh mục = 6 / 3 / 1, tổng = 10.
- [ ] Không lẫn sản phẩm giữa các danh mục.
- [ ] Sort `price` / `price-desc` đúng trong từng danh mục.
- [ ] Link menu `Chứng chỉ`, `Playwright`, `Công cụ` và breadcrumb điều hướng đúng.
- [ ] Slug danh mục không tồn tại → 404 (chưa xác minh).

## 6. Ghi chú / rủi ro

- Chuỗi số ít `Showing the single result` khác số nhiều → test phải so khớp chính xác.
- Danh mục không có mô tả → trang mỏng nội dung, cân nhắc cho SEO/UX.
