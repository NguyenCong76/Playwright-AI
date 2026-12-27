# Module: Shop — `/shop/`

> Mục lục: [AGENTS.md](../AGENTS.md) · [README](./README.md) · Liên quan: [home](./home.md) · [product-category](./product-category.md) · [product-detail](./product-detail.md) · [cart](./cart.md)

## 1. Tổng quan

Danh sách toàn bộ 10 sản phẩm. Không sidebar (`site-main no-sidebar`), không filter giá/thuộc tính, không phân trang.

| Thông tin | Giá trị |
| --- | --- |
| Kết quả | `.woocommerce-result-count` = `Showing all 10 results` |
| Lưới | `ul.products.columns-4` (tablet 3, mobile 1) |
| Sắp xếp | `form.woocommerce-ordering` → `select.orderby[name="orderby"]` |

## 2. Thanh sắp xếp (value → nhãn)

| `value` | Nhãn hiển thị |
| --- | --- |
| `menu_order` | Default sorting |
| `popularity` | Sort by popularity |
| `rating` | Sort by average rating |
| `date` | Sort by latest |
| `price` | Sort by price: low to high |
| `price-desc` | Sort by price: high to low |

## 3. Card sản phẩm

| Thành phần | Selector / Text |
| --- | --- |
| Nhãn giảm giá | `Sale!` |
| Giá | `<del>` `$ 24.00` + `<ins>` `$ 11.00`; screen-reader: `Original price was: $24.00.` / `Current price is: $11.00.` |
| Tên + link | `a.woocommerce-LoopProduct-link` → `/product/{slug}/` |
| Nút thêm giỏ | `a.button.product_type_simple.add_to_cart_button.ajax_add_to_cart` |
| Thuộc tính nút | `data-product_id` (vd `2881`), `data-product_sku` (`COURSE-07`), `data-quantity="1"`, `data-success_message="“…” has been added to your cart"` |
| Fallback (không JS) | `href="/shop/?add-to-cart={product_id}"` |

## 4. Hành vi

- Thêm giỏ bằng AJAX: nút nhận class `loading` → `added`, `span.count-number` tăng, URL không đổi.
- `orderby` submit GET; `menu_order` = thứ tự mặc định cấu hình trong admin.
- Không có sao đánh giá trên card dù vẫn có option sort theo `rating`.

## 5. Điểm cần test

- [ ] Đủ 10 card, đúng tên/slug/giá gốc/giá sale (đối chiếu [environments.md](./environments.md)).
- [ ] 6 kiểu sort: `price` phải từ `$11.00` lên, `price-desc` phải từ `$70.00` xuống.
- [ ] Add to cart: `count-number` `0 → 1`; thêm lại → `2`; Store API `/cart` khớp số lượng.
- [ ] Thêm cùng sản phẩm 2 lần → cộng dồn số lượng, không tạo 2 dòng.
- [ ] `product_id` / `product_sku` khớp giữa shop ↔ trang chi tiết sản phẩm.

## 6. Ghi chú / rủi ro

- `data-success_message` của theme dễ lệch khi đổi ngôn ngữ → tránh assert cứng chuỗi này.
- Shop và trang chủ dùng chung template → sửa 1 chỗ ảnh hưởng cả 2.
