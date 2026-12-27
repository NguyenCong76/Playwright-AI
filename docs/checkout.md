# Module: Thanh toán — `/checkout/`

> Mục lục: [AGENTS.md](../AGENTS.md) · [README](./README.md) · Liên quan: [cart](./cart.md) · [my-account](./my-account.md) · [store-api](./store-api.md)

## 1. Tổng quan

`/checkout/` dùng **WooCommerce Checkout Block** (`wp-block-woocommerce-checkout wc-block-checkout`), render bằng JS từ Store API.

| Tình huống | Hành vi |
| --- | --- |
| Giỏ trống | Bị đẩy về `/cart/` — response chính là trang Cart (`Your cart is currently empty!`) |
| Giỏ có hàng | Render form, class `is-loading` được gỡ khi tải xong |
| Đặt hàng xong | Trang order-received `/checkout/order-received/{id}/?key=…` (chưa xác minh) |

## 2. Các block có trong trang (DOM thật trên DEV)

| Block | Nội dung |
| --- | --- |
| `checkout-contact-information-block` | Email liên hệ (bắt buộc) |
| `checkout-shipping-address-block`, `billing-address-block` | Họ tên, địa chỉ, thành phố, mã bưu chính, quốc gia, điện thoại |
| `checkout-shipping-method-block`, `shipping-methods-block` | Phương thức vận chuyển (khoá học ảo nên thường trống) |
| `checkout-pickup-options-block` | Nhận hàng tại điểm bán (nếu bật) |
| `checkout-payment-block` | Danh sách cổng thanh toán |
| `checkout-order-note-block`, `checkout-terms-block` | Ghi chú đơn, điều khoản |
| `checkout-actions-block` | Nút đặt hàng (`Place order`) |
| `checkout-order-summary-*` | Item, form coupon, subtotal, discount, fee, shipping, taxes, tổng |

> Tên field chi tiết bên trong mỗi block là mặc định của WooCommerce Blocks, **chưa xác minh** đầy đủ (phải điền form thật mới thấy).

## 3. Cổng thanh toán bật trên DEV

| Gateway | Nhãn hiển thị | Ghi chú |
| --- | --- | --- |
| `bacs` | `Direct bank transfer` | Chuyển khoản ngân hàng |
| `cod` | `Cash on delivery` | Thanh toán khi nhận hàng |
| `ppcp-gateway` | `PayPal` | PayPal Payments, cấu hình `"environment":"TEST"` |
| `cheque` | — | **Không bật** |

## 4. Luồng dữ liệu

- Field/khối lấy từ Store API (`/wc/store/v1/cart`, `/wc/store/v1/checkout`).
- `POST /wc/store/v1/checkout` trả `order_id`, `status`, `payment_result` → sau đó chuyển sang order-received.
- `Nonce` + `Cart-Token` lấy từ GET `/cart`; hết hạn → lỗi 403 khi đặt hàng.

## 5. Điểm cần test

- [ ] Vào `/checkout/` khi giỏ trống → chuyển về `/cart/`.
- [ ] Có hàng → form hiện đủ khối, `is-loading` mất trong vài giây.
- [ ] Bỏ trống field bắt buộc → thông báo lỗi đúng tại field.
- [ ] Chọn từng gateway → đặt hàng thành công, đơn xuất hiện ở `/my-account/orders/`.
- [ ] Tổng tiền = giá sale × số lượng (kiểm tra `subtotal` và `total`).
- [ ] Refresh giữa chừng hoặc bấm Back → không mất giỏ, không tạo đơn trùng.

## 6. Ghi chú / rủi ro

- Block JS nên automation phải chờ `wc-block-checkout` hết `is-loading` rồi mới fill form.
- PayPal đang ở môi trường `TEST` → không dùng để assert giao dịch thật.
