# Tasks: Dịch chương 13

**Input**: `specs/015-translate-chapter-13/` (plan, spec, research, data-model, quickstart)
**Tests**: không thêm test mới; dùng kiểm tra có sẵn (`check-vi.py`, `glossary-vi.py`, `make vi-check`).
**Quy ước chung cho mọi task dịch**: dịch từ `content/zh/ch13.md` vào `content/vi/ch13.md`, đối chiếu `content/en/ch13.md` (en thắng khi lệch); dạng `*thuật ngữ* (*english term*)` ở lần đầu trong trang; giữ nguyên ID/anchor/shortcode (`fig`, `xref`)/URL/footnote/tên riêng; khối mã giữ nguyên, chỉ dịch `caption` và comment; front matter chỉ đổi `title` (đã là "Triết lý của hệ thống xử lý luồng", khớp `data/home/vi.yaml`). Các cặp `*术语*（*en*）` → ngoặc ASCII. Số dòng theo `content/zh/ch13.md`.

## Phase 1: Setup

- [X] T001 Chạy `python3 bin/check-vi.py ch13` và `python3 bin/glossary-vi.py check` để ghi lại trạng thái xuất phát (2 fig, 15 xref, 0 eg, 0 tbl, 59 footnote, 2 khối mã, 4 mục `##`) của `content/vi/ch13.md`

## Phase 2: Foundational

- [X] T002 Chuẩn bị term: liệt kê các cặp `*术语*（*en*）` trong `content/zh/ch13.md`, đối chiếu `data/glossary/vi.toml`; thêm mục còn thiếu (vd. data integration, derived data, unbundling, dataflow, end-to-end argument, exactly-once, idempotence, timeliness, integrity, auditability) theo `specs/002-glossary-en-vi/contracts/glossary-file.md` (một bản dịch/term; tên sản phẩm/viết tắt thì `keep = true`)

## Phase 3: User Story 1+2 — Trang đọc được bằng tiếng Việt, thuật ngữ đúng dạng (P1) 🎯 MVP

**Goal**: toàn bộ văn bản là tiếng Việt, thuật ngữ lần đầu ghi `*vi* (*en*)`.
**Independent Test**: `grep -nP '[\x{4e00}-\x{9fff}]' content/vi/ch13.md` rỗng; `python3 bin/glossary-vi.py check` thoát 0.

Các task cùng sửa một file nên làm tuần tự; chạy `python3 bin/check-vi.py ch13` sau mỗi task để bắt lệch sớm.

- [X] T003 [US1] Dịch phần mở đầu chương trong `content/vi/ch13.md` (dòng 1–24)
- [X] T004 [US1] Dịch `sec_future_integration` gồm `id442` và `sec_future_batch_streaming` (dòng 25–146)
- [X] T005 [US2] Dịch `sec_future_unbundling`: `id447` và `sec_future_dataflow` (dòng 147–307)
- [X] T006 [US2] Dịch `sec_future_observing` (dòng 308–392)
- [X] T007 [US2] Dịch `sec_future_correctness` đến hết `sec_future_end_to_end` (dòng 393–502)
- [X] T008 [US2] Dịch `sec_future_constraints` và `sec_future_integrity` (dòng 503–650)
- [X] T009 [US2] Dịch `sec_future_verification` và `id367` (tóm tắt) (dòng 651–728)
- [X] T010 [US2] Dịch `### 参考文献` (giữ nguyên số, URL, `[^N]`) (dòng 729–789)
- [X] T011 [US2] Chạy `python3 bin/glossary-vi.py check`; sửa mọi `mismatch`/`show-en`, thêm term thiếu vào `data/glossary/vi.toml`

**Checkpoint**: không còn chữ Hán, thuật ngữ khớp bảng.

## Phase 4: User Story 3 — Cấu trúc 1:1 và qua kiểm tra tự động (P2)

**Goal**: không chênh lệch cấu trúc, build và link sạch.
**Independent Test**: `python3 bin/check-vi.py ch13` và `make vi-check` thoát 0.

- [X] T012 [US3] Chạy `python3 bin/check-vi.py ch13`; sửa chênh lệch heading/fig/xref/anchor/URL/footnote trong `content/vi/ch13.md`
- [X] T013 [US3] Chạy `make vi-check`; sửa lỗi build/link phát sinh (front matter YAML không có `: ` trần, base path `/ddia/`)

## Phase 5: Polish & xuất bản

- [X] T014 Đọc lại `content/vi/ch13.md` đối chiếu bản en: sửa chỗ lệch nghĩa (en thắng), văn phong tự nhiên; ghi chú người dịch (nếu có) đánh dấu "Ghi chú người dịch"; các lần sau của thuật ngữ chỉ dùng tiếng Việt (trừ `show_en`) (FR-002, FR-007)
- [X] T015 Lấy mẫu 10 thuật ngữ trong `ch13` và xác nhận có term tiếng Anh ngay tại chỗ; bấm thử xref hình và footnote qua `make vi-dev` (SC-005)
- [X] T016 Xóa `draft: true` và `book_status: draft` khỏi front matter `content/vi/ch13.md`; chạy lại `make vi-check` và `make vi-build`, xác nhận `public/ch13/` tồn tại

## Dependencies

T001 → T002 → T003 … T011 → T012 → T013 → T014 → T016. T015 có thể chạy cùng T014. Không có task song song trong phần dịch vì cùng sửa một file.

## Implementation Strategy

MVP = đến hết T011 (trang đọc được, thuật ngữ đúng); T012–T016 là cổng kiểm chứng và xuất bản. Commit sau T004, sau T007, sau T011 và sau T016.
