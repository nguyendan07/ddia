# Implementation Plan: Dịch Phần III và chương 11

**Branch**: `013-translate-part-iii-ch11` | **Date**: 2026-11-29 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/013-translate-part-iii-ch11/spec.md`

## Summary

Dịch tại chỗ `content/vi/part-iii.md` ("Dữ liệu dẫn xuất") và `content/vi/ch11.md` ("Xử lý theo lô"), cả hai đang là bản sao zh `draft: true`, theo quy ước `*thuật ngữ* (*english term*)` ở lần đầu trong trang, đối chiếu `content/en/`. Không viết code mới: dùng `bin/check-vi.py`, `bin/glossary-vi.py`, `make vi-check`. Term thiếu thì thêm vào `data/glossary/vi.toml` trước. Xong thì bỏ `draft` và `book_status`. Phần font đã xong ở commit `663db6b` (và `892f657`); chỉ xác nhận bằng mắt khi `make vi-dev`.

## Technical Context

**Language/Version**: Markdown + shortcode OINK; Python 3.12 (script kiểm tra có sẵn)

**Primary Dependencies**: Hugo 0.170.1, theme OINK v1.6.0 (không đổi)

**Storage**: file — `content/vi/part-iii.md`, `content/vi/ch11.md`, `data/glossary/vi.toml`

**Testing**: `python3 bin/check-vi.py part-iii ch11`, `python3 bin/glossary-vi.py check`, `make vi-check`

**Target Platform**: GitHub Pages dưới `/ddia/`

**Project Type**: site tĩnh / bản dịch sách

**Constraints**: cấu trúc 1:1 với zh. Đo được — `ch11`: 3 `fig`, 5 `xref`, 0 `eg`, 0 `tbl`, 45 định nghĩa footnote, 2 khối mã (4 dòng ```), 5 mục `##`; `part-iii`: không hình/xref/footnote, 4 mục `## [N. …](/chN)` là link tới chương (giữ URL, chỉ dịch text) và 3 mục `##` thường. Front matter bất biến trừ `title` (đã khớp `data/home/vi.yaml`).

**Scale/Scope**: 2 trang — `part-iii` ~77 dòng, `ch11` ~610 dòng.

## Constitution Check

| Nguyên tắc | Đánh giá |
|---|---|
| I. Trung thành với nguồn | Đạt — dịch từ zh, đối chiếu en, en thắng khi lệch |
| II. Tương đương 1:1 | Đạt — sửa tại chỗ; `check-vi.py` kiểm |
| III. Thuật ngữ nhất quán | Đạt — term mới vào bảng trước; `show_en` luôn kèm Anh |
| IV. Kiểm chứng tự động | Đạt — `make vi-check` + `glossary-vi.py check` trước merge |
| V. Tái sử dụng upstream | Đạt — không thêm code, không sửa file upstream |

Không vi phạm; không cần Complexity Tracking. Re-check sau thiết kế: vẫn đạt.

## Project Structure

```text
specs/013-translate-part-iii-ch11/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
└── tasks.md        # /speckit-tasks
```

(Không có `contracts/`: không thêm giao diện mới.)

```text
content/vi/part-iii.md     # dịch tại chỗ, bỏ draft khi xong
content/vi/ch11.md         # dịch tại chỗ, bỏ draft khi xong
data/glossary/vi.toml      # chỉ bổ sung term còn thiếu / sửa nếu lệch
```

**Structure Decision**: dịch `part-iii` trước (ngắn, cùng dữ liệu tiêu đề chương), rồi `ch11` theo từng mục `##`, chạy `check-vi.py` sau mỗi mục. Khối mã giữ nguyên, chỉ dịch chú thích/comment nếu nguồn có.
