# Research: Dịch Phần III và chương 11

Kế thừa quyết định của [003](../003-translate-chapter-1/research.md), [004](../004-translate-preface-part-i-ch2/research.md), [008](../008-translate-part-ii-ch6/research.md) (trang phần), [009](../009-translate-chapter-7/research.md), [010](../010-translate-chapter-8/research.md), [011](../011-translate-chapter-9/research.md) và [012](../012-translate-chapter-10/research.md) (quy ước thuật ngữ, ngoặc full-width → ASCII, dịch tại chỗ không dùng `bin/translate.py`, thêm term thiếu vào bảng trước, bỏ cờ nháp ở cuối). Bổ sung:

- **Font** — Decision: không làm gì thêm. Heading Fraunces, còn lại Geist đã áp ở `assets/css/project/vi-fonts.css` (scope `:root:lang(vi)`, gồm cả biến ui/display/brand/meta của OINK). Chỉ kiểm bằng mắt ở bước quickstart. Alternatives: đổi file upstream — loại, vi phạm quy tắc vàng.
- **`part-iii`** — Decision: trang mở đầu phần; 4 heading là link tới `/ch11`–`/ch14`, giữ nguyên URL và dịch text theo tên chương trong `data/home/vi.yaml`. Heading không có anchor tường minh nên không có rủi ro hỏng ID.
- **`ch11`** — Decision: giữ 3 `fig`, 5 `xref`, 45 footnote, 2 khối mã nguyên vẹn. Dịch theo 5 mục `##`, chạy `check-vi.py ch11` sau mỗi mục.
- **Thuật ngữ đặc thù** (batch processing, MapReduce, dataflow engine, shuffle, sort-merge join, broadcast hash join, system of record, derived data, distributed file system, Unix pipe, idempotence…) — Decision: kiểm `data/glossary/vi.toml` trước; thiếu thì thêm trước khi dùng. Tên sản phẩm/công cụ (Hadoop, Spark, Flink, HDFS, awk, sort) giữ nguyên.
- **Tên riêng, viết tắt** — Decision: giữ nguyên.

Không còn NEEDS CLARIFICATION.
