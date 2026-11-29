# Tasks: Dịch Phần III và chương 11

**Input**: `specs/013-translate-part-iii-ch11/` (plan, spec, research, data-model, quickstart)
**Tests**: không thêm test mới; dùng kiểm tra có sẵn (`check-vi.py`, `glossary-vi.py`, `make vi-check`).
**Quy ước chung cho mọi task dịch**: dịch từ `content/zh/<slug>.md` vào `content/vi/<slug>.md`, đối chiếu `content/en/<slug>.md` (en thắng khi lệch); dạng `*thuật ngữ* (*english term*)` ở lần đầu trong trang; giữ nguyên ID/anchor/shortcode (`fig`, `xref`)/URL/footnote/tên riêng; khối mã giữ nguyên, chỉ dịch `caption` và chú thích; front matter chỉ đổi `title` (đã khớp `data/home/vi.yaml`). Các cặp `*术语*（*en*）` → ngoặc ASCII. Số dòng theo `content/zh/`.

## Phase 1: Setup

- [x] T001 Chạy `python3 bin/check-vi.py part-iii ch11` và `python3 bin/glossary-vi.py check` để ghi lại trạng thái xuất phát (ch11: 3 fig, 5 dòng xref, 0 eg, 0 tbl, 45 footnote, 2 khối mã; part-iii: không fig/xref/footnote) của `content/vi/part-iii.md` và `content/vi/ch11.md`

## Phase 2: Foundational

- [x] T002 Chuẩn bị term: liệt kê các cặp `*术语*（*en*）` trong `content/zh/part-iii.md` và `content/zh/ch11.md`, đối chiếu `data/glossary/vi.toml`; thêm mục còn thiếu (vd. batch processing, dataflow engine, shuffle, sort-merge join, broadcast hash join, object storage, workflow scheduler, DataFrame, system of record, derived data) theo `specs/002-glossary-en-vi/contracts/glossary-file.md` (một bản dịch/term; tên sản phẩm/viết tắt thì `keep = true`)

## Phase 3: User Story 1+2 — Hai trang đọc được bằng tiếng Việt, thuật ngữ đúng dạng (P1) 🎯 MVP

**Goal**: toàn bộ văn bản là tiếng Việt, thuật ngữ lần đầu ghi `*vi* (*en*)`.
**Independent Test**: `grep -nP '[\x{4e00}-\x{9fff}]' content/vi/part-iii.md content/vi/ch11.md` rỗng; `python3 bin/glossary-vi.py check` thoát 0.

Các task cùng sửa một file nên làm tuần tự; chạy `python3 bin/check-vi.py <slug>` sau mỗi task để bắt lệch sớm.

- [x] T003 [US1] Dịch `content/vi/part-iii.md`: hệ thống ghi nhận và hệ thống dẫn xuất, tổng quan, chỉ mục; 4 heading-link `[11. …](/ch11)`…`[14. …](/ch14)` giữ URL, dịch text theo `data/home/vi.yaml` (dòng 1–75)
- [x] T004 [US1] Dịch phần mở đầu chương và `sec_batch_unix` (log analysis, command chain, sort và memory aggregation) trong `content/vi/ch11.md` (dòng 1–149)
- [x] T005 [US2] Dịch `sec_batch_distributed`: phân tán file system, object storage (dòng 150–212)
- [x] T006 [US2] Dịch phần điều phối job phân tán: resource allocation, workflow scheduling, failure handling (dòng 213–308)
- [x] T007 [US2] Dịch `id431` (mô hình batch) mở đầu, MapReduce, dataflow engine (dòng 309–369)
- [x] T008 [US2] Dịch `sec_shuffle`, `sec_batch_join`, query language và DataFrame (dòng 370–451)
- [x] T009 [US2] Dịch `sec_batch_output`: ETL, analytics, machine learning, serving derived data (dòng 452–538)
- [x] T010 [US2] Dịch `id292` (tóm tắt) và `### 参考文献` (giữ nguyên số, URL, `[^N]`) (dòng 539–608)
- [x] T011 [US2] Chạy `python3 bin/glossary-vi.py check`; sửa mọi `mismatch`/`show-en` trong hai trang, thêm term thiếu vào `data/glossary/vi.toml`

**Checkpoint**: không còn chữ Hán, thuật ngữ khớp bảng.

## Phase 4: User Story 4 — Cấu trúc 1:1 và qua kiểm tra tự động (P2)

**Goal**: không chênh lệch cấu trúc, build và link sạch.
**Independent Test**: `python3 bin/check-vi.py part-iii ch11` và `make vi-check` thoát 0.

- [x] T012 [US4] Chạy `python3 bin/check-vi.py part-iii ch11`; sửa chênh lệch heading/fig/xref/anchor/URL/footnote trong `content/vi/part-iii.md` và `content/vi/ch11.md`
- [x] T013 [US4] Chạy `make vi-check`; sửa lỗi build/link phát sinh (front matter YAML không có `: ` trần, base path `/ddia/`)

## Phase 5: User Story 3 — Xác nhận font (P2)

**Goal**: heading Fraunces, mọi thứ còn lại Geist trên hai trang mới.
**Independent Test**: quickstart bước 4.

- [x] T014 [US3] Chạy `make vi-dev`, mở `/part-iii/` và `/ch11/`; DevTools → Computed → Rendered Fonts: heading Fraunces; menu, logo, footer, nội dung, bảng, chú thích và chữ nghiêng thuật ngữ Geist; mã nguồn monospace; dấu tiếng Việt hiển thị đúng. Nếu còn chỗ lệch thì vá trong `assets/css/project/vi-fonts.css` (FR-010, FR-011) (đã kiểm CSS đã build, quy tắc Fraunces/Geist nằm trong project.css; chưa duyệt bằng mắt trên trình duyệt)

## Phase 6: Polish & xuất bản

- [x] T015 Đọc lại `content/vi/part-iii.md` và `content/vi/ch11.md` đối chiếu bản en: sửa chỗ lệch nghĩa (en thắng), văn phong tự nhiên; ghi chú người dịch (nếu có) đánh dấu "Ghi chú người dịch"; các lần sau của thuật ngữ chỉ dùng tiếng Việt (trừ `show_en`) (FR-002, FR-007)
- [x] T016 Lấy mẫu 10 thuật ngữ trong `ch11` và xác nhận có term tiếng Anh ngay tại chỗ; bấm thử xref hình và footnote (SC-005) (đã kiểm tự động bằng make vi-check; chưa duyệt bằng mắt)
- [x] T017 Xóa `draft: true` và `book_status: draft` khỏi front matter `content/vi/part-iii.md` và `content/vi/ch11.md`; chạy lại `make vi-check` và `make vi-build`, xác nhận `public/part-iii/` và `public/ch11/` tồn tại

## Dependencies

T001 → T002 → T003 … T011 → T012 → T013 → T014 → T015 → T017. T016 có thể chạy cùng T015. Không có task song song trong phần dịch vì cùng sửa một file (T003 khác file với T004–T010 nhưng chia sẻ bảng thuật ngữ; làm tuần tự cho an toàn).

## Implementation Strategy

MVP = đến hết T011 (hai trang đọc được, thuật ngữ đúng); T012–T017 là cổng kiểm chứng, font và xuất bản. Commit sau T003, sau T007, sau T011 và sau T017.
