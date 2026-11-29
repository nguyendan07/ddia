# Research: Dịch chương 13

Kế thừa quyết định của [003](../003-translate-chapter-1/research.md), [012](../012-translate-chapter-10/research.md), [013](../013-translate-part-iii-ch11/research.md) và [014](../014-translate-chapter-12/research.md) (quy ước thuật ngữ, ngoặc full-width → ASCII, dịch tại chỗ không dùng `bin/translate.py`, thêm term thiếu vào bảng trước, bỏ cờ nháp ở cuối). Font đã xử lý, không làm gì thêm. Bổ sung:

- **`ch13`** — Decision: giữ 2 `fig`, 15 `xref`, 59 footnote, 2 khối mã nguyên vẹn; anchor `{#sec_future_*}` và `{#id367}` không đổi. Dịch theo 4 mục `##`, chạy `check-vi.py ch13` sau mỗi mục.
- **Thuật ngữ đặc thù** (data integration, derived data, unbundling databases, dataflow, lambda/kappa architecture, end-to-end argument, exactly-once, idempotence, timeliness, integrity, auditability…) — Decision: kiểm `data/glossary/vi.toml` trước; thiếu thì thêm trước khi dùng. Tên sản phẩm giữ nguyên.
- **Tên riêng, viết tắt** — Decision: giữ nguyên.

Không còn NEEDS CLARIFICATION.
