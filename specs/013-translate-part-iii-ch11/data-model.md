# Data Model: Dịch Phần III và chương 11

- **Trang** (`content/vi/part-iii.md`, `content/vi/ch11.md`): front matter (`title` đã khớp; `translationKey`, `weight`, `book_*` giữ), cờ `draft`/`book_status`, thân Markdown. `ch11` có shortcode `fig`/`xref`, anchor, footnote, khối mã (không có `eg`, `tbl`); `part-iii` chỉ có heading-link tới chương.
  - Bất biến: số heading, `fig`, `xref`, footnote bằng zh; ID và URL không đổi.
  - Chuyển trạng thái: `draft` → `published` khi `check-vi.py` và `glossary-vi.py check` sạch.
- **Mục thuật ngữ** (`data/glossary/vi.toml`): như feature 003 — `en`, `vi`, `keep`, `show_en`, `ctx`, `note`, `status`; một `en` một bản dịch; cặp ở lần đầu trong trang phải khớp.
- **Quy tắc font** (`assets/css/project/vi-fonts.css`): không đổi trong feature này.
