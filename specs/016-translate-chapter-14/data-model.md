# Data Model: Dịch chương 14

- **Trang** (`content/vi/ch14.md`): front matter (`title` đã khớp; `translationKey`, `weight`, `book_*` giữ), cờ `draft`/`book_status`, thân Markdown có anchor và footnote (không có `fig`, `xref`, `eg`, `tbl`, khối mã).
  - Bất biến: số heading, footnote bằng zh; ID và URL không đổi.
  - Chuyển trạng thái: `draft` → `published` khi `check-vi.py` và `glossary-vi.py check` sạch.
- **Mục thuật ngữ** (`data/glossary/vi.toml`): như feature 003 — `en`, `vi`, `keep`, `show_en`, `ctx`, `note`, `status`; một `en` một bản dịch; cặp ở lần đầu trong trang phải khớp.
