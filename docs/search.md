# Module: Tìm kiếm — `/?s={keyword}`

> Mục lục: [AGENTS.md](../AGENTS.md) · [README](./README.md) · Liên quan: [shop](./shop.md) · [blog](./blog.md)

## 1. Hai luồng tìm kiếm khác nhau

| Luồng | URL | Phạm vi | Kết quả với `playwright` |
| --- | --- | --- | --- |
| Ô search ở header | `/?s={kw}&post_type=product` | **Chỉ sản phẩm** | `Showing all 3 results` (3 sản phẩm) |
| Gõ URL thủ công | `/?s={kw}` | Sản phẩm + bài viết | 3 sản phẩm + 3 bài viết |

Nguyên nhân: form header có `<input type="hidden" name="post_type" value="product" />`.

## 2. Form search ở header

| Thành phần | Selector / Text |
| --- | --- |
| Form | `form.woocommerce-product-search[role="search"]`, `action="/"` |
| Input | `input.search-field.wc-search-field[name="s"]`, placeholder `Search products…` |
| Nhãn ẩn | `label.screen-reader-text` = `Search for:` |
| Nút | `button.search-submit[title="Search for the product"]` |
| Hidden | `input[name="post_type"][value="product"]` |

## 3. Trang kết quả

| Trường hợp | Hiển thị |
| --- | --- |
| Có kết quả (product) | H1 `Search results: “playwright”`, layout như shop + `Showing all N results` |
| Có kết quả (mọi loại) | H1 `Search Results for: playwright`, trộn card sản phẩm + bài viết |
| Không có kết quả | H1 `Nothing Found` + `Sorry, but nothing matched your search terms. Please try again with some different keywords.` + form search |
| `<title>` | `Search Results for “playwright” – E-Commerce (DEV)` |
| Body class | `search search-results` |

## 4. Hành vi

- Từ khoá được in lại vào H1 và `<title>` → phải kiểm tra escape/XSS.
- Card sản phẩm trong kết quả dùng chung card của shop (giá gốc + giá sale, `Add to cart` AJAX).
- Không thấy phân trang ở cả 2 trường hợp đã kiểm tra.

## 5. Điểm cần test

- [ ] `playwright`: 3 sản phẩm + 3 bài (không `post_type`) / 3 sản phẩm (có `post_type`).
- [ ] Từ khoá tiếng Việt có dấu (`kiểm thử`, `chứng chỉ`) → ra kết quả đúng.
- [ ] Từ khoá không tồn tại → `Nothing Found` + form search vẫn dùng được.
- [ ] Chuỗi rỗng / chỉ khoảng trắng → không lỗi 500, không văng trang trắng.
- [ ] `<script>alert(1)</script>`, `'`, `%`, `_` → được escape, không XSS/SQL error.
- [ ] Tìm theo SKU (`COURSE-01`) → chưa xác minh có ra kết quả hay không.

## 6. Ghi chú / rủi ro

- Hai luồng cho 2 kết quả khác nhau → dễ sinh bug "khách tìm không thấy bài viết".
- Placeholder ghi `Search products…` nhưng gõ URL trực tiếp vẫn ra bài viết → thông điệp không nhất quán.
