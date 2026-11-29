# Data Model: Dịch chương 13

- **Trang** (`content/vi/ch13.md`): front matter (`title` đã khớp; `translationKey`, `weight`, `book_*` giữ), cờ `draft`/`book_status`, thân Markdown có shortcode `fig`/`xref`, anchor, footnote, hai khối mã (không có `eg`, `tbl`).
  - Bất biến: số heading, `fig`, `xref`, footnote bằng zh; ID và URL không đổi.
  - Chuyển trạng thái: `draft` → `published` khi `check-vi.py` và `glossary-vi.py check` sạch.
- **Mục thuật ngữ** (`data/glossary/vi.toml`): như feature 003 — `en`, `vi`, `keep`, `show_en`, `ctx`, `note`, `status`; một `en` một bản dịch; cặp ở lần đầu trong trang phải khớp.
