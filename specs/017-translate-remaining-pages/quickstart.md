# Quickstart: kiểm chứng

Điều kiện: Python 3.12+, Hugo 0.170.1, Go (như `make vi-check`).

1. **Cấu trúc**: `python3 bin/check-vi.py colophon glossary contrib indexes` → thoát 0.
2. **Thuật ngữ**: `python3 bin/glossary-vi.py check --release` → thoát 0, không `mismatch`/`show-en`/`todo` bị chặn.
3. **Không còn chữ Hán**: `grep -lP '[\x{4e00}-\x{9fff}]' content/vi/{colophon,glossary,contrib,indexes}.md` → không file nào (ngoài tên riêng/URL; nếu có thì kiểm từng dòng).
4. **Không còn trang nháp**: `grep -l '^draft: true' content/vi/*.md` → rỗng.
5. **Xem thử**: `make vi-dev` → đọc `/glossary/`, `/indexes/`, `/colophon/`, `/contrib/`, `/terms/`; bấm thử 10 link trong `indexes` (SC-005).
6. **Cổng cuối**: `make vi-check` và `make vi-release-check` → OK; `make vi-build` → `public/{glossary,indexes,colophon,contrib,terms}/index.html` tồn tại.
