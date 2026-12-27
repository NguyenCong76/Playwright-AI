# Module: Store API & REST — `/wp-json/`

> Mục lục: [AGENTS.md](../AGENTS.md) · [README](./README.md) · Liên quan: [cart](./cart.md) · [checkout](./checkout.md) · [shop](./shop.md)

## 1. Namespace

| Namespace | Trạng thái | Dùng cho |
| --- | --- | --- |
| `wc/store/v1` | 200 | Cart/Checkout block, danh sách sản phẩm |
| `wp/v2` | 200 | Bài viết blog (`/wp-json/wp/v2/posts?per_page=1`) |
| `wc/store/v1/products/collections` | 404 | Không tồn tại trên site này |

## 2. Endpoint chính

| Endpoint | Method | Ghi chú |
| --- | --- | --- |
| `/wc/store/v1/products` | GET | Hỗ trợ `per_page`, `search`, `category` |
| `/wc/store/v1/products/{id}` hoặc `{slug}` | GET | Chi tiết sản phẩm |
| `/wc/store/v1/products/categories` | GET | 3 danh mục: id 49, 50, 20 |
| `/wc/store/v1/cart` | GET | Trả `items`, `totals`, `coupons`, `cart-hash` |
| `/wc/store/v1/cart/add-item` | POST | `{"id":2869,"quantity":1}` |
| `/wc/store/v1/cart/update-item` | POST | `key` + `quantity` |
| `/wc/store/v1/cart/remove-item` | POST | `key` |
| `/wc/store/v1/cart/apply-coupon` / `remove-coupon` | POST | Mã giảm giá |
| `/wc/store/v1/checkout` | POST | Tạo đơn, trả `order_id` |
| `/wc/store/v1/checkout/{id}` | GET | Thông tin đơn sau khi đặt |

## 3. Header & phiên

| Header / Cookie | Lấy ở đâu | Ghi chú |
| --- | --- | --- |
| `Nonce` | Response GET `/wc/store/v1/cart` | Bắt buộc với mọi request ghi |
| `Cart-Token` | Response GET `/wc/store/v1/cart` | Định danh giỏ hàng |
| `wp_woocommerce_session_*` | `Set-Cookie` | Giữ phiên giỏ hàng phía server |

## 4. Dữ liệu đã kiểm chứng

| Dữ liệu | Giá trị |
| --- | --- |
| Sản phẩm | id `2869`–`2887` (bước 2), SKU `COURSE-01`…`COURSE-10`, type `simple` |
| Sau khi thêm 1× `COURSE-01` | `totals.total_price = "1100"`, `currency_minor_unit = 2`, `currency_symbol = "$"` |
| Quy đổi | Minor unit → chia 10² khi assert (`1100` → `$11.00`) |

## 5. Điểm cần test (mức API)

- [ ] `GET /products?per_page=20` → 10 item; `prices.price` = giá sale, `prices.regular_price` = giá gốc.
- [ ] `GET /products/categories` → `count` 6 / 3 / 1 khớp với UI.
- [ ] Luồng giỏ: `GET /cart` → `POST /add-item` → `GET /cart` thấy item + `totals` mới.
- [ ] `POST /add-item` thiếu `Nonce` → 403 (không được 200).
- [ ] `quantity` = 0 / âm / chuỗi → 400 kèm `code` + `message`.
- [ ] Dùng nonce cũ/hết hạn → 403 và block checkout hiển thị lỗi.

## 6. Ghi chú / rủi ro

- Store API không yêu cầu đăng nhập → cần kiểm tra abuse/rate-limit cho `/add-item`.
- CORS đang mở (`access-control-allow-credentials` present) → kiểm tra khi ghép domain khác.
- `cart-hash` đổi mỗi khi giỏ thay đổi → dùng để phát hiện giỏ bị sửa từ tab khác.
