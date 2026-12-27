---
name: test-case-writer-router
description: Điểm vào chung cho mọi yêu cầu viết/review test case. Đọc file này TRƯỚC, sau đó chọn đúng skill con — `ui-test-case-writer` (giao diện, luồng người dùng, responsive/a11y) hoặc `api-test-case-writer` (REST/GraphQL/webhook, contract, auth/RBAC, status & error code, idempotency, rate limit).
---

# Test Case Writer — Router

Đọc file này trước khi viết test case, rồi mở **đúng 1 skill con** (mỗi skill con có `SKILL.md` + `references/` + `assets/`).

| Yêu cầu của user | Skill dùng | File cần đọc |
| --- | --- | --- |
| Hiển thị, click, form/validation trên UI, modal, tab, sort/filter, empty/loading/error state, responsive, accessibility, hành trình E2E trên trình duyệt | `ui-test-case-writer` | `.agent/skills/ui-test-case-writer/SKILL.md` |
| Endpoint REST/GraphQL/webhook, schema request/response, auth (nonce/cookie/JWT/RBAC), status & error code, DB/side-effect, idempotency, race condition, pagination, rate limit | `api-test-case-writer` | `.agent/skills/api-test-case-writer/SKILL.md` |

## Cách chọn khi yêu cầu trộn cả hai
- Tách theo bề mặt kiểm chứng: assert trên **giao diện** → UI skill; assert trên **request/response/DB** → API skill.
- Sinh 2 phần riêng (UI trước hoặc API trước), mỗi phần chạy đủ RTM → bảng TC → phân loại → Open Questions của skill đó; không trộn 2 cột mẫu vào 1 bảng.
- Không suy diễn chéo: UI skill không assert contract API, API skill không assert hiển thị.

## Dùng chung cho cả 2 skill
- Tuân thủ `AGENTS.md` (môi trường PROD/DEV, đường dẫn, quy ước không commit credential).
- Chuẩn ISTQB: RTM **trước**, tối đa 15–20 AC hoặc 50 TC / lượt, 1 Positive + 1 Negative hoặc Boundary / AC, mọi giả định gắn `[ASSUMPTION]` + nêu ở Open Questions.
- Nguồn dữ liệu: `docs/*.md`, `AGENTS.md`, môi trường DEV; không bịa field/status/message/selector/ID.
- Test case đã sinh lưu ở `test-cases/`.
