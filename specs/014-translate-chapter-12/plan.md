# Implementation Plan: Dịch chương 12

**Branch**: `014-translate-chapter-12` | **Date**: 2026-11-29 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/014-translate-chapter-12/spec.md`

## Summary

Dịch tại chỗ `content/vi/ch12.md` ("Xử lý luồng"), đang là bản sao zh `draft: true`, theo quy ước `*thuật ngữ* (*english term*)` ở lần đầu trong trang, đối chiếu `content/en/ch12.md`. Không viết code mới: dùng `bin/check-vi.py`, `bin/glossary-vi.py`, `make vi-check`. Term thiếu thì thêm vào `data/glossary/vi.toml` trước. Xong thì bỏ `draft` và `book_status`.

## Technical Context

**Language/Version**: Markdown + shortcode OINK; Python 3.12 (script kiểm tra có sẵn)

**Primary Dependencies**: Hugo 0.170.1, theme OINK v1.6.0 (không đổi)

**Storage**: file — `content/vi/ch12.md`, `data/glossary/vi.toml`

**Testing**: `python3 bin/check-vi.py ch12`, `python3 bin/glossary-vi.py check`, `make vi-check`

**Target Platform**: GitHub Pages dưới `/ddia/`

**Project Type**: site tĩnh / bản dịch sách

**Constraints**: cấu trúc 1:1 với zh. Đo được trên `content/zh/ch12.md`: 8 `fig`, 16 `xref`, 0 `eg`, 0 `tbl`, 84 định nghĩa footnote, 1 khối mã (2 dòng ```), 4 mục `##` (`sec_stream_transmit`, `sec_stream_databases`, `sec_stream_processing`, `id332`). Front matter bất biến trừ `title` (đã là "Xử lý luồng", khớp `data/home/vi.yaml`).

**Scale/Scope**: 1 trang, ~838 dòng.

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
specs/014-translate-chapter-12/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
└── tasks.md        # /speckit-tasks
```

(Không có `contracts/`: không thêm giao diện mới.)

```text
content/vi/ch12.md         # dịch tại chỗ, bỏ draft khi xong
data/glossary/vi.toml      # chỉ bổ sung term còn thiếu / sửa nếu lệch
```

**Structure Decision**: dịch theo 4 mục `##` (phần dẫn trước mục đầu, rồi lần lượt từng mục), chạy `check-vi.py ch12` sau mỗi mục. Khối mã giữ nguyên, chỉ dịch comment nếu nguồn có.
