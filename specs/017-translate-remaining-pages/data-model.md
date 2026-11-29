# Data Model: Dịch các mục còn lại

- **Trang** (`content/vi/<trang>.md`, `<trang>` ∈ `colophon`, `glossary`, `contrib`, `indexes`, `terms`): front matter (`title` đã khớp; `translationKey`, `weight`, `book_kind`, `search_exclude`, `breadcrumbs` giữ), cờ `draft`/`book_status`, thân Markdown.
  - Bất biến: số heading theo từng cấp bằng zh; ID/anchor và URL không đổi (`contrib` được phép khác URL repo).
  - Chuyển trạng thái: `draft` → `published` khi `check-vi.py` và `glossary-vi.py check --release` sạch.
- **Mục thuật ngữ** (`data/glossary/vi.toml`): như feature 003 — `en`, `vi`, `keep`, `show_en`, `ctx`, `note`, `status`; một `en` một bản dịch; cặp ở lần đầu trong trang phải khớp.
- **Mục chỉ mục** (trong `indexes`): `- nhãn, [tên mục](/chN#anchor), …`, có thể lồng một cấp bằng thụt hai khoảng trắng. Bất biến: cấp lồng và số link của mỗi mục bằng zh; `anchor` giữ nguyên; `tên mục` = tiêu đề mục tương ứng trong `content/vi/chN.md`.
- **Mục bảng thuật ngữ sách** (trong `glossary`): `### vi (english)` + định nghĩa, có thể kèm link `/chN#anchor`. Bất biến: 61 mục, đích link giữ nguyên.
