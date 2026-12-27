# Ma trận status code & checklist API

> Dùng để **sinh kỹ thuật & dữ liệu** (§2 SKILL.md) và **self-check**. Đây là kiến thức HTTP chung (RFC 9110) + thực hành REST/GraphQL phổ biến — **không phải** khẳng định về hệ thống cụ thể. Status/error code thật phải lấy từ OpenAPI/sequence diagram/AC hoặc `docs/*.md`; nếu spec không nêu → `[ASSUMPTION]`.

## 1. Ma trận status code

| Nhóm | Code | Khi nào mong đợi | Ghi chú assert |
| --- | --- | --- | --- |
| Thành công | `200 OK` | `GET`, `PUT`/`PATCH` có body trả về, action `POST` trả kết quả (vd `cart/add-item` trả object `cart`) | Assert schema + field chính, không assert toàn bộ body dài |
| Thành công | `201 Created` | `POST` tạo bản ghi mới (đơn hàng, sản phẩm, coupon) | Kèm `Location` (nếu spec nêu) + `GET` lại xác nhận tồn tại |
| Thành công | `202 Accepted` | Xử lý bất đồng bộ (job/queue, webhook gửi đi) | Chỉ assert đã nhận job; kiểm chứng kết quả ở bước sau/DB |
| Thành công | `204 No Content` | `DELETE` hoặc update không cần body | Body **rỗng** (không phải `"null"`/`"{}"` nếu spec không nêu) |
| Chuyển hướng | `301`/`302`/`307`/`308` | Redirect HTTPS, đổi domain, đổi đường dẫn cũ | Assert `Location`; **không** tự follow redirect khi test |
| Client | `400 Bad Request` | JSON malformed, sai kiểu field, query sai định dạng | Assert error body + `code`; phân biệt với `422` |
| Client | `401 Unauthorized` | Thiếu credential, token hết hạn/sai chữ ký, sai API key | Thường kèm `WWW-Authenticate` (nếu nêu) |
| Client | `403 Forbidden` | Đã xác thực nhưng không đủ quyền; thiếu `Nonce`/nonce hết hạn; CSRF invalid | **Không** lộ lý do chi tiết gây dò quét |
| Client | `404 Not Found` | ID/slug không tồn tại, route không tồn tại, **hoặc** resource tồn tại nhưng user không được biết → chống enumeration | Ghi rõ trong AC: `403` hay `404` (không tự chốt) |
| Client | `405 Method Not Allowed` | Gọi sai method (vd `GET` endpoint chỉ `POST`) | Kèm `Allow` (nếu spec nêu) |
| Client | `409 Conflict` | Trùng dữ liệu (SKU/email/coupon đã tồn tại), xung đột state/phiên bản, giỏ bị sửa nơi khác | Assert state **không** đổi |
| Client | `410 Gone` | Resource hết hạn (order-pay link, checkout session) | Phân biệt với `404` |
| Client | `412`/`428` | Thiếu/không khớp điều kiện versioning (`If-Match`, `If-Unmodified-Since`, preconditions) | Assert không có ghi dữ liệu |
| Client | `415 Unsupported Media Type` | `Content-Type` không phải JSON/form như spec | Body lỗi theo spec |
| Client | `422 Unprocessable Entity` | JSON hợp lệ nhưng vi phạm nghiệp vụ/validation (số lượng `0`/âm, email sai, coupon hết hạn) | Thường có `errors[]` theo field; cần spec mới assert cấu trúc |
| Client | `429 Too Many Requests` | Vượt rate limit/quota | Assert `Retry-After` (nếu nêu); chờ xong request lại thành công |
| Server | `500`/`502`/`503`/`504` | Lỗi hệ thống | **Bug** nếu spec không dự kiến; phải assert không lộ stack trace/SQL |
| GraphQL | `200` + `errors[]` | Request lỗi nghiệp vụ/validation thường **vẫn** `200` với `errors[]` | Assert `errors[].extensions.code`; không assert `4xx` nếu spec dùng `200` |

## 2. Error body — kiểm tra tối thiểu

- [ ] Có `code` ổn định (string, máy đọc được) + `message` cho người đọc + `data.status`/`data.params` (nếu spec nêu; vd Store API WooCommerce dạng `{code, message, data:{status}}` là `[ASSUMPTION]` khi spec không nêu).
- [ ] **Không** chứa: stack trace, câu SQL, đường dẫn file hệ thống, tên bảng, secret/token, IP nội bộ.
- [ ] Cùng một lỗi → cùng `code` ở mọi lần gọi (nhất quán để client xử lý).
- [ ] `message` không rò rỉ thông tin tài khoản: "email không tồn tại" vs "sai mật khẩu" → theo spec bảo mật.
- [ ] Lỗi validation nhiều field → liệt kê đủ field vi phạm hoặc dừng ở field đầu (theo spec).
- [ ] HTTP status khớp lỗi: không trả `200` kèm `success:false` nếu spec yêu cầu `4xx`.

## 3. Decision Table mẫu — auth × role × state

Bảng gốc để **sinh tổ hợp** (điền lại theo AC; không tự bịa role).

| # | Credential | Role | Quan hệ với resource | Điều kiện nghiệp vụ | Expected |
| --- | --- | --- | --- | --- | --- |
| 1 | Có, hợp lệ | owner | sở hữu | hợp lệ | `200`/`201` + side-effect |
| 2 | Có, hợp lệ | owner | sở hữu | vi phạm (vd quantity `0`) | `400`/`422` + state không đổi |
| 3 | Có, hợp lệ | role khác | không sở hữu | hợp lệ | `403` (hoặc `404` theo spec) |
| 4 | Có, hợp lệ | admin/staff | bất kỳ | hợp lệ | `200` + ghi audit log (nếu spec) |
| 5 | Thiếu | guest | — | — | `401` |
| 6 | Có, hết hạn/sai chữ ký | — | — | — | `401` + không có side-effect |
| 7 | Có, thiếu nonce/CSRF | — | — | — | `403` (repo này: `POST` Store API thiếu `Nonce`) |
| 8 | Có, token của user khác/môi trường khác | — | — | — | `401`/`403` |

Nguyên tắc: chỉ dùng **các cột thật có trong AC** (không thêm role bịa), mỗi tổ hợp 1 TC hoặc gộp nhóm nếu tương đương.

## 4. BVA cho pagination / filter / sort / search

| Tham số | Điểm biên cần thử (theo spec, không tự đặt mặc định) |
| --- | --- |
| `per_page`/`limit` | `min−1` (nếu cho phép), `min`, mặc định, `max`, `max+1`, `0`, âm, `abc`, `1.5`, rỗng |
| `page`/`offset` | `page=1`, `page=last`, `page=last+1` (items rỗng, **không** `500`), `page=0`, âm, rất lớn |
| `cursor` | cursor hợp lệ, cursor cắt cụt/sai (→ `400`/`404`), cursor hết hạn |
| `sort`/`order` | Giá trị hợp lệ (`orderby=price`), giá trị lạ (mặc định im lặng hay `400`?), kết hợp sort + filter |
| `search` | Rỗng, 1 ký tự, ký tự đặc biệt (`%`, `_`, `'`, `<script>`, emoji), rất dài (BVA length), không khớp (mảng rỗng `[]`, không `404`) |
| `category`/filter | ID hợp lệ, ID không tồn tại, nhiều giá trị, `include`/`exclude` xung đột |
| Tổng số | `total`/`X-WP-Total` khớp số item thật; đổi `per_page` không làm sai `total`; dữ liệu đổi giữa 2 trang (item trùng/sót) → ghi ở Gap |

## 5. Validation payload & header

- [ ] Body rỗng (`{}`), body `null`, JSON malformed (thiếu `}`, dấu phẩy thừa), body là mảng thay object.
- [ ] Sai `Content-Type` (`text/plain`, `application/x-www-form-urlencoded`) → `415`/`400` theo spec.
- [ ] Field `required` thiếu từng cái một; field thừa không khai báo (bị bỏ qua hay `400`?).
- [ ] Type: chuỗi số cho field số (`"1"`), `true/false` cho field số, `NaN`/`Infinity`, số cực lớn (`1e309`), số thực cho field nguyên.
- [ ] `null` khác với thiếu field (khác nhau cả về validate lẫn dữ liệu ghi).
- [ ] Chuỗi: rỗng `""`, chỉ khoảng trắng, unicode NFD/NFC tiếng Việt, emoji, ký tự điều khiển, `\u0000`.
- [ ] Timestamp: đúng ISO-8601, sai múi giờ/định dạng, quá khứ/tương lai xa, hết hạn (`exp`) → `400`/`401`.
- [ ] Giới hạn dung lượng: payload vừa `max`, `max+1` → `413`/`400` (theo spec).
- [ ] Path/query: ID `0`, âm, `abc`, ID rất lớn, ID của tenant khác, dấu `/` encode `%2F`.


## 6. Reliability — idempotency, race, partial failure

- [ ] Gửi **cùng request 2 lần** (có/không `Idempotency-Key` tuỳ spec) → chỉ 1 side-effect (1 đơn, 1 item).
- [ ] Retry sau khi **timeout** → không nhân đôi dữ liệu.
- [ ] **Concurrent**: 2 request song song update cùng resource (vd tăng số lượng giỏ) → kết quả cuối xác định, không mất update.
- [ ] **Partial failure**: multi-step (tạo đơn + trừ tồn kho + gửi email) lỗi giữa chừng → rollback hoặc nhất quán theo spec.
- [ ] Request lỗi (`4xx`/`5xx`) → **không** để lại side-effect (không tạo row, không gửi email/webhook).
- [ ] Response thành công nhưng client mất kết nối → dữ liệu vẫn nhất quán; `GET` lại xác nhận.
- [ ] Thao tác lặp trên resource đã ở trạng thái đích (`DELETE` 2 lần, `PATCH` cùng giá trị) → `200`/`204`/`404`/`409` theo spec.

## 7. Rate limit & performance (chỉ khi spec nêu)

- [ ] Vượt ngưỡng → `429`, body error chuẩn, `Retry-After` hợp lý; sau khi chờ → thành công.
- [ ] Header `X-RateLimit-Limit/Remaining/Reset` (nếu có) giảm đúng theo số request.
- [ ] Rate limit **theo ai**: IP, token, user, endpoint — test đúng chiều phân biệt (không dùng chung quota sai).
- [ ] Không chặn nhầm traffic hợp lệ (health check, static asset) nếu spec nêu.
- [ ] Ngưỡng thời gian phản hồi/timeout theo spec (ghi rõ điều kiện đo, không assert số tuyệt đối nếu môi trường không ổn định).

## 8. Webhook & GraphQL

| Webhook | Kiểm tra |
| --- | --- |
| Chữ ký | `HMAC` hợp lệ → `2xx`; sai/thiếu chữ ký → `401`/`403` (theo spec) |
| Replay | Timestamp cũ ngoài window → từ chối; gửi lại cùng event id → idempotent (không xử lý 2 lần) |
| Retry/ordering | Định dạng event id, thứ tự đến khác thứ tự gửi, retry sau lỗi `5xx` phía nhận |
| Payload | Schema event, field versioning, không có field nội bộ; receiver ack nhanh trước khi xử lý |

| GraphQL | Kiểm tra |
| --- | --- |
| Validation | Field không tồn tại → `errors[]` + `extensions.code` (`GRAPHQL_VALIDATION_FAILED` `[ASSUMPTION]` theo spec) |
| AuthZ | Query field nhạy cảm khi thiếu quyền → lỗi trong `errors[]`, `data` là `null`/thiếu field |
| Partial data | Một field lỗi → `data` có field còn lại + `errors[]` (nếu spec cho phép) |
| Abuse | Query lồng sâu, alias lặp, batching → `400`/`429` theo spec; introspection bật/tắt đúng spec |
| Input | Biến `null`/thiếu, enum sai, ID sai định dạng → lỗi validation |

## 9. Error Guessing mức API

- [ ] Malformed JSON, body cắt cụt, `Content-Length` sai, chunked rỗng.
- [ ] Injection: SQL (`' OR 1=1--`), NoSQL (`{"$gt":""}`), command (`; ls`), path traversal (`../../etc/passwd`), template (`{{7*7}}`), XSS (`<script>alert(1)</script>`) vào field text và query `search`.
- [ ] Header: thiếu `Content-Type`, `Accept: application/xml`, header rất lớn, `X-Forwarded-For` giả — chỉ test khi nằm trong scope spec.
- [ ] Auth: token `alg=none`, token của user khác, token hết hạn 1 giây, refresh token dùng thay access token, cookie session bị xoá giữa 2 request.
- [ ] IDOR: đổi `id`/`key` sang resource của user/guest khác → `403`/`404`, **không** lộ dữ liệu.
- [ ] Race: gửi 2 request song song (add-item, checkout, apply-coupon) → không tạo 2 bản ghi.
- [ ] Thứ tự: `remove-item` với `key` giỏ cũ, checkout khi giỏ trống, apply coupon hết hạn, dùng nonce cũ sau khi giỏ đổi.
- [ ] Mất mạng/timeout giữa chừng → không treo, không ghi dữ liệu dở dang.

## 10. Bảng chọn nhanh kỹ thuật

| Tình huống AC | Kỹ thuật nên dùng |
| --- | --- |
| "Trả về danh sách sản phẩm có phân trang" | EP + BVA (`per_page`/`page`/`offset`) |
| "Thiếu nonce → 403", "role X không được gọi" | Decision Table (auth × role × state) |
| "Tạo → cập nhật → xoá bản ghi" | State Transition + Use Case |
| "Số lượng phải ≥ 1", "email đúng định dạng" | BVA + EP |
| "Không tạo trùng khi retry" | Error Guessing + Idempotency |
| "Vượt quota → 429" | BVA (quota−1, quota, quota+1) + Performance/Rate-limit |
| "Webhook phải xác thực chữ ký" | Decision Table (chữ ký × timestamp × event id) + Error Guessing |

