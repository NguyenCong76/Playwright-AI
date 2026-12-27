# Module: Tài khoản — `/my-account/`

> Mục lục: [AGENTS.md](../AGENTS.md) · [README](./README.md) · Liên quan: [checkout](./checkout.md) · [cart](./cart.md)

## 1. Tổng quan

Khi **chưa đăng nhập**, `/my-account/` hiển thị 2 form trên cùng trang: **Login** và **Register**.
Các route con `/orders/`, `/downloads/`, `/edit-account/` vẫn trả HTTP 200 nhưng nội dung vẫn là form đăng nhập.

## 2. Form đăng nhập

`form.woocommerce-form.woocommerce-form-login.login`

| Thành phần | Giá trị |
| --- | --- |
| Username | `input[name="username"]` — `Username or email address * Required` |
| Password | `input[name="password"]` — `Password * Required` |
| Ghi nhớ | `input[name="rememberme"]` — `Remember me` |
| Nút | `Log in` |
| Link | `Lost your password?` → `/my-account/lost-password/` |
| Hidden | `woocommerce-login-nonce`, `_wp_http_referer` |

## 3. Form đăng ký

`form.woocommerce-form.woocommerce-form-register.register`

| Thành phần | Giá trị |
| --- | --- |
| Email | `input[name="email"]` — `Email address * Required` |
| Mô tả | `A link to set a new password will be sent to your email address.` |
| Chính sách | `Your personal data will be used to support your experience throughout this website…` + link `privacy policy` |
| Nút | `Register` |
| Hidden | `woocommerce-register-nonce` |

Không có field mật khẩu khi đăng ký → mật khẩu tạo qua email.

## 4. Khôi phục mật khẩu — `/my-account/lost-password/`

Tiêu đề `Lost password`; câu lệnh `Lost your password? Please enter your username or email address. You will receive a link to create a new password via email.`; field `Username or email * Required`; nút `Reset password`.

## 5. Sau khi đăng nhập (chưa xác minh — cần tài khoản test)

Menu mặc định WooCommerce: `Dashboard`, `Orders`, `Downloads`, `Addresses`, `Account details`, `Log out`; route tương ứng `/my-account/orders/`, `/my-account/downloads/`, `/my-account/edit-address/`, `/my-account/edit-account/`.

## 6. Điểm cần test

- [ ] Đăng ký email mới → thông báo thành công + nhận email đặt mật khẩu.
- [ ] Đăng ký email trùng → thông báo lỗi (chuỗi mặc định WooCommerce, chưa xác minh).
- [ ] Login sai mật khẩu → báo lỗi, không tiết lộ tài khoản có tồn tại hay không.
- [ ] Login đúng → vào Dashboard, thấy đơn hàng đã đặt.
- [ ] `Lost your password?` với email không tồn tại → vẫn báo đã gửi (chống dò email).
- [ ] Truy cập `/my-account/orders/` khi chưa login → về form đăng nhập.

## 7. Ghi chú / rủi ro

- Chưa có tài khoản test trong repo → dùng biến môi trường (`WOO_USER` / `WOO_PASS`).
- Form login/register dùng nonce → automation phải đọc nonce từ trang, không hardcode.
