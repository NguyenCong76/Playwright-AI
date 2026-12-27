---
name: ui-test-case-writer
description: Sinh test case chức năng giao diện (UI) đạt chuẩn ISTQB từ Figma/mockup, user story, PRD hoặc Acceptance Criteria — bao phủ hiển thị, tương tác người dùng, luồng trạng thái màn hình, responsive/accessibility cơ bản, kèm RTM truy vết, phân loại & ưu tiên theo rủi ro, quy tắc chống hallucination và giới hạn batch. Dùng khi cần viết hoặc review test case UI cho web app (repo này: WordPress + WooCommerce + theme Botiga).
---

# UI Test Case Writer

> Skill này chỉ sinh **test case chức năng giao diện (UI)**. Mọi kết luận phải truy vết được về AC/PRD; mọi điều không có trong spec phải gắn `[ASSUMPTION]`.

## 0. Trigger & Scope

| Nhóm | Bao gồm |
| --- | --- |
| Luồng UI | Form + validation hiển thị, navigation/link/URL, modal/drawer, tab, danh sách + sort/filter/phân trang |
| State hiển thị | loading/skeleton, empty, error, success, dirty form, unsaved warning, enable/disable control |
| Responsive / cross-browser | breakpoint, mobile/tablet/desktop, Chrome/Edge/Firefox/Safari |
| Accessibility cơ bản | keyboard-only, tab order, visible focus, label/alt/aria, contrast, screen-reader text |

**Không áp dụng** cho: test API contract/DB (xem `docs/store-api.md` + skill API), performance, security chuyên sâu, unit test code.

## 1. STOP — dừng và hỏi lại khi

1. **Thiếu AC/PRD**: chỉ có ảnh mockup mà không mô tả hành vi (chỉ suy ra được bố cục).
2. **AC mâu thuẫn**: tự mâu thuẫn hoặc mâu thuẫn với thiết kế/ghi chú UX.
3. **Chưa rõ role/quyền hiển thị**: guest vs logged-in vs admin; control nào ẩn/disable cho ai.
4. **Chưa rõ giới hạn kỹ thuật**: maxlength, số item/trang, dung lượng & định dạng file upload, breakpoint, ngôn ngữ, đơn vị tiền tệ.
5. **Muốn assert backend nhưng spec không nêu API** → **không suy diễn API contract**; chỉ viết TC quan sát được trên UI, phần còn lại đưa vào Open Questions.

Cách hỏi: câu hỏi có số, mỗi câu kèm **đề xuất mặc định** + `[ASSUMPTION]` để user chỉ cần xác nhận. Không tự chốt rồi sinh hàng loạt TC.

## 2. Kỹ thuật ISTQB trọng tâm cho UI

| Kỹ thuật | Áp dụng vào | Ví dụ UI (repo này) |
| --- | --- | --- |
| **EP** — Equivalence Partitioning | Nhóm dữ liệu hợp lệ / không hợp lệ của input; trạng thái giỏ; loại gateway | Email hợp lệ vs không hợp lệ; giỏ trống vs có hàng |
| **BVA** — Boundary Value Analysis | Độ dài ký tự, số lượng item, số trang, file upload (0 byte / vượt dung lượng), số lượng `min`/`max` | `input.qty` `min=1`, `step=1`; upload > dung lượng cho phép |
| **Decision Table** | Ẩn/hiện & enable/disable nút theo tổ hợp role + trạng thái | Nút `−` disable khi qty `=1`; `Place order` chỉ enable khi có hàng + đủ field bắt buộc |
| **State Transition** | loading → empty/error/success; dirty form → unsaved warning; submit → loading → success/fail | Cart/Checkout Block `is-loading`; xoá hết hàng → `Your cart is currently empty!` |
| **Use Case / Scenario** | Hành trình E2E, back/forward, double-click, refresh giữa chừng, mở tab mới | `/shop/` → PDP → `/cart/` → `/checkout/` → order-received |
| **Error Guessing** | XSS/input đặc biệt, mất mạng giữa chừng, tràn layout/text dài, emoji, submit 2 lần | `"><script>alert(1)</script>` vào email; tên sản phẩm dài; double-click `Add to cart` |

Nguyên tắc: mỗi AC chọn **1–2 kỹ thuật chính**, ghi rõ trong cột `Technique` của RTM và bảng TC.

## 3. Phân loại & ưu tiên

| Category | Nội dung |
| --- | --- |
| `Functional` | Hành vi đúng theo AC: hiển thị, tính toán, điều hướng, lưu dữ liệu |
| `Usability/Accessibility` | Chỉ tạo khi có cơ sở: keyboard, focus, label/alt/aria, contrast, thông báo lỗi dễ hiểu |
| `Cross-browser/Responsive` | Chỉ tạo khi spec nêu breakpoint/browser hoặc layout nhạy cảm (lưới sản phẩm `columns-4` → 3 → 1) |

| Priority | Tiêu chí (theo rủi ro) |
| --- | --- |
| `P1` | Chặn luồng chính/đặt hàng, mất dữ liệu, rò rỉ quyền hiển thị, AC `Risk = High` |
| `P2` | Luồng quan trọng nhưng có workaround, lỗi hiển thị rõ ở màn hình chính |
| `P3` | Lỗi phụ, lệch thông điệp/layout, ít dùng |
| `P4` | Hiếm gặp, phụ thuộc môi trường đặc thù, ghi nhận để cải tiến |

## 4. Ràng buộc RTM (xuất TRƯỚC khi sinh test case)

| Cột | Ý nghĩa |
| --- | --- |
| `Req/AC ID` | ID gốc từ PRD/US/AC — **không** tự đổi tên |
| `Mô tả ngắn` | 1 câu, kiểm chứng được |
| `Risk Level` | `High` / `Medium` / `Low` (rủi ro nghiệp vụ + khả năng lỗi) |
| `ISTQB Techniques` | Kỹ thuật đã dùng ở §2 |
| `Test Case IDs` | Danh sách ID sinh ra cho AC này |
| `Coverage Status` | `Covered` / `Partial` / `Missing` / `Blocked` |
| `Gap/Note` | Thiếu gì, cần hỏi gì (kèm `[ASSUMPTION]` nếu có) |

Quy tắc bắt buộc:

- **Giới hạn 1 lượt**: tối đa **15–20 AC** hoặc **50 Test Case**. Vượt → chia `Batch 1/N`, hỏi/xác nhận trước khi sinh batch tiếp.
- **Tối thiểu**: mỗi AC áp dụng được → **1 Positive + 1 Negative hoặc Boundary**.
- **Tối đa**: **5 TC/AC**, trừ khi `Risk = High` (không giới hạn cứng nhưng phải giải thích trong `Gap/Note`).
- AC không sinh được TC → `Blocked` / `Missing` + lý do, không được bỏ trống.
- `Covered` = AC đã có đủ positive + negative/boundary và **không còn gap**; còn gap → `Partial`.
- Cuối bảng RTM có dòng tổng kết: `| Tổng số AC | % Covered | Partial | Missing | Tổng số TC |`.

## 5. Cấu trúc bảng test case UI

`Test ID | Req/AC ID | Screen/Component | Technique | Preconditions | Test Data | Steps | Expected UI Result (Visual/State/Toast/URL) | Postconditions | Priority | Category`

| Cột | Quy tắc viết |
| --- | --- |
| `Test ID` | `TC-UI-<MODULE>-<nnn>` (vd `TC-UI-CART-001`), tăng dần, **không** tái sử dụng ID cũ |
| `Req/AC ID` | Đúng ID trong RTM; mỗi TC gắn **1 AC chính** |
| `Screen/Component` | Đường dẫn + thành phần (vd `/cart/ – Cart block`) |
| `Technique` | Kỹ thuật §2 + loại dữ liệu (vd `BVA (min=1)`, `Decision Table`) |
| `Preconditions` | Role (guest/logged-in), trạng thái dữ liệu, URL bắt đầu |
| `Test Data` | Giá trị cụ thể theo dữ liệu thật của DEV (vd `$11.00`, SKU `COURSE-01`); dữ liệu sinh động ghi rõ nguồn/biến môi trường |
| `Steps` | Đánh số `1) 2) 3)`, mỗi bước 1 hành động |
| `Expected UI Result` | Quan sát được: text/giá trị hiển thị, state (`disabled`, `is-loading`), toast, URL, thứ tự focus. **Không** assert payload/status code API nếu spec không nêu |
| `Postconditions` | Dọn dữ liệu: xoá giỏ, log out, xoá bản ghi test |
| `Priority` | `P1`–`P4` (§3) |
| `Category` | `Functional` / `Usability/Accessibility` / `Cross-browser/Responsive` (cột bổ sung để thoả yêu cầu phân loại §3) |

## 6. Chống hallucination

- Mọi điều **không có trong spec** → gắn `[ASSUMPTION]` ngay tại RTM/TC và lặp lại ở mục **Open Questions**.
- **Không bịa**: chuỗi thông báo chính xác, selector/class, endpoint, số lượng tối đa, breakpoint, quyền của từng role.
- Cần chuỗi/selector thật → đối chiếu `docs/*.md` và môi trường DEV (`https://ecom-dev.thuchanhtest.com/`); nếu docs ghi "chưa xác minh" thì **vẫn** đánh dấu `[ASSUMPTION]`.
- **Không suy diễn API contract** (status code, payload, nonce, header, `Cart-Token`) nếu spec không nêu — chỉ ghi 1 dòng ở `Gap/Note` rằng phần đó thuộc phạm vi test API.
- Không tự mở rộng scope: chỉ viết cho AC được giao; phát hiện vấn đề mới → ghi ở Open Questions / đề xuất AC mới.
- Không chấp nhận AC mơ hồ kiểu "hoạt động đúng" → hỏi lại hoặc ghi rõ cách hiểu trong `[ASSUMPTION]`.

## 7. Thứ tự trả kết quả

1. **Tóm tắt input**: nguồn (Figma/US/PRD/AC), số AC, môi trường + URL dùng làm cơ sở, dữ liệu tham chiếu.
2. **RTM** (§4) + dòng tổng kết.
3. **Bảng test case** (§5), nhóm theo AC hoặc theo màn hình.
4. **Phân loại & ưu tiên**: bảng đếm nhanh `Category × P1–P4`.
5. **Open Questions**: câu hỏi cho BA/PO kèm đề xuất mặc định.
6. **Ghi chú coverage/gap** + batch tiếp theo (nếu có).

Nguồn dữ liệu trong repo: `docs/*.md` (nghiệp vụ + selector/text thật), `AGENTS.md` (đường dẫn, quy ước PROD/DEV), `test-cases/` (nơi lưu test case đã sinh).

## 8. Self-check trước khi trả bài

- [ ] Mỗi AC có dòng RTM + ít nhất 1 Positive và 1 Negative/Boundary (nếu không áp dụng được thì ghi lý do).
- [ ] Không vượt 15–20 AC / 50 TC; không vượt 5 TC/AC trừ `Risk = High` (có giải thích).
- [ ] Mọi TC đủ 11 cột; `Expected UI Result` quan sát được; không assert API nội bộ.
- [ ] Không trùng ID, không sót AC, có dòng tổng kết RTM.
- [ ] Mọi giả định đã gắn `[ASSUMPTION]` và có trong Open Questions.
- [ ] Mọi TC đã có `Category` + `Priority`.
- [ ] Chuỗi/selector lấy từ `docs/*.md` hoặc được đánh dấu là giả định.

## 9. File trong skill

| File | Nội dung |
| --- | --- |
| `SKILL.md` | Hướng dẫn chính (file này) |
| `references/ui-checklist.md` | Checklist hiển thị, form, navigation, modal, block JS, responsive, a11y, error guessing |
| `references/example-short.md` | Ví dụ ngắn: 3 AC → RTM → 8 TC → phân loại → Open Questions |
| `assets/ui-testcase-template.csv` | Template CSV 11 cột + 8 dòng ví dụ (UTF-8; xoá dòng ví dụ khi dùng thật) |

Ghi chú dùng CSV: ô `Steps` dùng `1) … | 2) …` để tránh xuống dòng trong cell; mở bằng Excel thì dùng **Data → From Text/CSV** và chọn UTF-8 để không lỗi tiếng Việt.