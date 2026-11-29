# Tasks: Dịch các mục còn lại

**Input**: `specs/017-translate-remaining-pages/` (plan, spec, research, data-model, quickstart)
**Tests**: không thêm test mới; dùng kiểm tra có sẵn (`check-vi.py`, `glossary-vi.py`, `make vi-check`, `make vi-release-check`).
**Quy ước chung cho mọi task dịch**: dịch từ `content/zh/<trang>.md` vào `content/vi/<trang>.md`, đối chiếu `content/en/<trang>.md` (en thắng khi lệch); dạng `*thuật ngữ* (*english term*)` ở lần đầu trong trang (riêng `indexes` xem research.md); giữ nguyên ID/anchor/đích link/URL/tên riêng; front matter chỉ đổi `title` (đã có bản Việt). Các cặp `*术语*（*en*）` → ngoặc ASCII. Số dòng theo `content/zh/`.

## Phase 1: Setup

- [X] T001 Chạy `python3 bin/check-vi.py colophon glossary contrib indexes` và `python3 bin/glossary-vi.py check --release` để ghi lại trạng thái xuất phát (heading: colophon 3 `##`, glossary 61 `###`, contrib 4 `##`, indexes 27 `###`) của `content/vi/`

## Phase 2: Foundational

- [X] T002 Chuẩn bị term: liệt kê term xuất hiện trong `content/zh/glossary.md` (61 mục) và nhãn mục của `content/zh/indexes.md` (đối chiếu `content/en/indexes.md`), so với `data/glossary/vi.toml`; thêm mục còn thiếu theo `specs/002-glossary-en-vi/contracts/glossary-file.md` (một bản dịch/term; tên sản phẩm/viết tắt thì `keep = true`)
- [X] T003 Lập bảng ánh xạ anchor → tiêu đề mục tiếng Việt từ `content/vi/ch1.md` … `ch14.md` (dò `{#id}` của 456 đích duy nhất trong `content/zh/indexes.md` và 68 đích trong `content/zh/glossary.md`) để dịch nhãn link nhất quán; lưu ở thư mục scratchpad, không đưa vào Git

## Phase 3: User Story 1 — Các trang cuối đọc được bằng tiếng Việt (P1) 🎯 MVP

**Goal**: toàn bộ văn bản của bốn trang là tiếng Việt; `terms` được xuất bản.
**Independent Test**: `grep -lP '[\x{4e00}-\x{9fff}]' content/vi/{colophon,glossary,contrib,indexes}.md` rỗng; `python3 bin/check-vi.py colophon glossary contrib indexes` thoát 0.

Các task cùng sửa một file nên làm tuần tự; chạy `python3 bin/check-vi.py <trang>` sau mỗi task. Các trang khác nhau có thể làm song song.

- [X] T004 [P] [US1] Dịch `content/vi/colophon.md` (dòng 1–40): 3 mục `##` (về tác giả, về người dịch, lời kết), giữ nguyên tên khoa học *Sus scrofa cristatus*, ảnh và URL
- [X] T005 [P] [US1] Dịch `content/vi/contrib.md` (dòng 1–458): 4 mục `##`; giữ nguyên tên người, tài khoản GitHub và 838 URL, không thêm tên người dịch tiếng Việt (link repo trỏ về fork theo quy ước hiện có)
- [X] T006 [P] [US1] Dịch `content/vi/glossary.md` phần 1 (dòng 1–170, mục `### 异步` đến trước `### 分片`): tiêu đề `### vi (english)`, định nghĩa tự nhiên, `另见` → "Xem thêm", giữ đích link
- [X] T007 [US1] Dịch `content/vi/glossary.md` phần 2 (dòng 170–263, từ `### 分片` đến hết)
- [X] T008 [US1] Dịch `content/vi/indexes.md` nhóm `符号`, `A`, `B` (dòng 1–357)
- [X] T009 [US1] Dịch `content/vi/indexes.md` nhóm `C` (dòng 358–734)
- [X] T010 [US1] Dịch `content/vi/indexes.md` nhóm `D`, `E`, `F` (dòng 735–1273)
- [X] T011 [US1] Dịch `content/vi/indexes.md` nhóm `G`, `H`, `I`, `J`, `K` (dòng 1274–1683)
- [X] T012 [US1] Dịch `content/vi/indexes.md` nhóm `L`, `M`, `N` (dòng 1684–2122)
- [X] T013 [US1] Dịch `content/vi/indexes.md` nhóm `O`, `P`, `Q` (dòng 2123–2405)
- [X] T014 [US1] Dịch `content/vi/indexes.md` nhóm `R` (dòng 2406–2660)
- [X] T015 [US1] Dịch `content/vi/indexes.md` nhóm `S` (dòng 2661–3138)
- [X] T016 [US1] Dịch `content/vi/indexes.md` nhóm `T`, `U`, `V`, `W`, `X`, `Y`, `Z` (dòng 3139–3545)

**Checkpoint**: không còn chữ Hán ở bốn trang.

## Phase 4: User Story 2 — Thuật ngữ đúng dạng và nhất quán (P1)

**Goal**: thuật ngữ lần đầu ghi `*vi* (*en*)`, cùng bản dịch ở `glossary`, `indexes` và chương.
**Independent Test**: `python3 bin/glossary-vi.py check --release` thoát 0.

- [X] T017 [US2] Chạy `python3 bin/glossary-vi.py check --release`; sửa mọi `mismatch`/`show-en`/`unknown-term`, thêm term thiếu vào `data/glossary/vi.toml`
- [X] T018 [US2] Rà nhất quán `content/vi/indexes.md` với `content/vi/glossary.md` và các chương: nhãn mục và nhãn link khớp bản dịch trong bảng thuật ngữ và tiêu đề mục chương; sửa chỗ lệch (FR-003, FR-005)

**Checkpoint**: thuật ngữ khớp bảng ở mọi trang.

## Phase 5: User Story 3 — Cấu trúc 1:1 và qua kiểm tra tự động (P2)

**Goal**: không chênh lệch cấu trúc, build và link sạch.
**Independent Test**: `python3 bin/check-vi.py` (cả bốn trang) và `make vi-check` thoát 0.

- [X] T019 [US3] Chạy `python3 bin/check-vi.py colophon glossary contrib indexes`; sửa chênh lệch heading/anchor/URL trong `content/vi/`
- [X] T020 [US3] Chạy `make vi-check`; sửa lỗi build/link phát sinh (front matter YAML không có `: ` trần, base path `/ddia/`)

## Phase 6: Polish & xuất bản

- [X] T021 Đối chiếu bản en: đọc lại `colophon`, `glossary`, `contrib` với `content/en/` và lấy mẫu mỗi nhóm chữ cái của `indexes`; sửa chỗ lệch nghĩa (en thắng), văn phong tự nhiên, ghi chú người dịch (nếu có) đánh dấu "Ghi chú người dịch" (FR-007, FR-010)
- [X] T022 Lấy mẫu 10 mục `indexes` qua `make vi-dev`, bấm link tới đúng mục chương (SC-005); lấy mẫu 10 thuật ngữ `glossary` và xác nhận có term tiếng Anh ngay tại tiêu đề — ghi chú: thay bước bấm thử bằng `check-rendered-links.py` (0 lỗi trên 18763 đích nội bộ); chưa mở `make vi-dev` bằng mắt
- [X] T023 Xóa `draft: true` và `book_status: draft` khỏi front matter `content/vi/{colophon,glossary,contrib,indexes,terms}.md`; chạy lại `make vi-check`, `make vi-release-check` và `make vi-build`, xác nhận `public/{glossary,indexes,colophon,contrib,terms}/index.html` tồn tại và `grep -l '^draft: true' content/vi/*.md` rỗng

## Dependencies

T001 → T002 → T003 → Phase 3 → T017 → T018 → T019 → T020 → T021 → T023. T022 có thể chạy cùng T021. T004, T005, T006 song song (khác file) và độc lập với nhau; T007 sau T006; T008–T016 tuần tự vì cùng sửa `indexes.md`.

## Parallel Example

```text
Cùng lúc: T004 (colophon), T005 (contrib), T006 (glossary phần 1)
Sau đó:   T007 (glossary phần 2), T008 … T016 (indexes theo nhóm chữ cái)
```

## Implementation Strategy

MVP = đến hết T018 (bốn trang đọc được, thuật ngữ đúng); T019–T023 là cổng kiểm chứng và xuất bản. Làm trang nhỏ trước (`colophon`, `contrib`, `glossary`) rồi `indexes`. Commit sau T005, sau T007, sau T012, sau T016 và sau T023.
