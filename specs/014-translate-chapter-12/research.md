# Research: Dịch chương 12

Kế thừa quyết định của [003](../003-translate-chapter-1/research.md), [009](../009-translate-chapter-7/research.md), [010](../010-translate-chapter-8/research.md), [011](../011-translate-chapter-9/research.md), [012](../012-translate-chapter-10/research.md) và [013](../013-translate-part-iii-ch11/research.md) (quy ước thuật ngữ, ngoặc full-width → ASCII, dịch tại chỗ không dùng `bin/translate.py`, thêm term thiếu vào bảng trước, bỏ cờ nháp ở cuối). Font đã xử lý ở `assets/css/project/vi-fonts.css`, không làm gì thêm. Bổ sung:

- **`ch12`** — Decision: giữ 8 `fig`, 16 `xref`, 84 footnote, 1 khối mã nguyên vẹn; anchor `{#sec_stream_*}` và `{#id332}` không đổi. Dịch theo 4 mục `##`, chạy `check-vi.py ch12` sau mỗi mục.
- **Thuật ngữ đặc thù** (stream processing, event stream, message broker, change data capture, event sourcing, log-based message broker, consumer offset, dead letter queue, windowing, stream join, exactly-once, idempotence, backpressure, fault tolerance, state machine…) — Decision: kiểm `data/glossary/vi.toml` trước; thiếu thì thêm trước khi dùng. Tên sản phẩm (Kafka, Flink, Kinesis, RabbitMQ, Debezium, Pulsar…) giữ nguyên.
- **Tên riêng, viết tắt** — Decision: giữ nguyên.

Không còn NEEDS CLARIFICATION.
