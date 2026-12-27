# Module: Blog — `/blog/` và bài viết

> Mục lục: [AGENTS.md](../AGENTS.md) · [README](./README.md) · Liên quan: [home](./home.md) · [search](./search.md)

## 1. Danh sách bài viết — `/blog/`

| Thông tin | Giá trị |
| --- | --- |
| H1 / tiêu đề trang | `Blog` |
| Số bài | 7 (hiển thị hết, **không phân trang**) |
| Sidebar | Không có |
| Mỗi bài | Ngày `December 26, 2026` + tiêu đề + excerpt |

| # | Slug bài viết |
| --- | --- |
| 1 | `istqb-la-gi-lo-trinh-chung-chi-cho-tester` |
| 2 | `ky-thuat-thiet-ke-test-case-kinh-dien` |
| 3 | `api-testing-la-gi-checklist-tu-a-den-z` |
| 4 | `playwright-cho-qa-viet-test-dau-tien` |
| 5 | `smoke-sanity-regression-test-khac-nhau` |
| 6 | `cach-viet-bug-report-chuan` |
| 7 | `bdd-la-gi-viet-test-case-bang-gherkin` |

## 2. Trang bài viết — `/{post-slug}/`

| Thành phần | Giá trị |
| --- | --- |
| Meta | Ngày `December 26, 2026`, tác giả `ecom_admin` |
| Nội dung | Heading H2/H3, vd `ISTQB là gì?`, `Vì sao nên thi ISTQB?`, `Cấu trúc đề thi Foundation` |
| Tags | `certification`, `ISTQB`, `manual-testing` |
| Điều hướng | `Post navigation` → `Next: 7 kỹ thuật thiết kế test case kinh điển mọi Tester phải biết` |
| Share / related posts | Không có |

## 3. Bình luận

`Leave a Reply` + `Your email address will not be published. Required fields are marked *`; field `Comment *`, `Name *`, `Email *`, `Website`; checkbox `Save my name, email, and website in this browser for the next time I comment.`; nút `Post Comment`.

## 4. Tag archive

`/tag/istqb/` → H1 `ISTQB`, chỉ 1 bài (`ISTQB là gì? Lộ trình chứng chỉ cho Tester mới bắt đầu`).

## 5. Điểm cần test

- [ ] `/blog/` đủ 7 bài, đúng tiêu đề + excerpt + ngày.
- [ ] Bấm từng bài → mở đúng slug, tiêu đề/tác giả/tags đúng.
- [ ] `Post navigation` next/prev chạy đúng, không có link 404.
- [ ] Gửi comment thiếu `Comment`/`Name`/`Email` → báo lỗi; gửi đủ → vào trạng thái chờ duyệt.
- [ ] Tag `istqb` lọc đúng 1 bài; tag không tồn tại → 404 (chưa xác minh).

## 6. Ghi chú / rủi ro

- Cả 7 bài cùng ngày `December 26, 2026` → sort theo `date` gần như không phân biệt.
- Blog không có sidebar/search riêng → khách phải dùng ô search ở header (chỉ tìm sản phẩm, xem [search.md](./search.md)).
