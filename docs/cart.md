# Module: Giỏ hàng — `/cart/`

> Mục lục: [AGENTS.md](../AGENTS.md) · [README](./README.md) · Liên quan: [shop](./shop.md) · [checkout](./checkout.md) · [store-api](./store-api.md)

## 1. Tổng quan

`/cart/` dùng **WooCommerce Cart Block** (`wp-block-woocommerce-cart`, `wc-block-cart`): nội dung render bằng JS từ Store API, HTML gốc chỉ có placeholder.

| Trạng thái | Nội dung thấy được |
| --- | --- |
| Giỏ trống | `Your cart is currently empty!` + nút `Browse store` + khối `New in store` (4 sản phẩm) |
| Giỏ có hàng | Item (sản phẩm, giá, số lượng ±, tạm tính, nút xoá), form coupon, tổng tiền, nút sang checkout |
| Đang tải | Khối giỏ có class `is-loading` → phải chờ class này mất |

## 2. Selector / control

| Thành phần | Ghi chú |
| --- | --- |
| Khối giỏ | `.wc-block-cart`, `wp-block-woocommerce-cart` |
| Counter trên header | `.site-header-cart .cart-contents span.count-number` |
| Khối `New in store` | 4 sản phẩm, nút `a.button.add_to_cart_button.ajax_add_to_cart`, `href="/cart/?add-to-cart={id}"` |
| Cache | Response header `cf-cache-status: DYNAMIC` (không cache full-page) |
| Mini-cart | Không có (`widget_shopping_cart` không xuất hiện) — widget header chỉ là link sang `/cart/` |

## 3. Store API mà Cart Block gọi

| Endpoint | Method |
| --- | --- |
| `/wp-json/wc/store/v1/cart` | GET |
| `/wp-json/wc/store/v1/cart/add-item` | POST `{"id":2869,"quantity":1}` |
| `/wp-json/wc/store/v1/cart/update-item` | POST (`key`, `quantity`) |
| `/wp-json/wc/store/v1/cart/remove-item` | POST (`key`) |
| `/wp-json/wc/store/v1/cart/apply-coupon` / `remove-coupon` | POST |

Header bắt buộc khi POST: `Nonce` + `Cart-Token` (lấy từ response GET `/cart`), cookie `wp_woocommerce_session_*`.

## 4. Hành vi

- Thêm từ shop → counter +1; vào `/cart/` thấy đúng dòng hàng và tạm tính.
- Tiền trả về dạng minor unit: `total_price = "1100"`, `currency_minor_unit = 2`, `currency_symbol = "$"` → `$11.00`.
- Xoá hết hàng → về trạng thái trống, counter về `0`.

## 5. Điểm cần test

- [ ] Giỏ trống: đúng chuỗi `Your cart is currently empty!` + `Browse store`.
- [ ] Thêm 1 sản phẩm → counter `1`, dòng hàng đúng tên + giá sale.
- [ ] Thêm cùng sản phẩm lần 2 → quantity `2`, không nhân đôi dòng.
- [ ] Sửa số lượng `0` → dòng bị xoá; nhập số âm/chữ → bị chặn.
- [ ] Xoá hết → giỏ trống, counter `0`, không còn nút sang checkout.
- [ ] Refresh (F5) giữ nguyên giỏ (session cookie).

## 6. Ghi chú / rủi ro

- Cart là block JS: nếu JS lỗi hoặc Store API trả 403 (nonce hết hạn) → trang hiện "trống" dù server vẫn còn hàng.
- Automation phải chờ block render xong mới assert, không đọc HTML tĩnh.
