# Module: Trang chủ — `/`

> Mục lục: [AGENTS.md](../AGENTS.md) · [README](./README.md) · Liên quan: [shop](./shop.md) · [product-category](./product-category.md)

## 1. Tổng quan

Trang chủ **chính là archive sản phẩm**: body class `home archive post-type-archive post-type-archive-product woocommerce-shop woocommerce-page`, H1 = `Shop`.
Không có banner/hero, không slider, không section blog — toàn bộ nội dung là lưới 10 khoá học + thanh sort.

| Thông tin | Giá trị |
| --- | --- |
| `<title>` | `E-Commerce (DEV) – Khoá học QA & Testing` |
| H1 | `Shop` |
| Số sản phẩm | 10 (`Showing all 10 results`) |
| Layout | `ul.products.columns-4`; body `shop-columns-tablet-3 shop-columns-mobile-1` |

## 2. Header (dùng chung toàn site)

| Thành phần | Selector / Text |
| --- | --- |
| Menu chính | `Shop`, `Blog`, `Chứng chỉ`, `Playwright`, `Công cụ`, `My Account` |
| Cart widget | `.site-header-cart a.cart-contents[title="View your shopping cart"]` → `span.count-number` (`0` khi giỏ trống) |
| Search | `form.woocommerce-product-search` → `input.search-field[name="s"]` (placeholder `Search products…`) + `input[type=hidden][name="post_type"][value="product"]` |
| Theme | Botiga + header builder (`has-bhfb-builder`, khối `bhfb-*`), có cả header desktop và `bhfb-mobile` |

## 3. Footer

- Dòng duy nhất: `© 2026 E-Commerce (DEV). Proudly powered by Botiga`.
- Không có menu, social, newsletter.

## 4. Hành vi

- Cuộn hết trang là hết 10 sản phẩm → **không có phân trang**.
- `Add to cart` trên card chạy AJAX → `span.count-number` tăng 1, không điều hướng trang.
- Đổi `orderby` submit form GET → URL `/shop/?orderby=...` (xem [shop.md](./shop.md)).

## 5. Điểm cần test

- [ ] Trang chủ load được, H1 = `Shop`, đủ 10 card, có cả giá gốc và giá sale.
- [ ] Header/footer giống nhau trên `/shop/`, `/cart/`, `/blog/`, `/my-account/`.
- [ ] Cart widget: `0` khi giỏ trống → `1` sau khi thêm → giữ nguyên khi refresh.
- [ ] Mobile: lưới còn 1 cột, menu mở được.

## 6. Ghi chú / rủi ro

- Nội dung trang chủ trùng `/shop/` → cần kiểm tra canonical/SEO.
- `post_type=product` trong form search làm tìm kiếm ở header **chỉ trả sản phẩm**; gõ URL `/?s=` thủ công sẽ ra cả bài viết (xem [search.md](./search.md)).
