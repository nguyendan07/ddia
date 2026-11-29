# Implementation Plan: Dịch chương 14

**Branch**: `016-translate-chapter-14` | **Date**: 2026-11-30 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/016-translate-chapter-14/spec.md`

## Summary

Dịch tại chỗ `content/vi/ch14.md` ("Làm điều đúng đắn"), đang là bản sao zh `draft: true`, theo quy ước `*thuật ngữ* (*english term*)` ở lần đầu trong trang, đối chiếu `content/en/ch14.md`. Không viết code mới: dùng `bin/check-vi.py`, `bin/glossary-vi.py`, `make vi-check`. Term thiếu thì thêm vào `data/glossary/vi.toml` trước. Xong thì bỏ `draft` và `book_status`.

## Technical Context

**Language/Version**: Markdown + shortcode OINK; Python 3.12 (script kiểm tra có sẵn)

**Primary Dependencies**: Hugo 0.170.1, theme OINK v1.6.0 (không đổi)

**Storage**: file — `content/vi/ch14.md`, `data/glossary/vi.toml`

**Testing**: `python3 bin/check-vi.py ch14`, `python3 bin/glossary-vi.py check`, `make vi-check`

**Target Platform**: GitHub Pages dưới `/ddia/`

**Project Type**: site tĩnh / bản dịch sách

**Constraints**: cấu trúc 1:1 với zh. Đo được trên `content/zh/ch14.md`: 0 `fig`, 0 `xref`, 0 `eg`, 0 `tbl`, 0 khối mã, 50 định nghĩa footnote, 3 mục `##` (`id369`, `id373`, `id594`). Front matter bất biến trừ `title` (đã là "Làm điều đúng đắn", khớp `data/home/vi.yaml`).

**Scale/Scope**: 1 trang, 264 dòng.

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
specs/016-translate-chapter-14/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
└── tasks.md        # /speckit-tasks
```

(Không có `contracts/`: không thêm giao diện mới.)

```text
content/vi/ch14.md         # dịch tại chỗ, bỏ draft khi xong
data/glossary/vi.toml      # chỉ bổ sung term còn thiếu / sửa nếu lệch
```

**Structure Decision**: dịch theo 3 mục `##` (phần dẫn trước mục đầu, rồi lần lượt từng mục), chạy `check-vi.py ch14` sau mỗi mục. Không có khối mã.
