# Checklist test case UI (theo màn hình / thành phần)

> Dùng để **sinh kỹ thuật & dữ liệu** (§2 SKILL.md) và **self-check**. Không phải checklist bắt buộc 100% — chỉ lấy mục có cơ sở từ AC/PRD hoặc từ `docs/*.md`.

## 1. Hiển thị nội dung

- [ ] Đúng text/nhãn/tiêu đề; đúng định dạng tiền tệ (`$11.00`), ngày, số lượng.
- [ ] Ảnh: có `alt`, ảnh lỗi → placeholder, không vỡ layout.
- [ ] Trạng thái `empty`: có thông điệp + CTA (vd `Your cart is currently empty!` + `Browse store`).
- [ ] Trạng thái `loading`: skeleton/spinner/class `is-loading`; nội dung không nhảy (CLS).
- [ ] Trạng thái `error`: thông báo lỗi rõ ràng, có cách thử lại.
- [ ] Text dài / tiếng Việt có dấu / emoji / xuống dòng → không tràn, không cắt cụt.
- [ ] Số lượng item, thứ tự sắp xếp, phân trang khớp AC (`Showing all 10 results`).

## 2. Form & validation (UI)

- [ ] Field bắt buộc: dấu `*`, `Required`, lỗi inline ngay tại field.
- [ ] BVA: độ dài min/max (min−1, min, max, max+1), số ký tự còn lại nếu có đếm.
- [ ] Trim khoảng trắng đầu/cuối, chỉ nhập khoảng trắng.
- [ ] Định dạng: email, số điện thoại, số (`min=1`, `step=1`, `inputmode="numeric"`).
- [ ] Error message hiển thị đúng vị trí, đúng ngôn ngữ, có `aria-describedby`/error id.
- [ ] Nút submit: chỉ enabled khi hợp lệ (nếu AC yêu cầu); khi đang gửi → disable + spinner (chặn double-submit).
- [ ] Sửa field sau khi lỗi → lỗi biến mất/cập nhật đúng lúc (validate on blur/submit theo spec).
- [ ] Reset form, điền lại, autofill, `Enter` để submit.
- [ ] Dirty form: rời trang/navigation back → cảnh báo unsaved (nếu spec nêu).

## 3. Navigation & URL

- [ ] Link đúng đích, link nội bộ mở cùng tab, external/mở tab mới có `rel`.
- [ ] Back/Forward sau khi đổi state (sort, filter, tab, bước checkout) → URL + UI khớp.
- [ ] Deep link & refresh (F5) giữ đúng state server trả về (vd giỏ hàng theo session cookie).
- [ ] Query parameter đúng (`?orderby=price`), không sinh URL rác.
- [ ] 404/route không tồn tại; route cần login → về form đăng nhập + quay lại trang cũ sau khi login.
- [ ] Breadcrumb/điều hướng cấp trên đúng; sửa lỗi trùng lặp điều hướng nếu thấy.

## 4. Modal / Drawer / Toast / Notification

- [ ] Mở/đóng bằng nút, `ESC`, click ra ngoài (theo spec), nút X.
- [ ] Focus trap trong modal; đóng modal → focus trở về control mở nó.
- [ ] Scroll lock nền; z-index không che header/toast.
- [ ] Toast/alert: nội dung, vị trí, thời gian tự ẩn, không đè nhau khi bắn liên tiếp, `role="status"`/`aria-live`.
- [ ] Không mất dữ liệu form khi đóng/mở lại modal.

## 5. Thành phần động & block JS

- [ ] Block render bằng JS (Cart/Checkout Block): chờ hết `is-loading` mới assert nội dung.
- [ ] Số đếm trên header (`span.count-number`) khớp số item sau mỗi thao tác.
- [ ] Nút AJAX (`add_to_cart_button`): đổi class `loading` → `added`, URL không đổi.
- [ ] Control bị disable khi đang xử lý → không bấm lặp tạo bản ghi trùng.
- [ ] Khi JS lỗi/chặn: trang vẫn có fallback (`href="?add-to-cart=…"`) hoặc thông báo thay vì "trống" gây hiểu nhầm.

## 6. Responsive & cross-browser

- [ ] Breakpoint: mobile (≤ 480), tablet (≤ 768/1024), desktop; không xuất hiện scroll ngang.
- [ ] Lưới sản phẩm đổi cột đúng (`columns-4` → 3 → 1); text không bị cắt, nút không bị che.
- [ ] Bàn phím ảo (mobile) không che input/nút submit; xoay ngang vẫn dùng được.
- [ ] Zoom 200%: nội dung vẫn đọc được, không mất chức năng.
- [ ] Chrome/Edge/Firefox/Safari: form, select, date picker, modal, sticky header.
- [ ] iOS Safari / Android Chrome: input type (`inputmode="numeric"`), cuộn trong modal.

## 7. Accessibility cơ bản (chỉ khi có cơ sở)

- [ ] Tab order theo thứ tự đọc; `focus-visible` thấy rõ; không có bẫy focus ngoài modal.
- [ ] Mọi control có label liên kết (`for`/`id`) hoặc `aria-label`.
- [ ] Ảnh có `alt`; ảnh trang trí `alt=""`.
- [ ] Text đọc được bởi screen reader cho giá sale (`Original price was: …` / `Current price is: …`).
- [ ] Không dùng **màu** là tín hiệu duy nhất cho lỗi/disabled; contrast text ≥ 4.5:1.
- [ ] Thông báo lỗi/toast được thông báo (`aria-live`, `role="alert"`), không chỉ đổi màu viền.

## 8. Error Guessing mức UI

- [ ] XSS payload (`<script>`, `"><img onerror=…>`) → hiển thị nguyên văn hoặc bị chặn, **không** thực thi.
- [ ] Chuỗi đặc biệt: `'` `"` `\`, `%`, `&`, emoji, ký tự CJK, RTL → không lỗi layout/không lỗi 500 hiển thị ra UI.
- [ ] Text rất dài (200+ ký tự) và khoảng trắng liên tiếp → cắt `…` hoặc wrap, không phá lưới.
- [ ] Double-click / spam click trên submit, add-to-cart, xoá → chỉ 1 kết quả.
- [ ] Mất mạng / chậm mạng giữa chừng → có thông báo lỗi, không treo ở trạng thái loading.
- [ ] Refresh (F5) hoặc Back giữa luồng → không tạo bản ghi trùng, không mất dữ liệu đã nhập (theo spec).
- [ ] Dữ liệu rỗng/0 (giỏ trống, chưa có review, chưa có bài blog) → trạng thái empty đúng thông điệp.
- [ ] Truy cập URL khi không đủ quyền → không lộ nội dung/dữ liệu của role khác.

## 9. Bảng chọn nhanh kỹ thuật

| Tình huống AC | Kỹ thuật nên dùng |
| --- | --- |
| "Nhập email hợp lệ", "chọn file" | EP + BVA + Error Guessing |
| "Nút X disable khi …" | Decision Table |
| "Sau khi lưu hiện thông báo …" | State Transition |
| "Người dùng đi từ A → B → C" | Use Case / Scenario |
| "Không vỡ layout trên mobile" | Cross-browser/Responsive (BVA theo breakpoint) |
