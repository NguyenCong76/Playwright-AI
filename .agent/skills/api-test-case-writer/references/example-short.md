# Ví dụ ngắn — Store API `POST /wc/store/v1/cart/add-item`

## 1. Input (mock AC backend, 3 AC)

- **AC-01**: Thêm `COURSE-01` (id `2869`) số lượng `1` vào giỏ → giỏ có đúng 1 item, `totals.total_price = "1100"`.
- **AC-02**: `quantity` không hợp lệ (`0`, âm, chuỗi) → `400` kèm `code` + `message`, giỏ **không** thay đổi.
- **AC-03**: Thiếu hoặc dùng `Nonce` cũ/hết hạn → `403`, giỏ **không** thay đổi.

Môi trường: DEV `https://ecom-dev.thuchanhtest.com/` · Base path `/wp-json` · Nguồn dữ liệu: `docs/store-api.md` (§2 endpoint, §3 header `Nonce`/`Cart-Token`, §4 `totals.total_price = "1100"`, `currency_minor_unit = 2` → `$11.00`, §5 "thiếu `Nonce` → 403", "`quantity` = 0/âm/chuỗi → 400").
Chưa có trong spec: cấu trúc body lỗi chi tiết, status thành công của `POST` (`200` hay `201`), hành vi cộng dồn số lượng khi thêm lại, rate limit.

## 2. RTM

| Req/AC ID | Endpoint/AC | Risk Level | ISTQB Techniques | Test Case IDs | Coverage Status | Gap/Note |
| --- | --- | --- | --- | --- | --- | --- |
| AC-01 | `POST /wc/store/v1/cart/add-item` — thêm `id=2869` × `quantity=1` thành công, tổng `"1100"` | High | Use Case + State Transition | TC-API-CART-001, 002 | Covered | `[ASSUMPTION]` status thành công là `200` (spec chưa nêu) |
| AC-02 | `POST /wc/store/v1/cart/add-item` — `quantity` không hợp lệ → `400` + `code`/`message`, giỏ không đổi | Medium | EP + BVA + Error Guessing | TC-API-CART-003, 004, 005 | Covered | `[ASSUMPTION]` body lỗi `{code, message, data:{status}}` |
| AC-03 | `POST /wc/store/v1/cart/add-item` — thiếu/dùng lại `Nonce` → `403`, giỏ không đổi | High | Decision Table (nonce × giỏ) | TC-API-CART-006, 007 | Partial | Chưa nêu `code` lỗi nonce; chưa có spec rate limit cho `/add-item` |

| Tổng số AC | % Covered | Partial | Missing | Tổng số TC |
| --- | --- | --- | --- | --- |
| 3 | 67% (2/3) | 1 | 0 | 7 |

## 3. Bảng test case (7 TC — đã đối chiếu RTM ở §2)

| Test ID | Req/AC ID | Method & Endpoint | Technique | Auth & Headers | Request Payload/Params | Steps | Expected Status & Response Schema/Body | DB/Side-Effect Check | Priority |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-API-CART-001 | AC-01 | `POST /wp-json/wc/store/v1/cart/add-item` | Use Case (happy path) | Guest + `Nonce`, `Cart-Token` (từ bước 1), `Content-Type: application/json` | `{"id":2869,"quantity":1}` | 1) `GET /wp-json/wc/store/v1/cart` lấy `Nonce` + `Cart-Token` 2) `POST /cart/add-item` với body trên 3) `GET /cart` lại | `200` `[ASSUMPTION]`; body `items[]` có 1 item `id=2869`, `quantity=1`; `totals.total_price="1100"`, `currency_minor_unit=2`, `currency_symbol="$"` | `GET /cart` sau bước 2 trả đúng 1 item, tổng `"1100"` (không tạo 2 dòng) | P1 |
| TC-API-CART-002 | AC-01 | `POST /wp-json/wc/store/v1/cart/add-item` | State Transition (giỏ 1 item → thêm lại) | Như TC-001, `Nonce`/`Cart-Token` lấy lại từ `GET /cart` | `{"id":2869,"quantity":1}` (lần 2) | 1) Thực hiện TC-001 (giỏ đã có 1 item) 2) `GET /cart` lấy `Nonce` mới 3) `POST /cart/add-item` cùng body 4) `GET /cart` | `200`; **không** tạo dòng thứ 2: `items` vẫn 1 item, `quantity=2`; `totals.total_price="2200"` `[ASSUMPTION]` hành vi cộng dồn | `GET /cart` xác nhận 1 item `quantity=2`, tổng `"2200"`; dọn giỏ sau test | P2 |
| TC-API-CART-003 | AC-02 | `POST /wp-json/wc/store/v1/cart/add-item` | EP (invalid) + BVA (min−1) | Guest, `Nonce` hợp lệ, `Cart-Token` của giỏ trống | `{"id":2869,"quantity":0}` rồi `{"id":2869,"quantity":-1}` | 1) `GET /cart` lấy `Nonce` 2) `POST` với `quantity=0` 3) `POST` với `quantity=-1` 4) `GET /cart` | Mỗi request `400` (không phải `200`/`500`); body có `code` + `message`; `code` nhất quán giữa 2 lần `[ASSUMPTION]` cấu trúc `{code,message,data:{status}}` | `GET /cart` vẫn `items: []`; không có item nào được ghi | P1 |
| TC-API-CART-004 | AC-02 | `POST /wp-json/wc/store/v1/cart/add-item` | EP (type) + Error Guessing | Guest, `Nonce` hợp lệ | `{"id":2869,"quantity":"abc"}`; `{"id":2869,"quantity":null}`; `{"id":2869}` (thiếu `quantity`); `{"quantity":1}` (thiếu `id`) | 1) Lần lượt `POST` 4 body trên 2) `GET /cart` | Mỗi request `400` kèm `code` + `message`; không `500`, không tạo item | `GET /cart` vẫn `items: []` | P2 |
| TC-API-CART-005 | AC-02 | `POST /wp-json/wc/store/v1/cart/add-item` | Error Guessing (malformed JSON) | Guest, `Nonce` hợp lệ, `Content-Type: application/json` | Body cắt cụt `{"id":2869,"quantity":` | 1) `POST` body malformed 2) `GET /cart` | `400` + `code` + `message`; body không lộ stack trace/đường dẫn file | `GET /cart` vẫn `items: []`; không có log lỗi 500 | P3 |
| TC-API-CART-006 | AC-03 | `POST /wp-json/wc/store/v1/cart/add-item` | Decision Table (không nonce × giỏ trống) | Guest + `Cart-Token` **không** gửi `Nonce`; `Content-Type: application/json` | `{"id":2869,"quantity":1}` | 1) `GET /cart` lấy `Cart-Token` (không lấy `Nonce`) 2) `POST /cart/add-item` không có header `Nonce` 3) `GET /cart` (có `Nonce`) | `403` (không được `200`/`201`); body có `code` + `message`; không lộ chi tiết nội bộ | `GET /cart` vẫn `items: []`; tổng không đổi | P1 |
| TC-API-CART-007 | AC-03 | `POST /wp-json/wc/store/v1/cart/add-item` | Decision Table (nonce cũ × giỏ đã đổi) + State Transition | Guest + `Nonce` **cũ** (lấy trước khi giỏ thay đổi), `Cart-Token` hiện tại | `{"id":2869,"quantity":1}` | 1) `GET /cart` lấy `Nonce` A 2) `POST /add-item` thành công (giỏ đổi) 3) `GET /cart` lấy `Nonce` B 4) `POST /add-item` lại bằng `Nonce` A 5) `GET /cart` | `403` (không `200`, không `500`); body `code` + `message`; giỏ không tăng thêm | `GET /cart` vẫn `quantity=1`, tổng `"1100"`; dọn giỏ sau test | P1 |

> Không có TC cho idempotency/rate-limit/DB vì `docs/store-api.md` chỉ ghi "cần kiểm tra abuse/rate-limit cho `/add-item`" (chưa có spec) → đưa vào Open Questions, không tự bịa ngưỡng.

## 4. Phân loại & ưu tiên (đếm nhanh)

| Category | P1 | P2 | P3 | P4 | Tổng |
| --- | --- | --- | --- | --- | --- |
| Functional/Contract | 2 | 2 | 1 | 0 | 5 |
| Security (AuthN/AuthZ) | 2 | 0 | 0 | 0 | 2 |
| Reliability/Idempotency | 0 | 0 | 0 | 0 | 0 |
| Performance/Rate-limit | 0 | 0 | 0 | 0 | 0 |
| **Tổng** | **4** | **2** | **1** | **0** | **7** |

> Reliability/Idempotency = 0 vì spec chưa nêu `Idempotency-Key`/retry; Performance/Rate-limit = 0 vì chưa có ngưỡng quota → không tự thêm TC (xem §6 SKILL.md).

## 5. Open Questions

1. `[ASSUMPTION]` Status thành công của `POST /cart/add-item` là `200` (WooCommerce Store API) hay `201`? → đề xuất chốt theo response thật trên DEV rồi cập nhật `docs/store-api.md`.
2. `[ASSUMPTION]` Body lỗi có dạng `{code, message, data:{status}}`? Cần `code` cụ thể cho `quantity` không hợp lệ và cho `Nonce` thiếu/hết hạn.
3. `[ASSUMPTION]` Thêm lại cùng `id` → cộng dồn `quantity` (TC-002) hay tạo dòng mới? Cần AC xác nhận.
4. Chưa có spec rate limit/abuse cho `/add-item` (docs ghi "cần kiểm tra") → đề xuất ngưỡng N request/phút + hành vi `429` trước khi sinh TC.
5. Chưa có spec DB/audit log → `DB/Side-Effect Check` chỉ dùng `GET /cart` làm nguồn kiểm chứng thay thế; nếu có nguồn DB, bổ sung TC assert riêng.
6. `Nonce` hết hạn theo thời gian hay theo thay đổi giỏ? TC-007 hiện giả định "giỏ đổi → nonce cũ invalid"; cần xác nhận để bổ sung TC time-based (BVA thời gian).

