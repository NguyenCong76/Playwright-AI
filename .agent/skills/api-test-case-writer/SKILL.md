---
name: api-test-case-writer
description: Sinh test case API (REST/GraphQL/webhook) đạt chuẩn ISTQB từ OpenAPI/Swagger, sequence diagram hoặc AC backend — bao phủ contract, validation, auth/authorization (RBAC), mã lỗi HTTP, tính nhất quán dữ liệu (DB/side-effect), idempotency, rate limit, pagination/filtering; kèm RTM truy vết trước khi sinh TC, phân loại & ưu tiên theo rủi ro, quy tắc chống hallucination và giới hạn batch. Dùng khi cần viết hoặc review test case API cho backend/web app (repo này: WordPress + WooCommerce Store API `/wp-json/wc/store/v1`, xem `docs/store-api.md`).
---

# API Test Case Writer

> Skill này chỉ sinh **test case API** (REST/GraphQL/webhook). Mọi khẳng định về schema, field, status code, error code, quyền, quota phải truy vết được về spec (OpenAPI/Swagger, sequence diagram, AC backend, `docs/*.md`); mọi điều không có trong spec phải gắn `[ASSUMPTION]`.

## 0. Trigger & Scope

| Nhóm | Bao gồm |
| --- | --- |
| Contract | Request/response schema, tên/type/required field, enum, `null` vs thiếu field, `Content-Type`/`Accept`, versioning, backward-compat (thêm field không phá client cũ) |
| Validation | Required, type, format (email/date/uuid/phone), min/max length, enum, regex, payload size, timestamp/expiry, giá trị lạ (`NaN`, `1e309`, booleans) |
| Auth / AuthZ | API key, JWT/bearer, session cookie, `Nonce`/`Cart-Token`, token thiếu/hết hạn/sai chữ ký, role × resource × action (RBAC), IDOR/ownership, tenant isolation |
| Status & error | 2xx/3xx/4xx/5xx đúng ngữ cảnh, error body nhất quán (`code`/`message`/`data.status`/`errors[]`), không lộ stack trace/SQL/đường dẫn nội bộ |
| Data consistency | Response ↔ DB, tổng tiền/tồn kho/trạng thái, side-effect (email, log, webhook, cache), rollback khi partial failure |
| Reliability | Idempotency (`Idempotency-Key`), retry, duplicate request, race condition/concurrent update, timeout mạng giữa chừng |
| List & query | Pagination (`page`/`per_page`/`limit`/`offset`/`cursor`), sort, filter, search, tổng số item, trang vượt cuối, tham số lạ |
| Rate limit / performance | **Chỉ khi spec nêu**: quota, `429` + `Retry-After`, `X-RateLimit-*`, ngưỡng timeout, N+1 query |
| Webhook / GraphQL | Chữ ký HMAC, replay/timestamp window, retry + ordering, ACK `2xx`; GraphQL: `errors[]`, `extensions.code`, partial data + `200`, introspection, query depth/alias abuse |

**Không áp dụng** cho: hiển thị/tương tác giao diện (→ skill `ui-test-case-writer`), load test có tool chuyên dụng, pentest khai thác chuyên sâu, unit test code.

## 1. STOP — dừng và hỏi lại khi

1. **Thiếu payload mẫu** (request + response example thật hoặc schema đầy đủ) → không tự bịa field/giá trị.
2. **Thiếu error code chuẩn**: không rõ cấu trúc body lỗi (`{code,message}` vs `{errors:[]}` vs `{error:{...}}`), danh sách mã nghiệp vụ, hay status mong đợi (400 vs 422, 403 vs 404).
3. **Thiếu quy tắc phân quyền**: role nào được gọi endpoint nào (guest/customer/shop manager/admin), ownership/tenant, scope của token.
4. **Không rõ cơ chế auth + cách lấy credential** (nonce/cookie, `Cart-Token`, JWT issuer/audience/expiry, refresh flow).
5. **AC mơ hồ hoặc mâu thuẫn** ("trả về đúng", "xử lý lỗi phù hợp", hoặc AC ghi `200` cho hành vi thực tế phải `201`/`204`).
6. **Chưa rõ dữ liệu seed/ID thật** để assert (id sản phẩm, giá, tổng tiền, đơn vị tiền tệ) hoặc môi trường chạy (PROD/DEV).
7. **Không có spec cho contract nội bộ** (bảng DB, field, cache key, message queue) → không suy diễn; đưa vào Open Questions thay vì viết TC assert DB.

Cách hỏi: câu hỏi có số, mỗi câu kèm **đề xuất mặc định** + `[ASSUMPTION]` để user chỉ cần xác nhận. Không tự chốt rồi sinh hàng loạt TC.

## 2. Kỹ thuật ISTQB trọng tâm cho API

| Kỹ thuật | Áp dụng vào | Ví dụ API (repo này) |
| --- | --- | --- |
| **EP** — Equivalence Partitioning | Nhóm giá trị hợp lệ/không hợp lệ của field, loại token, loại role, loại resource | `quantity`: số nguyên dương (valid) / `0`, âm, `"abc"`, `null`, thiếu field (invalid) |
| **BVA** — Boundary Value Analysis | `min`/`max` của số lượng, độ dài chuỗi (min−1, min, max, max+1), `per_page`/`limit`/`offset`, kích thước payload, `exp`/`iat` của token, timestamp `expires` | `per_page=1`, `per_page=20`, `per_page=100`, `per_page=101`; `page=0`, `page=lastpage`, `page=lastpage+1` |
| **Decision Table** | Ma trận **auth/role × trạng thái tài nguyên × điều kiện nghiệp vụ** → status + side-effect | Gọi `POST /cart/add-item`: guest/khách đã login × có nonce/không nonce × nonce còn hạn/hết hạn × sản phẩm còn/hết hàng |
| **State Transition** | Vòng đời bản ghi qua `POST` → `PUT`/`PATCH` → `DELETE`, state không hợp lệ, thao tác lặp | Giỏ: empty → có item → cập nhật số lượng → xoá item → empty; đơn: pending → processing → cancelled (huỷ 2 lần) |
| **Error Guessing** | Malformed JSON, injection payload (`' OR 1=1--`, `<script>`, `../`), token hết hạn/sai chữ ký, duplicate request, race condition, partial failure, header thiếu/sai | Body cắt cụt `{"id":2869,` → `400`; gửi `add-item` 2 lần song song cùng `Cart-Token` |
| **Use Case / Scenario** (bổ trợ) | Chuỗi call nhiều bước, webhook sau commit, rollback | `GET /cart` → `POST /add-item` → `GET /cart` (assert `totals.total_price`) → `POST /checkout` → `GET /checkout/{id}` |

Nguyên tắc: mỗi AC chọn **1–2 kỹ thuật chính**, ghi rõ trong cột `ISTQB Techniques` (RTM) và `Technique` (bảng TC). Bảng tra nhanh: `references/api-status-matrix.md` §10.

## 3. Phân loại & ưu tiên

| Category | Nội dung |
| --- | --- |
| `Functional/Contract` | Đúng AC + đúng contract: status, schema, kiểu dữ liệu, phân trang/filter, side-effect nghiệp vụ |
| `Security (AuthN/AuthZ)` | Thiếu/sai/hết hạn credential, RBAC, IDOR/ownership, leo quyền, lộ dữ liệu role khác, không lộ thông tin nội bộ trong lỗi |
| `Reliability/Idempotency` | Retry, duplicate request, race condition, rollback/transaction, timeout/mất kết nối, nhất quán dữ liệu sau lỗi |
| `Performance/Rate-limit` | **Chỉ khi spec nêu**: vượt quota → `429` + `Retry-After`, header `X-RateLimit-*`, ngưỡng thời gian phản hồi |

| Priority | Tiêu chí (theo rủi ro) |
| --- | --- |
| `P1` | Chặn luồng chính (đặt hàng/thanh toán), mất hoặc sai dữ liệu, rò rỉ quyền/dữ liệu, AC `Risk = High`, sai contract ảnh hưởng client |
| `P2` | Luồng quan trọng có workaround, sai thông điệp lỗi/status phụ, thiếu validation ở field ít dùng |
| `P3` | Lỗi cạnh (header phụ, tham số lạ, message chưa đồng nhất), ít dùng |
| `P4` | Hiếm gặp, phụ thuộc môi trường đặc thù, ghi nhận để cải tiến |

> Cột `Category` **không** nằm trong 10 cột bảng TC bắt buộc (§5) → thể hiện ở bảng tổng hợp `Category × P1–P4` (§7) và (tuỳ chọn) thêm cột thứ 11 sau `Priority` nếu user muốn lưu kèm bảng TC.

## 4. Ràng buộc RTM (xuất TRƯỚC khi sinh test case)

| Cột | Ý nghĩa |
| --- | --- |
| `Req/AC ID` | ID gốc từ OpenAPI operation (`operationId`), AC backend, sequence diagram — **không** tự đổi tên |
| `Endpoint/AC` | `METHOD /path` + điều kiện kiểm chứng được (1 dòng, vd `POST /wc/store/v1/cart/add-item` — thiếu `Nonce` → 403) |
| `Risk Level` | `High` / `Medium` / `Low` (rủi ro nghiệp vụ + khả năng lỗi + mức ảnh hưởng dữ liệu) |
| `ISTQB Techniques` | Kỹ thuật đã dùng ở §2 |
| `Test Case IDs` | Danh sách ID sinh ra cho AC này |
| `Coverage Status` | `Covered` / `Partial` / `Missing` / `Blocked` |
| `Gap/Note` | Thiếu gì, cần hỏi gì (kèm `[ASSUMPTION]` nếu có) |

Quy tắc bắt buộc:

- **Giới hạn 1 lượt**: tối đa **15–20 AC/Endpoint** hoặc **50 Test Case**. Vượt → chia `Batch 1/N`, hỏi/xác nhận trước khi sinh batch tiếp.
- **Tối thiểu**: mỗi AC áp dụng được → **1 Positive + 1 Negative hoặc Boundary**.
- **Tối đa**: **5 TC/AC**, trừ khi `Risk = High` (không giới hạn cứng nhưng phải giải thích trong `Gap/Note`).
- AC không sinh được TC → `Blocked` / `Missing` + lý do, không được bỏ trống.
- `Covered` = AC đã có positive + negative/boundary và **không còn gap**; còn gap → `Partial`.
- Cuối bảng RTM có dòng tổng kết: `| Tổng số AC | % Covered | Partial | Missing | Tổng số TC |`.

## 5. Cấu trúc bảng test case API

`Test ID | Req/AC ID | Method & Endpoint | Technique | Auth & Headers | Request Payload/Params | Steps | Expected Status & Response Schema/Body | DB/Side-Effect Check | Priority`

| Cột | Quy tắc viết |
| --- | --- |
| `Test ID` | `TC-API-<MODULE>-<nnn>` (vd `TC-API-CART-001`), tăng dần, **không** tái sử dụng ID cũ |
| `Req/AC ID` | Đúng ID trong RTM; mỗi TC gắn **1 AC chính** |
| `Method & Endpoint` | `POST /wp-json/wc/store/v1/cart/add-item` — đúng path + namespace thật |
| `Technique` | Kỹ thuật §2 + loại dữ liệu (vd `BVA (per_page max+1)`, `Decision Table` 3 tổ hợp) |
| `Auth & Headers` | Credential + header bắt buộc: `Nonce`, `Cart-Token`, `Cookie`, `Authorization`, `Content-Type`, `Idempotency-Key`; ghi rõ **thiếu/sai gì** ở TC negative |
| `Request Payload/Params` | Body/query/path **nguyên văn** (JSON hoặc `key=value`); dữ liệu động ghi nguồn/biến môi trường, không bịa ID |
| `Steps` | Đánh số `1) 2) 3)`, mỗi bước 1 request/hành động; ghi rõ bước lấy credential (vd `1) GET /cart` lấy `Nonce`) |
| `Expected Status & Response Schema/Body` | Status code chính xác + assert schema/field cụ thể (vd `200`, `totals.total_price = "1100"`, `currency_minor_unit = 2`); lỗi: `code` + `message` + `data.status`; **không** assert field không có trong spec |
| `DB/Side-Effect Check` | Cách kiểm chứng nhất quán: gọi lại `GET` để so sánh, đếm bản ghi, email/log/webhook đã bắn, state không đổi khi request lỗi; nếu không có spec DB → ghi `N/A – no DB spec` + `[ASSUMPTION]` |
| `Priority` | `P1`–`P4` (§3) |

Quy ước giá trị tiền trong repo này: `currency_minor_unit = 2` → `1100` = `$11.00` (nguồn: `docs/store-api.md`).

## 6. Chống hallucination & deliverable

- Mọi điều **không có trong spec** → gắn `[ASSUMPTION]` ngay tại RTM/TC và lặp lại ở mục **Open Questions**.
- **Không bịa**: tên field, kiểu dữ liệu, enum, error `code`/`message`, status code, header, quota, tên bảng/cột DB, `/wp-json/...` namespace chưa xác minh, ID sản phẩm/đơn hàng.
- Cần giá trị thật → đối chiếu `docs/*.md` (repo này: `docs/store-api.md`), OpenAPI/Swagger, sequence diagram, hoặc môi trường DEV (`https://ecom-dev.thuchanhtest.com/`); nếu docs ghi "chưa xác minh" thì **vẫn** đánh dấu `[ASSUMPTION]`.
- **Không suy diễn** schema/field ngoài spec: nếu response thật có thêm field mà spec không nêu → ghi `Gap/Note`, không assert.
- Case **không có spec** (rate limit, idempotency, webhook retry) → không tự tạo TC khẳng định hành vi; chỉ ghi Open Questions + đề xuất AC bổ sung.
- Không tự mở rộng scope: chỉ viết cho AC/endpoint được giao; phát hiện vấn đề mới → Open Questions.
- Không chấp nhận AC mơ hồ kiểu "API hoạt động đúng" → hỏi lại hoặc ghi rõ cách hiểu trong `[ASSUMPTION]`.
- **Deliverable**: `SKILL.md` + `references/api-status-matrix.md` + `assets/api-testcase-template.csv` + 1 ví dụ ngắn (`references/example-short.md`, tóm tắt inline ở §10).

## 7. Thứ tự trả kết quả

1. **Tóm tắt input**: nguồn (OpenAPI/Swagger, sequence diagram, AC backend, `docs/*.md`), số endpoint/AC, môi trường + base URL, dữ liệu seed tham chiếu.
2. **RTM** (§4) + dòng tổng kết.
3. **Bảng test case** (§5), nhóm theo endpoint hoặc theo AC.
4. **Phân loại & ưu tiên**: bảng đếm nhanh `Category × P1–P4`.
5. **Open Questions**: câu hỏi cho BA/Backend/PO kèm đề xuất mặc định.
6. **Ghi chú coverage/gap** + batch tiếp theo (nếu có).

Nguồn dữ liệu trong repo: `docs/*.md` (schema/endpoint/giá trị đã kiểm chứng), `AGENTS.md` (môi trường, quy ước PROD/DEV), `test-cases/` (nơi lưu test case đã sinh).

## 8. Self-check trước khi trả bài

- [ ] Mỗi AC có dòng RTM + ít nhất 1 Positive và 1 Negative/Boundary (nếu không áp dụng được thì ghi lý do).
- [ ] Không vượt 15–20 AC/Endpoint hoặc 50 TC; không vượt 5 TC/AC trừ `Risk = High` (có giải thích).
- [ ] Mọi TC đủ 10 cột; status code + schema/body assert cụ thể; có `DB/Side-Effect Check` (hoặc ghi rõ `N/A – no DB spec`).
- [ ] Mọi TC negative nêu rõ **thiếu/sai gì** ở `Auth & Headers` hoặc payload.
- [ ] Không trùng ID, không sót AC, có dòng tổng kết RTM.
- [ ] Mọi giả định đã gắn `[ASSUMPTION]` và có trong Open Questions.
- [ ] Mọi TC đã có `Priority`; bảng `Category × P1–P4` khớp tổng số TC.
- [ ] Field/error code/status/ID lấy từ spec hoặc `docs/*.md`, hoặc được đánh dấu là giả định.

## 9. File trong skill

| File | Nội dung |
| --- | --- |
| `SKILL.md` | Hướng dẫn chính (file này) |
| `references/api-status-matrix.md` | Ma trận status code + error body, bảng tra auth/RBAC, pagination/filter, idempotency/race, rate limit, webhook/GraphQL, error guessing, chọn nhanh kỹ thuật |
| `references/example-short.md` | Ví dụ ngắn (Store API `/cart/add-item`): 3 AC → RTM → 7 TC → phân loại → Open Questions |
| `assets/api-testcase-template.csv` | Template CSV 10 cột + dòng ví dụ (UTF-8; xoá dòng ví dụ khi dùng thật) |

Ghi chú dùng CSV: ô `Steps` dùng `1) … | 2) …` để tránh xuống dòng trong cell; mở bằng Excel thì dùng **Data → From Text/CSV** và chọn UTF-8 để không lỗi tiếng Việt.

## 10. Ví dụ ngắn (tóm tắt)

Input: AC backend — `POST /wp-json/wc/store/v1/cart/add-item` phải có `Nonce` (lấy từ `GET /cart`); body `{"id":2869,"quantity":1}`; `quantity = 0/âm/chuỗi` → `400` kèm `code` + `message`; thiếu `Nonce` → `403`. Nguồn: `docs/store-api.md`.

| Req/AC ID | Endpoint/AC | Risk Level | ISTQB Techniques | Test Case IDs | Coverage Status | Gap/Note |
| --- | --- | --- | --- | --- | --- | --- |
| AC-01 | `POST /cart/add-item` — thêm `COURSE-01` ×1 thành công, tổng `"1100"` | High | Use Case + State Transition | TC-API-CART-001, 002 | Covered | `[ASSUMPTION]` status thành công là `200` |
| AC-02 | `POST /cart/add-item` — `quantity` không hợp lệ → `400` + `code`/`message` | Medium | EP + BVA + Error Guessing | TC-API-CART-003, 004, 005 | Covered | `[ASSUMPTION]` body lỗi dạng `{code,message,data:{status}}` |
| AC-03 | `POST /cart/add-item` — thiếu/dùng lại `Nonce` → `403`, giỏ không đổi | High | Decision Table (nonce × giỏ) | TC-API-CART-006, 007 | Partial | Chưa nêu `code` lỗi nonce; chưa có spec rate limit → Open Question |

| Tổng số AC | % Covered | Partial | Missing | Tổng số TC |
| --- | --- | --- | --- | --- |
| 3 | 67% (2/3) | 1 | 0 | 7 |

Ví dụ 1 dòng TC (bảng đầy đủ 7 TC: `references/example-short.md`):

| Test ID | Req/AC ID | Method & Endpoint | Technique | Auth & Headers | Request Payload/Params | Steps | Expected Status & Response Schema/Body | DB/Side-Effect Check | Priority |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-API-CART-001 | AC-01 | `POST /wp-json/wc/store/v1/cart/add-item` | Use Case (happy path) | Guest + `Nonce`, `Cart-Token`, `Content-Type: application/json` | `{"id":2869,"quantity":1}` | 1) `GET /cart` lấy `Nonce` + `Cart-Token` 2) `POST /add-item` với body trên 3) `GET /cart` | `200` `[ASSUMPTION]`; `items[]` có 1 item `id=2869`, `quantity=1`; `totals.total_price="1100"`, `currency_minor_unit=2`, `currency_symbol="$"` | `GET /cart` lại thấy đúng 1 item, tổng `"1100"`; không tạo 2 dòng | P1 |

