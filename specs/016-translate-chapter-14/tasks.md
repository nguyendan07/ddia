# Tasks: Dịch chương 14

**Input**: `specs/016-translate-chapter-14/` (plan, spec, research, data-model, quickstart)
**Tests**: không thêm test mới; dùng kiểm tra có sẵn (`check-vi.py`, `glossary-vi.py`, `make vi-check`).
**Quy ước chung cho mọi task dịch**: dịch từ `content/zh/ch14.md` vào `content/vi/ch14.md`, đối chiếu `content/en/ch14.md` (en thắng khi lệch); dạng `*thuật ngữ* (*english term*)` ở lần đầu trong trang; giữ nguyên ID/anchor/URL/footnote/tên riêng; front matter chỉ đổi `title` (đã là "Làm điều đúng đắn", khớp `data/home/vi.yaml`). Các cặp `*术语*（*en*）` → ngoặc ASCII. Số dòng theo `content/zh/ch14.md`.

## Phase 1: Setup

- [X] T001 Chạy `python3 bin/check-vi.py ch14` và `python3 bin/glossary-vi.py check` để ghi lại trạng thái xuất phát (0 fig, 0 xref, 0 eg, 0 tbl, 0 khối mã, 50 footnote, 3 mục `##`) của `content/vi/ch14.md`

## Phase 2: Foundational

- [X] T002 Chuẩn bị term: liệt kê các cặp `*术语*（*en*）` trong `content/zh/ch14.md`, đối chiếu `data/glossary/vi.toml`; thêm mục còn thiếu (vd. predictive analytics, bias, discrimination, surveillance, consent, feedback loop, data protection) theo `specs/002-glossary-en-vi/contracts/glossary-file.md` (một bản dịch/term; tên sản phẩm/viết tắt thì `keep = true`)

## Phase 3: User Story 1+2 — Trang đọc được bằng tiếng Việt, thuật ngữ đúng dạng (P1) 🎯 MVP

**Goal**: toàn bộ văn bản là tiếng Việt, thuật ngữ lần đầu ghi `*vi* (*en*)`.
**Independent Test**: `grep -nP '[\x{4e00}-\x{9fff}]' content/vi/ch14.md` rỗng; `python3 bin/glossary-vi.py check` thoát 0.

Các task cùng sửa một file nên làm tuần tự; chạy `python3 bin/check-vi.py ch14` sau mỗi task để bắt lệch sớm.

- [X] T003 [US1] Dịch phần mở đầu chương, gồm trích dẫn đề từ, trong `content/vi/ch14.md` (dòng 1–28)
- [X] T004 [US1] Dịch `id369` (Phân tích dự đoán) gồm `id370`, `id371`, `id372` (dòng 29–70)
- [X] T005 [US2] Dịch `id373` (Quyền riêng tư và theo dõi) phần đầu: `id374`, `id375`, `id457` (dòng 71–132)
- [X] T006 [US2] Dịch phần còn lại của `id373`: `id376`, `id377`, `sec_future_legislation` (dòng 133–176)
- [X] T007 [US2] Dịch `id594` (Tóm tắt) (dòng 177–210)
- [X] T008 [US2] Dịch `##### 脚注` và `### 参考文献 {#references}` (giữ nguyên số, URL, `[^N]`) (dòng 211–264)
- [X] T009 [US2] Chạy `python3 bin/glossary-vi.py check`; sửa mọi `mismatch`/`show-en`, thêm term thiếu vào `data/glossary/vi.toml`

**Checkpoint**: không còn chữ Hán, thuật ngữ khớp bảng.

## Phase 4: User Story 3 — Cấu trúc 1:1 và qua kiểm tra tự động (P2)

**Goal**: không chênh lệch cấu trúc, build và link sạch.
**Independent Test**: `python3 bin/check-vi.py ch14` và `make vi-check` thoát 0.

- [X] T010 [US3] Chạy `python3 bin/check-vi.py ch14`; sửa chênh lệch heading/anchor/URL/footnote trong `content/vi/ch14.md`
- [X] T011 [US3] Chạy `make vi-check`; sửa lỗi build/link phát sinh (front matter YAML không có `: ` trần, base path `/ddia/`)

## Phase 5: Polish & xuất bản

- [X] T012 Đọc lại `content/vi/ch14.md` đối chiếu bản en: sửa chỗ lệch nghĩa (en thắng), văn phong tự nhiên; ghi chú người dịch (nếu có) đánh dấu "Ghi chú người dịch"; các lần sau của thuật ngữ chỉ dùng tiếng Việt (trừ `show_en`) (FR-002, FR-007)
- [X] T013 Lấy mẫu 10 thuật ngữ trong `ch14` và xác nhận có term tiếng Anh ngay tại chỗ; bấm thử footnote qua `make vi-dev` (SC-005)
- [X] T014 Xóa `draft: true` và `book_status: draft` khỏi front matter `content/vi/ch14.md`; chạy lại `make vi-check` và `make vi-build`, xác nhận `public/ch14/` tồn tại

## Dependencies

T001 → T002 → T003 … T009 → T010 → T011 → T012 → T014. T013 có thể chạy cùng T012. Không có task song song trong phần dịch vì cùng sửa một file.

## Implementation Strategy

MVP = đến hết T009 (trang đọc được, thuật ngữ đúng); T010–T014 là cổng kiểm chứng và xuất bản. Commit sau T004, sau T006, sau T009 và sau T014.
