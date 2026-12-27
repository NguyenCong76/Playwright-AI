# Ví dụ ngắn — Số lượng ở trang chi tiết sản phẩm (`/product/{slug}/`)

## 1. Input (mock PRD, chỉ có 3 AC)

- **AC-01**: Người dùng nhập hoặc bấm `+`/`−` để chọn số lượng trước khi thêm giỏ; giá trị nhỏ nhất là `1`.
- **AC-02**: Khi số lượng `= 1`, nút `−` bị disable.
- **AC-03**: Bấm `Add to cart` với số lượng `N` → giỏ hàng có đúng `N` sản phẩm, thành tiền `= giá sale × N`.

Môi trường: DEV `https://ecom-dev.thuchanhtest.com/` · Dữ liệu: `input.qty[name="quantity"]` (`min=1`, `step=1`), nút `Decrease product quantity.` / `Increase product quantity.`, giá `$24.00` → sale `$11.00` (nguồn: `docs/product-detail.md`).

## 2. RTM

| Req/AC ID | Mô tả ngắn | Risk Level | ISTQB Techniques | Test Case IDs | Coverage Status | Gap/Note |
| --- | --- | --- | --- | --- | --- | --- |
| AC-01 | Số lượng nhập/bấm được, nhỏ nhất `1` | Medium | EP + BVA (min) + Error Guessing | TC-UI-PDP-001, 002, 003, 004 | Covered | `[ASSUMPTION]` chưa có max/tồn kho → đề xuất max `99` |
| AC-02 | Nút `−` disable khi số lượng `= 1` | Medium | Decision Table | TC-UI-PDP-005, 006 | Covered | `[ASSUMPTION]` disable bằng `disabled` hay chỉ style? |
| AC-03 | Add to cart `N` → giỏ đúng `N`, tiền `= $11.00 × N` | High | Use Case/Scenario + State Transition | TC-UI-PDP-007, 008 | Partial | Chưa nêu toast/thông báo sau khi thêm; chưa có AC cho trường hợp vượt tồn kho |

| Tổng số AC | % Covered | Partial | Missing | Tổng số TC |
| --- | --- | --- | --- | --- |
| 3 | 67% (2/3) | 1 | 0 | 8 |

## 3. Open Questions

1. `[ASSUMPTION]` Số lượng tối đa = tồn kho; khoá học ảo không giới hạn → đề xuất max `99`.
2. `[ASSUMPTION]` Sau `Add to cart` có toast (`data-success_message`) hay chỉ điều hướng sang `/cart/`? → chỉ assert URL + nội dung giỏ.
3. `[ASSUMPTION]` Nút `−` disable bằng thuộc tính `disabled` (không focus được) hay `aria-disabled="true"`?
4. Không có spec về Store API (`/wp-json/wc/store/v1/cart/add-item`) → **không** sinh TC assert payload ở đây; chuyển sang phạm vi test API.

## 4. Bảng test case (8 TC — đã đối chiếu RTM ở §2)

| Test ID | Req/AC ID | Screen/Component | Technique | Preconditions | Test Data | Steps | Expected UI Result (Visual/State/Toast/URL) | Postconditions | Priority | Category |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-UI-PDP-001 | AC-01 | `/product/{slug}/` – Quantity input | EP (valid) | Guest, giỏ trống, mở PDP, số lượng mặc định `1` | Số lượng `3` | 1) Bấm `+` hai lần <br> 2) Quan sát ô số lượng | Ô số lượng hiển thị `3`; nút `+` còn enable; không có thông báo lỗi; URL không đổi | Giỏ vẫn trống | P2 | Functional |
| TC-UI-PDP-002 | AC-01 | `/product/{slug}/` – Quantity input | BVA (min−1) | Như trên, số lượng đang `1` | Số lượng `1` | 1) Bấm `−` một lần <br> 2) Quan sát ô số lượng | Giá trị vẫn là `1`, không giảm về `0`; không hiện lỗi, không tự thêm/xoá giỏ | — | P2 | Functional |
| TC-UI-PDP-003 | AC-01 | `/product/{slug}/` – Quantity input | BVA (min) | Như trên | Số lượng `1` | 1) Xoá ô, nhập `1` <br> 2) Blur khỏi ô | Ô hiển thị `1`, không tự nhảy lên `2`/rỗng; không lỗi | — | P2 | Functional |
| TC-UI-PDP-004 | AC-01 | `/product/{slug}/` – Quantity input | EP (invalid) + Error Guessing | Như trên | `0`, `-1`, `1.5`, `abc`, `<script>alert(1)</script>` | 1) Lần lượt nhập từng giá trị <br> 2) Blur / bấm `Add to cart` | Giá trị không hợp lệ bị chặn: ô không nhỏ hơn `1`, ký tự chữ/buộc lỗi bị loại bỏ; chuỗi `<script>…` không được render thành HTML; không có lỗi hiển thị ra UI `[ASSUMPTION]` cách xử lý cụ thể | Giỏ vẫn trống | P3 | Functional |
| TC-UI-PDP-005 | AC-02 | `/product/{slug}/` – nút `−` / `+` | Decision Table (2 tổ hợp) | Như trên | Số lượng `1` → `2` | 1) Ở số lượng `1`, quan sát nút `−` <br> 2) Bấm `+` để lên `2`, quan sát lại nút `−` | Ở `1`: nút `−` disabled (mờ, không phản hồi khi bấm); ở `2`: nút `−` enable trở lại và bấm được về `1` `[ASSUMPTION]` cơ chế disable | — | P2 | Functional |
| TC-UI-PDP-006 | AC-02 | `/product/{slug}/` – nút `−` / `+` (keyboard) | Use Case (keyboard-only) | Như trên, chỉ dùng bàn phím | Số lượng `1` | 1) `Tab` tới nút `−` <br> 2) `Enter`/`Space` <br> 3) `Tab` tới nút `+`, `Enter` | Focus ring thấy rõ ở từng control; nút `−` disabled không kích hoạt được và không phát sinh giá trị `0`; nút `+` tăng lên `2`; tên control đọc được (`Decrease product quantity.` / `Increase product quantity.`) | Đưa số lượng về `1` | P3 | Usability/Accessibility |
| TC-UI-PDP-007 | AC-03 | `/product/{slug}/` → `/cart/` | Use Case/Scenario (happy path) | Guest, giỏ trống | Số lượng `2`, giá sale `$11.00` | 1) Chọn số lượng `2` <br> 2) Bấm `Add to cart` <br> 3) Quan sát header, mở `/cart/` | Header `.site-header-cart .cart-contents span.count-number` = `2`; `/cart/` có đúng 1 dòng, số lượng `2`, thành tiền `$22.00` (không có lỗi/toast lạ) | Xoá hết hàng ở `/cart/` | P1 | Functional |
| TC-UI-PDP-008 | AC-03 | `/product/{slug}/` – `Add to cart` | State Transition + Error Guessing (double-click) | Guest, giỏ trống, số lượng `2` | Số lượng `2` | 1) Bấm `Add to cart` hai lần thật nhanh <br> 2) Mở `/cart/` | Chỉ có **1** dòng sản phẩm với số lượng `2` (không nhân đôi thành `4`, không tạo 2 dòng); không hiện thông báo lỗi | Xoá hết hàng ở `/cart/` | P1 | Functional |

## 5. Phân loại & ưu tiên (đếm nhanh)

| Category | P1 | P2 | P3 | P4 | Tổng |
| --- | --- | --- | --- | --- | --- |
| Functional | 2 | 4 | 1 | 0 | 7 |
| Usability/Accessibility | 0 | 0 | 1 | 0 | 1 |
| Cross-browser/Responsive | 0 | 0 | 0 | 0 | 0 |
| **Tổng** | **2** | **4** | **2** | **0** | **8** |

> Cross-browser/Responsive = 0 vì AC/PRD không nêu breakpoint hay browser → không tự thêm TC (xem §6 SKILL.md, chống mở rộng scope). Nếu user xác nhận cần responsive → bổ sung AC trước khi sinh TC.
