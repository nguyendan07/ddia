# Quickstart: kiểm chứng

Điều kiện: Python 3.12+, Hugo 0.170.1, Go (như `make vi-check`).

1. **Cấu trúc**: `python3 bin/check-vi.py part-iii ch11` → thoát 0.
2. **Thuật ngữ**: `python3 bin/glossary-vi.py check` → thoát 0, không cảnh báo `mismatch`/`show-en` cho hai trang.
3. **Không còn chữ Hán**: `grep -nP '[\x{4e00}-\x{9fff}]' content/vi/part-iii.md content/vi/ch11.md` → không dòng nào (ngoài URL/tên riêng).
4. **Xem thử + font**: `make vi-dev` → đọc `/part-iii/` và `/ch11/`; bấm thử xref hình và footnote; heading là Fraunces, menu/logo/footer/nội dung/bảng là Geist (DevTools → Computed → Rendered Fonts).
5. **Cổng cuối**: bỏ `draft`/`book_status` ở hai trang, chạy `make vi-check` → OK; `make vi-build` → `public/part-iii/` và `public/ch11/` tồn tại.
