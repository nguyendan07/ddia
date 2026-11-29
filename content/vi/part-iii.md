---
translationKey: ddia-v2-part-iii
title: Dữ liệu dẫn xuất
book_kind: part
book_number: III
search_exclude: true
weight: 300
breadcrumbs: false
---

Trong [Phần I](/part-i) và [Phần II](/part-ii) của cuốn sách, ta đã đi từ dưới lên để gom đủ mọi cân nhắc chính khi xây dựng một cơ sở dữ liệu phân tán, từ cách bố trí dữ liệu trên đĩa cho đến những giới hạn của tính nhất quán trong hệ phân tán khi có lỗi xảy ra.

Hệ thống dữ liệu trong thực tế thường phức tạp hơn thế. Một ứng dụng lớn thường cần truy cập và xử lý dữ liệu theo nhiều cách, và không có cơ sở dữ liệu nào đáp ứng được đồng thời mọi nhu cầu đó. Vì vậy ứng dụng thường kết hợp nhiều thành phần: kho dữ liệu, *chỉ mục* (*index*), cache, hệ thống phân tích, v.v., rồi tự xây các cơ chế để chuyển dữ liệu qua lại giữa chúng.

Phần cuối của cuốn sách sẽ xem xét các vấn đề khi tích hợp nhiều hệ thống dữ liệu khác nhau (có thể dùng mô hình dữ liệu khác nhau và được tối ưu cho các mẫu truy cập khác nhau) thành một kiến trúc ứng dụng thống nhất. Các nhà cung cấp phần mềm thường bỏ qua khía cạnh này của việc xây dựng hệ thống và tuyên bố sản phẩm của họ đáp ứng mọi nhu cầu của bạn. Trong thực tế, tích hợp các hệ thống rời rạc là một trong những việc quan trọng nhất của một ứng dụng thực tế.

<a id="记录系统和派生数据系统"></a>

<a id="权威记录系统和衍生数据系统"></a>

## Hệ thống ghi nhận gốc và hệ thống dữ liệu dẫn xuất

Nhìn ở mức cao, các hệ thống lưu trữ và xử lý dữ liệu có thể chia thành hai loại lớn:

*Hệ thống ghi nhận gốc* (*system of record*)
: *Hệ thống ghi nhận gốc*, còn gọi là *nguồn sự thật* (*source of truth*), giữ phiên bản có thẩm quyền của dữ liệu. Khi dữ liệu mới đi vào (ví dụ do người dùng nhập), nó được ghi ở đây trước tiên.
 Mỗi sự kiện được biểu diễn đúng một lần (cách biểu diễn thường là *chuẩn hóa* (*normalized*)). Nếu có bất kỳ khác biệt nào giữa các hệ thống khác và hệ thống ghi nhận gốc, thì giá trị trong hệ thống ghi nhận gốc là đúng (theo định nghĩa).

*Hệ thống dữ liệu dẫn xuất* (*derived data system*)
: Dữ liệu trong một *hệ thống dẫn xuất* thường là kết quả của việc biến đổi hoặc xử lý, theo cách nào đó, dữ liệu có sẵn trong một hệ thống khác. Nếu mất dữ liệu dẫn xuất, ta có thể tạo lại nó từ nguồn gốc.
 Ví dụ điển hình là cache: nếu dữ liệu có trong cache thì cache phục vụ; nếu cache không chứa dữ liệu cần thiết thì chuyển xuống cơ sở dữ liệu bên dưới. Các giá trị *phi chuẩn hóa* (*denormalized*), chỉ mục và *khung nhìn vật chất hóa* (*materialized view*) cũng thuộc loại này. Trong hệ thống gợi ý, dữ liệu tổng hợp dự đoán thường được dẫn xuất từ nhật ký của người dùng.

Về mặt kỹ thuật, dữ liệu dẫn xuất là *dư thừa* (*redundant*) vì nó lặp lại thông tin đã có. Nhưng dữ liệu dẫn xuất thường rất quan trọng để đạt hiệu năng truy vấn chỉ đọc tốt. Nó thường là phi chuẩn hóa. Có thể dẫn xuất nhiều tập dữ liệu khác nhau từ một nguồn duy nhất, giúp bạn nhìn dữ liệu từ các “góc nhìn” khác nhau.

Không phải hệ thống nào cũng phân biệt rõ *hệ thống ghi nhận gốc* và *hệ thống dữ liệu dẫn xuất* trong kiến trúc của mình, nhưng đây là một cách phân biệt hữu ích, vì nó làm rõ luồng dữ liệu trong hệ thống: phần nào của hệ thống có những đầu vào và đầu ra nào, và chúng phụ thuộc vào nhau ra sao.

Hầu hết cơ sở dữ liệu, *engine lưu trữ* và ngôn ngữ truy vấn về bản chất không phải hệ thống ghi nhận gốc cũng không phải hệ thống dẫn xuất. Cơ sở dữ liệu chỉ là một công cụ: dùng nó thế nào là tùy bạn. *Sự khác biệt giữa hệ thống ghi nhận gốc và hệ thống dữ liệu dẫn xuất nằm ở cách dùng trong ứng dụng, không nằm ở công cụ.*

Bằng cách lần theo quan hệ dẫn xuất của dữ liệu, ta có thể hiểu rõ một kiến trúc hệ thống đang gây rối. Ý tưởng này sẽ xuyên suốt phần này của cuốn sách.

## Tổng quan các chương

Ta sẽ bắt đầu từ [Chương 11](/ch11), xem xét các hệ thống dataflow *hướng xử lý theo lô* (*batch-oriented*) như MapReduce. Ta sẽ thấy chúng cung cấp những công cụ và ý tưởng xuất sắc để xây dựng các hệ thống dữ liệu quy mô lớn.
[Chương 12](/ch12) sẽ áp dụng các ý tưởng này vào *luồng dữ liệu* (*data stream*), cho phép làm cùng việc với độ trễ thấp hơn. [Chương 13](/ch13) sẽ bàn về cách dùng các công cụ này để xây dựng ứng dụng đáng tin cậy, có khả năng mở rộng và dễ bảo trì. [Chương 14](/ch14) khép lại cuốn sách với chủ đề đạo đức, quyền riêng tư và tác động xã hội.


## Mục lục

## [11. Xử lý theo lô](/ch11)
- [Xử lý theo lô với công cụ Unix](/ch11#sec_batch_unix)
- [Xử lý theo lô trong hệ phân tán](/ch11#sec_batch_distributed)
- [Mô hình xử lý theo lô](/ch11#id431)
- [Các trường hợp sử dụng xử lý theo lô](/ch11#sec_batch_output)
- [Tóm tắt](/ch11#id292)
- [Tài liệu tham khảo](/ch11#references)

## [12. Xử lý luồng](/ch12)
- [Truyền luồng sự kiện](/ch12#sec_stream_transmit)
- [Cơ sở dữ liệu và luồng](/ch12#sec_stream_databases)
- [Xử lý luồng](/ch12#sec_stream_processing)
- [Tóm tắt](/ch12#id332)
- [Tài liệu tham khảo](/ch12#references)

## [13. Triết lý của hệ thống xử lý luồng](/ch13)
- [Tích hợp dữ liệu](/ch13#sec_future_integration)
- [Tách rời cơ sở dữ liệu](/ch13#sec_future_unbundling)
- [Hướng tới tính đúng đắn](/ch13#sec_future_correctness)
- [Tóm tắt](/ch13#id367)
- [Tài liệu tham khảo](/ch13#references)

## [14. Làm điều đúng đắn](/ch14)
- [Phân tích dự đoán](/ch14#id369)
- [Quyền riêng tư và theo dõi](/ch14#id373)
- [Tổng kết](/ch14#id594)
- [Tài liệu tham khảo](/ch14#references)
