# Tasks: Dịch chương 12

**Input**: `specs/014-translate-chapter-12/` (plan, spec, research, data-model, quickstart)
**Tests**: không thêm test mới; dùng kiểm tra có sẵn (`check-vi.py`, `glossary-vi.py`, `make vi-check`).
**Quy ước chung cho mọi task dịch**: dịch từ `content/zh/ch12.md` vào `content/vi/ch12.md`, đối chiếu `content/en/ch12.md` (en thắng khi lệch); dạng `*thuật ngữ* (*english term*)` ở lần đầu trong trang; giữ nguyên ID/anchor/shortcode (`fig`, `xref`)/URL/footnote/tên riêng; khối mã giữ nguyên, chỉ dịch `caption` và comment; front matter chỉ đổi `title` (đã là "Xử lý luồng", khớp `data/home/vi.yaml`). Các cặp `*术语*（*en*）` → ngoặc ASCII. Số dòng theo `content/zh/ch12.md`.

## Phase 1: Setup

- [x] T001 Chạy `python3 bin/check-vi.py ch12` và `python3 bin/glossary-vi.py check` để ghi lại trạng thái xuất phát (8 fig, 16 xref, 0 eg, 0 tbl, 84 footnote, 1 khối mã, 4 mục `##`) của `content/vi/ch12.md`

## Phase 2: Foundational

- [x] T002 Chuẩn bị term: liệt kê các cặp `*术语*（*en*）` trong `content/zh/ch12.md`, đối chiếu `data/glossary/vi.toml`; thêm mục còn thiếu (vd. event stream, message broker, change data capture, event sourcing, log-based message broker, consumer offset, dead letter queue, windowing, stream join, exactly-once, backpressure) theo `specs/002-glossary-en-vi/contracts/glossary-file.md` (một bản dịch/term; tên sản phẩm/viết tắt thì `keep = true`)

## Phase 3: User Story 1+2 — Trang đọc được bằng tiếng Việt, thuật ngữ đúng dạng (P1) 🎯 MVP

**Goal**: toàn bộ văn bản là tiếng Việt, thuật ngữ lần đầu ghi `*vi* (*en*)`.
**Independent Test**: `grep -nP '[\x{4e00}-\x{9fff}]' content/vi/ch12.md` rỗng; `python3 bin/glossary-vi.py check` thoát 0.

Các task cùng sửa một file nên làm tuần tự; chạy `python3 bin/check-vi.py ch12` sau mỗi task để bắt lệch sớm.

- [x] T003 [US1] Dịch phần mở đầu chương trong `content/vi/ch12.md` (dòng 1–31)
- [x] T004 [US1] Dịch `sec_stream_transmit` (truyền tải luồng sự kiện: message broker, log-based broker) (dòng 32–215)
- [x] T005 [US2] Dịch `sec_stream_databases` đến hết `sec_stream_sync` và `sec_stream_cdc` (dòng 216–334)
- [x] T006 [US2] Dịch `sec_stream_immutability` (trạng thái, luồng, bất biến, event sourcing) (dòng 335–405)
- [x] T007 [US2] Dịch `sec_stream_processing` đến hết `sec_stream_uses` (dòng 406–510)
- [x] T008 [US2] Dịch `sec_stream_time` (suy luận về thời gian, windowing) (dòng 511–586)
- [x] T009 [US2] Dịch `sec_stream_joins` (dòng 587–659)
- [x] T010 [US2] Dịch `sec_stream_fault_tolerance` và `id332` (tóm tắt) (dòng 660–752)
- [x] T011 [US2] Dịch `### 参考文献` (giữ nguyên số, URL, `[^N]`) (dòng 753–838)
- [x] T012 [US2] Chạy `python3 bin/glossary-vi.py check`; sửa mọi `mismatch`/`show-en`, thêm term thiếu vào `data/glossary/vi.toml`

**Checkpoint**: không còn chữ Hán, thuật ngữ khớp bảng.

## Phase 4: User Story 3 — Cấu trúc 1:1 và qua kiểm tra tự động (P2)

**Goal**: không chênh lệch cấu trúc, build và link sạch.
**Independent Test**: `python3 bin/check-vi.py ch12` và `make vi-check` thoát 0.

- [x] T013 [US3] Chạy `python3 bin/check-vi.py ch12`; sửa chênh lệch heading/fig/xref/anchor/URL/footnote trong `content/vi/ch12.md`
- [x] T014 [US3] Chạy `make vi-check`; sửa lỗi build/link phát sinh (front matter YAML không có `: ` trần, base path `/ddia/`)

## Phase 5: Polish & xuất bản

- [x] T015 Đọc lại `content/vi/ch12.md` đối chiếu bản en: sửa chỗ lệch nghĩa (en thắng), văn phong tự nhiên; ghi chú người dịch (nếu có) đánh dấu "Ghi chú người dịch"; các lần sau của thuật ngữ chỉ dùng tiếng Việt (trừ `show_en`) (FR-002, FR-007)
- [x] T016 Lấy mẫu 10 thuật ngữ trong `ch12` và xác nhận có term tiếng Anh ngay tại chỗ; bấm thử xref hình và footnote qua `make vi-dev` (SC-005)
- [x] T017 Xóa `draft: true` và `book_status: draft` khỏi front matter `content/vi/ch12.md`; chạy lại `make vi-check` và `make vi-build`, xác nhận `public/ch12/` tồn tại

## Dependencies

T001 → T002 → T003 … T012 → T013 → T014 → T015 → T017. T016 có thể chạy cùng T015. Không có task song song trong phần dịch vì cùng sửa một file.

## Implementation Strategy

MVP = đến hết T012 (trang đọc được, thuật ngữ đúng); T013–T017 là cổng kiểm chứng và xuất bản. Commit sau T004, sau T008, sau T012 và sau T017.
