# Research: Dịch các mục còn lại

Kế thừa quyết định của [003](../003-translate-chapter-1/research.md) và [016](../016-translate-chapter-14/research.md) (quy ước thuật ngữ, ngoặc full-width → ASCII, dịch tại chỗ không dùng `bin/translate.py`, thêm term thiếu vào bảng trước, bỏ cờ nháp ở cuối). Bổ sung:

- **`indexes` — nguồn dịch** — Decision: dịch từ zh, đối chiếu `content/en/indexes.md`. Bản zh là bản dịch của chỉ mục tiếng Anh (cùng 27 nhóm chữ cái, lệch 3 dòng trên ~3540). Rationale: en cho biết term gốc của mỗi mục nên chọn đúng bản dịch trong bảng thuật ngữ. Alternatives: dựng lại chỉ mục từ chương vi — loại, vì vi phạm 1:1 và tốn công.
- **`indexes` — nhãn mục** — Decision: nhãn mục là bản Việt theo `data/glossary/vi.toml`; term `show_en` ghi kèm tiếng Anh trong ngoặc; không áp dụng quy tắc "lần đầu" cho từng dòng chỉ mục. Rationale: chỉ mục là bảng tra, lặp `*vi* (*en*)` ở 3000+ dòng làm nhiễu và `check` chỉ xét cặp ở lần đầu mỗi trang. Alternatives: kèm tiếng Anh mọi dòng — loại.
- **`indexes` — nhãn link** — Decision: nhãn link tới mục chương lấy đúng tiêu đề mục trong `content/vi/chN.md` (dò theo anchor `{#id}`), đích link giữ nguyên. Rationale: người đọc thấy cùng tên mục ở chương; 456 đích duy nhất nên dịch một lần dùng lại. Alternatives: dịch từng link độc lập — loại, dễ lệch.
- **`indexes` — thứ tự** — Decision: giữ thứ tự và nhóm chữ cái của zh, không sắp lại. Rationale: nhóm chữ cái theo term tiếng Anh nên vẫn đúng; sắp lại theo bảng chữ cái Việt phá 1:1.
- **`glossary`** — Decision: mỗi mục `### vi (english)` giữ term Anh ở tiêu đề; định nghĩa dịch tự nhiên; tham chiếu chéo `另见 *term*` → "Xem thêm *term*", giữ term Anh in nghiêng. Cặp phải khớp bảng; 61 mục khớp `content/en/glossary.md` (cổng `--release` đã kiểm).
- **`contrib`, `colophon`** — Decision: dịch phần văn bản, giữ tên người, tài khoản, URL (838 URL ở `contrib`); không thêm tên người dịch tiếng Việt. Tên khoa học (*Sus scrofa cristatus*) và ảnh ngoài giữ nguyên. Rationale: ghi công upstream (FR-007).
- **`terms`** — Decision: chỉ bỏ `draft` và `book_status` sau khi `glossary-vi.py check --release` qua (hiện đã qua). Không có zh để đối chiếu.
- **Tên riêng, viết tắt, tên sản phẩm** — Decision: giữ nguyên.

Không còn NEEDS CLARIFICATION.
