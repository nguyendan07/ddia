# Implementation Plan: Dịch các mục còn lại

**Branch**: `017-translate-remaining-pages` | **Date**: 2026-11-30 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/017-translate-remaining-pages/spec.md`

## Summary

Dịch tại chỗ bốn trang nháp còn lại trong `content/vi/` — `colophon`, `glossary`, `contrib`, `indexes` — theo quy ước `*thuật ngữ* (*english term*)`, đối chiếu `content/en/`; rồi xuất bản `terms` (cổng `glossary-vi.py check --release` đang qua). Không viết code sản phẩm mới: dùng `bin/check-vi.py`, `bin/glossary-vi.py`, `make vi-check`, `make vi-release-check`. Term thiếu thì thêm vào `data/glossary/vi.toml` trước. Xong thì bỏ `draft` và `book_status`.

## Technical Context

**Language/Version**: Markdown; Python 3.12 (script kiểm tra có sẵn)

**Primary Dependencies**: Hugo 0.170.1, theme OINK v1.6.0 (không đổi)

**Storage**: file — `content/vi/{colophon,glossary,contrib,indexes,terms}.md`, `data/glossary/vi.toml`

**Testing**: `python3 bin/check-vi.py colophon glossary contrib indexes`, `python3 bin/glossary-vi.py check --release`, `make vi-check`, `make vi-release-check`

**Target Platform**: GitHub Pages dưới `/ddia/`

**Project Type**: site tĩnh / bản dịch sách

**Constraints**: cấu trúc 1:1 với zh. Đo được trên `content/zh/`:

| Trang | Dòng | Heading | Link nội bộ `/chN#…` | URL ngoài |
|---|---|---|---|---|
| `colophon` | 40 | 3 `##` | 0 | 8 |
| `glossary` | 263 | 61 `###` | 68 | 0 |
| `contrib` | 458 | 4 `##` | 0 | 838 |
| `indexes` | 3545 | 27 `###` (nhóm chữ cái) | 3876 (456 đích duy nhất) | 0 |

Front matter bất biến trừ `title` (đã có sẵn bản Việt). `contrib` là ngoại lệ URL của `check-vi.py` (`OWN_LINKS`). `terms` không có bản zh.

**Scale/Scope**: 5 trang, ~4300 dòng; `indexes` chiếm ~82%.

## Constitution Check

| Nguyên tắc | Đánh giá |
|---|---|
| I. Trung thành với nguồn | Đạt — dịch từ zh, đối chiếu en (en thắng khi lệch); bước đối chiếu là task riêng, không bỏ qua |
| II. Tương đương 1:1 | Đạt — sửa tại chỗ; `check-vi.py` kiểm heading, anchor, URL |
| III. Thuật ngữ nhất quán | Đạt — term mới vào bảng trước; `show_en` luôn kèm Anh; cùng term cùng bản dịch ở `glossary`, `indexes`, chương |
| IV. Kiểm chứng tự động | Đạt — `make vi-check` + `glossary-vi.py check --release` trước merge |
| V. Tái sử dụng upstream | Đạt — không thêm code, không sửa file upstream |

Không vi phạm; không cần Complexity Tracking. Re-check sau thiết kế: vẫn đạt.

## Project Structure

```text
specs/017-translate-remaining-pages/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
└── tasks.md        # /speckit-tasks
```

(Không có `contracts/`: không thêm giao diện mới.)

```text
content/vi/colophon.md  glossary.md  contrib.md  indexes.md   # dịch tại chỗ, bỏ draft khi xong
content/vi/terms.md                                           # chỉ bỏ draft
data/glossary/vi.toml                                         # chỉ bổ sung term còn thiếu / sửa nếu lệch
```

**Structure Decision**: làm từ trang nhỏ đến lớn (`colophon` → `contrib` → `glossary` → `indexes`), chạy `check-vi.py <trang>` sau mỗi trang. `indexes` chia theo 27 nhóm chữ cái, chạy kiểm tra sau mỗi vài nhóm.
