---
translationKey: ddia-v2-glossary
title: Thuật ngữ
book_kind: glossary
weight: 500
breadcrumbs: false
---


> Lưu ý: các định nghĩa trong bảng thuật ngữ này được cố ý viết ngắn gọn, chỉ nhằm truyền đạt ý chính chứ không bao quát mọi sắc thái của thuật ngữ. Muốn biết thêm chi tiết, hãy theo các tham chiếu để đọc phần tương ứng trong nội dung chính.

### bất đồng bộ (asynchronous)

Không chờ một việc hoàn tất (ví dụ gửi dữ liệu qua mạng đến một node khác) và không đưa ra giả định nào về thời gian việc đó kéo dài. Xem “[Sao chép đồng bộ và bất đồng bộ](/ch6#sec_replication_sync_async)”, “[Mạng đồng bộ và mạng bất đồng bộ](/ch9#sec_distributed_sync_networks)” và “[Mô hình hệ thống và thực tế](/ch9#sec_distributed_system_model)”.

### nguyên tử (atomic)

1. Trong ngữ cảnh đồng thời: mô tả một thao tác có vẻ như có hiệu lực tại một thời điểm duy nhất, nên tiến trình đồng thời khác không bao giờ thấy nó ở trạng thái “làm dở”. Xem thêm *isolation*.
2. Trong ngữ cảnh giao dịch: gom một tập thao tác ghi lại sao cho hoặc tất cả được commit, hoặc tất cả bị rollback, kể cả khi có sự cố. Xem “[Tính nguyên tử](/ch8#sec_transactions_acid_atomicity)” và “[Commit hai pha (2PC)](/ch8#sec_transactions_2pc)”.

### backpressure

Buộc bên gửi dữ liệu phải chậm lại khi bên nhận không theo kịp. Còn gọi là *kiểm soát luồng* (*flow control*). Xem “[Khi hệ thống quá tải không thể phục hồi](/ch2#sidebar_metastable)”.

### xử lý theo lô (batch process)

Một phép tính nhận vào một tập dữ liệu cố định (thường rất lớn) và tạo ra dữ liệu khác, mà không sửa đổi đầu vào. Xem [Chương 11](/ch11#ch_batch).

### có giới hạn (bounded)

Có giới hạn trên hoặc kích thước đã biết. Ví dụ dùng khi nói về độ trễ mạng (xem “[Timeout và độ trễ không giới hạn](/ch9#sec_distributed_queueing)”) và tập dữ liệu (xem phần mở đầu [Chương 12](/ch12#ch_stream)).

### lỗi Byzantine (Byzantine fault)

Một node hoạt động sai theo cách tùy ý, chẳng hạn gửi cho các node khác những thông điệp mâu thuẫn hoặc độc hại. Xem “[Lỗi Byzantine](/ch9#sec_distributed_byzantine)”.

### cache

Thành phần ghi nhớ dữ liệu vừa được truy cập để tăng tốc các lần đọc sau. Cache thường không đầy đủ: nếu không có dữ liệu trong cache (cache miss), ta phải lấy từ hệ thống lưu trữ nền chậm hơn nhưng có bản đầy đủ.

### định lý CAP (CAP theorem)

Một kết quả lý thuyết thường bị hiểu sai và ít có giá trị chỉ dẫn trực tiếp trong thực tế. Xem “[Định lý CAP](/ch10#the-cap-theorem)”.

### quan hệ nhân quả (causality)

Sự phụ thuộc giữa các sự kiện phát sinh khi việc này “xảy ra trước” việc kia. Ví dụ: sự kiện sau là phản hồi cho sự kiện trước, xây dựng trên sự kiện trước, hoặc phải được hiểu dựa trên sự kiện trước. Xem “[Quan hệ “xảy ra trước” và tính đồng thời](/ch6#sec_replication_happens_before)”.

### đồng thuận (consensus)

Bài toán cơ bản trong tính toán phân tán: khiến nhiều node thống nhất về một điều gì đó (ví dụ ai là leader). Bài toán này khó hơn nhiều so với trực giác. Xem “[Đồng thuận](/ch10#sec_consistency_consensus)”.

### kho dữ liệu (data warehouse)

Cơ sở dữ liệu tổng hợp và chuẩn bị dữ liệu từ nhiều hệ thống OLTP để dùng cho mục đích phân tích. Xem “[Kho dữ liệu](/ch1#sec_introduction_dwh)”.

### khai báo (declarative)

Mô tả tính chất mong muốn, chứ không mô tả từng bước để đạt được. Với truy vấn cơ sở dữ liệu, trình tối ưu hóa nhận truy vấn khai báo rồi quyết định cách thực thi tốt nhất. Xem “[Thuật ngữ: ngôn ngữ truy vấn khai báo](/ch3)”.

### phi chuẩn hóa (denormalize)

Đưa một mức dư thừa nhất định vào tập dữ liệu đã *chuẩn hóa* (*normalized*), thường dưới dạng cache hoặc chỉ mục, để đọc nhanh hơn. Giá trị phi chuẩn hóa có thể xem như kết quả tính trước, tương tự materialized view. Xem “[Chuẩn hóa, phi chuẩn hóa và phép nối](/ch3#sec_datamodels_normalization)”.

<a id="派生数据derived-data"></a>

### dữ liệu dẫn xuất (derived data)

Tập dữ liệu được tạo ra từ dữ liệu khác qua một quy trình lặp lại được, và có thể tính lại nếu cần. Thường dùng để tăng tốc một kiểu đọc dữ liệu nào đó. Chỉ mục, cache và materialized view đều là dữ liệu dẫn xuất. Xem “[Hệ thống ghi nhận gốc và dữ liệu dẫn xuất](/ch1#sec_introduction_derived)”.

### tất định (deterministic)

Mô tả một hàm luôn cho cùng đầu ra khi nhận cùng đầu vào, nghĩa là không phụ thuộc vào số ngẫu nhiên, thời gian hiện tại, giao tiếp mạng hay các yếu tố khó đoán khác. Xem “[Sức mạnh của tính tất định](/ch9#sidebar_distributed_determinism)”.

### phân tán (distributed)

Hệ thống chạy trên nhiều node nối với nhau qua mạng. Đặc trưng của nó là *hỏng hóc từng phần* (*partial failure*): một phần hỏng trong khi phần khác vẫn chạy, và phần mềm thường không thể biết chính xác chỗ nào hỏng. Xem “[Sự cố và hỏng hóc từng phần](/ch9#sec_distributed_partial_failure)”.

### bền vững (durable)

Lưu dữ liệu theo cách mà ta tin là sẽ không bị mất, dù xảy ra đủ loại sự cố. Xem “[Tính bền vững](/ch8#durability)”.

### ETL

Extract-Transform-Load (trích xuất, biến đổi, nạp): trích dữ liệu từ cơ sở dữ liệu nguồn, biến đổi thành dạng phù hợp hơn cho truy vấn phân tích, rồi nạp vào kho dữ liệu hoặc hệ thống xử lý theo lô. Xem “[Kho dữ liệu](/ch1#sec_introduction_dwh)”.

### failover

Trong hệ thống đơn leader, đây là quá trình chuyển vai trò leader từ node này sang node khác. Xem “[Xử lý sự cố node](/ch6#sec_replication_failover)”.

### chịu lỗi (fault-tolerant)

Có thể tự động phục hồi khi có sự cố (ví dụ máy sập hoặc đường truyền hỏng). Xem “[Độ tin cậy và khả năng chịu lỗi](/ch2#sec_introduction_reliability)”.

### kiểm soát luồng (flow control)

Xem *backpressure*.

### follower

Replica không trực tiếp nhận thao tác ghi từ client mà chỉ áp dụng các thay đổi nhận từ leader. Còn gọi là *secondary*, *read replica* hoặc *hot standby*. Xem “[Sao chép đơn leader](/ch6#sec_replication_leader)”.

### tìm kiếm toàn văn (full-text search)

Tìm văn bản theo từ khóa tùy ý, thường kèm các tính năng như khớp từ viết gần giống hoặc từ đồng nghĩa. Chỉ mục toàn văn là một loại *chỉ mục phụ* (*secondary index*) hỗ trợ những truy vấn như vậy. Xem “[Tìm kiếm toàn văn](/ch4#sec_storage_full_text)”.

### đồ thị (graph)

Cấu trúc dữ liệu gồm các *đỉnh* (*vertex*; những thứ có thể tham chiếu tới, còn gọi là *node* hoặc *entity*) và các *cạnh* (*edge*; kết nối giữa các đỉnh, còn gọi là *relationship* hoặc *arc*). Xem “[Mô hình dữ liệu đồ thị](/ch3#sec_datamodels_graph)”.

### hash

Hàm biến đầu vào thành một con số trông có vẻ ngẫu nhiên. Cùng đầu vào luôn cho cùng kết quả; hai đầu vào khác nhau thường cho kết quả khác nhau, nhưng vẫn có thể đụng độ (*collision*). Xem “[Sharding theo hash của khóa](/ch7#sec_sharding_hash)”.

### idempotent

Mô tả thao tác có thể thử lại an toàn: thực hiện nhiều lần có tác dụng giống như thực hiện một lần. Xem “[Idempotence](/ch12#sec_stream_idempotence)”.

### chỉ mục (index)

Cấu trúc dữ liệu giúp tìm hiệu quả các bản ghi có một giá trị nhất định ở một trường nhất định. Xem “[Lưu trữ và chỉ mục cho hệ thống OLTP](/ch4#sec_storage_oltp)”.

### cô lập (isolation)

Trong ngữ cảnh giao dịch, mức độ mà các giao dịch chạy đồng thời có thể gây nhiễu lẫn nhau. Mức *serializable* mạnh nhất, nhưng các mức cô lập yếu hơn cũng được dùng phổ biến. Xem “[Tính cô lập](/ch8#sec_transactions_acid_isolation)”.

### phép nối (join)

Ghép các bản ghi có điểm chung lại với nhau. Thường gặp khi một bản ghi tham chiếu đến bản ghi khác (khóa ngoại, tham chiếu tài liệu, cạnh trong đồ thị) và truy vấn cần lấy bản ghi được tham chiếu. Xem “[Chuẩn hóa, phi chuẩn hóa và phép nối](/ch3#sec_datamodels_normalization)” và “[JOIN và GROUP BY](/ch11#sec_batch_join)”.

### leader

Khi dữ liệu hoặc dịch vụ được sao chép trên nhiều node, leader là replica được chỉ định để nhận thao tác ghi. Leader có thể được bầu qua một giao thức, hoặc do quản trị viên chọn. Còn gọi là *primary* hoặc *source*. Xem “[Sao chép đơn leader](/ch6#sec_replication_leader)”.

### linearizable

Hành xử như thể hệ thống chỉ có một bản sao dữ liệu duy nhất, được cập nhật bằng các thao tác nguyên tử. Xem “[Linearizability](/ch10#sec_consistency_linearizability)”.

### tính cục bộ (locality)

Một kỹ thuật tối ưu hiệu năng: đặt các dữ liệu thường được cần cùng lúc ở gần nhau. Xem “[Tính cục bộ của dữ liệu khi đọc và ghi](/ch3#sec_datamodels_document_locality)”.

### khóa (lock)

Cơ chế bảo đảm tại mỗi thời điểm chỉ một thread, node hoặc giao dịch được truy cập một tài nguyên; những bên khác phải chờ đến khi khóa được nhả. Xem “[Khóa hai pha (2PL)](/ch8#sec_transactions_2pl)” và “[Khóa phân tán và lease](/ch9#sec_distributed_lock_fencing)”.

### log

Tệp dữ liệu chỉ ghi nối thêm (append-only). *Write-ahead log* (WAL) dùng để phục hồi sau sập máy (xem “[Làm cho B-tree đáng tin cậy](/ch4#sec_storage_btree_wal)”); storage engine *log-structured* dùng log làm định dạng lưu trữ chính (xem “[Lưu trữ theo cấu trúc log](/ch4#sec_storage_log_structured)”); *replication log* dùng để chép thao tác ghi từ leader sang follower (xem “[Sao chép đơn leader](/ch6#sec_replication_leader)”); còn *event log* có thể biểu diễn một luồng dữ liệu (xem “[Message broker dựa trên log](/ch12#sec_stream_log)”).

### vật chất hóa (materialize)

Tính toán trước và ghi ra kết quả, thay vì tính tức thời khi có yêu cầu. Xem “[Event sourcing và CQRS](/ch3#sec_datamodels_events)”.

### node

Một thể hiện của phần mềm chạy trên một máy tính, giao tiếp với các node khác qua mạng để cùng hoàn thành một tác vụ.

### chuẩn hóa (normalized)

Được cấu trúc sao cho không có dư thừa hay trùng lặp. Trong cơ sở dữ liệu chuẩn hóa, khi một dữ liệu thay đổi thì thường chỉ cần sửa ở một chỗ, không phải đồng bộ nhiều bản sao. Xem “[Chuẩn hóa, phi chuẩn hóa và phép nối](/ch3#sec_datamodels_normalization)”.

### OLAP

Online Analytic Processing (xử lý phân tích trực tuyến): kiểu truy cập đặc trưng bởi việc tổng hợp (như count, sum, avg) trên một lượng lớn bản ghi. Xem “[Hệ thống phân tích và hệ thống tác nghiệp](/ch1#sec_introduction_analytics)”.

### OLTP

Online Transaction Processing (xử lý giao dịch trực tuyến): kiểu truy cập đặc trưng bởi các truy vấn nhanh đọc hoặc ghi một số ít bản ghi, thường được lập chỉ mục theo khóa. Xem “[Hệ thống phân tích và hệ thống tác nghiệp](/ch1#sec_introduction_analytics)”.

### sharding

Chia một tập dữ liệu hoặc một khối tính toán quá lớn so với một máy thành các phần nhỏ hơn và phân tán lên nhiều máy. Còn gọi là *partitioning*. Xem [Chương 7](/ch7#ch_sharding).

<a id="百分位percentile"></a>

### phân vị (percentile)

Cách mô tả phân bố giá trị bằng việc đếm bao nhiêu giá trị cao hơn hoặc thấp hơn một ngưỡng. Ví dụ, thời gian phản hồi phân vị 95 trong một khoảng thời gian là *t* nghĩa là 95% yêu cầu hoàn tất trong chưa đầy *t* và 5% mất lâu hơn. Xem “[Mô tả hiệu năng](/ch2#sec_introduction_percentiles)”.

### khóa chính (primary key)

Giá trị (thường là số hoặc chuỗi) định danh duy nhất một bản ghi. Trong nhiều ứng dụng, khóa chính do hệ thống sinh khi tạo bản ghi (tuần tự hoặc ngẫu nhiên) chứ không do người dùng tự đặt. Xem thêm *secondary index*.

<a id="法定票数quorum"></a>

### quorum

Số node tối thiểu phải bỏ phiếu cho một thao tác thì thao tác đó mới được coi là thành công. Xem “[Đọc và ghi quorum](/ch6#sec_replication_quorum_condition)”.

### cân bằng lại (rebalance)

Di chuyển dữ liệu hoặc dịch vụ từ node này sang node khác để phân bổ tải đồng đều. Xem “[Sharding dữ liệu khóa-giá trị](/ch7#sec_sharding_key_value)”.

### sao chép (replication)

Lưu cùng một dữ liệu trên nhiều node (các *replica*) để dữ liệu vẫn truy cập được khi một số node không liên lạc được. Xem [Chương 6](/ch6#ch_replication).

### schema

Mô tả cấu trúc của dữ liệu, gồm các trường và kiểu dữ liệu. Việc dữ liệu có khớp schema hay không có thể được kiểm tra ở nhiều thời điểm trong vòng đời dữ liệu (xem “[Tính linh hoạt của schema trong mô hình tài liệu](/ch3#sec_datamodels_schema_flexibility)”), và schema cũng có thể thay đổi theo thời gian (xem [Chương 5](/ch5#ch_encoding)).

### chỉ mục phụ (secondary index)

Cấu trúc bổ sung được duy trì song song với kho lưu trữ chính, cho phép tìm hiệu quả các bản ghi thỏa một loại điều kiện nào đó. Xem “[Chỉ mục nhiều cột và chỉ mục phụ](/ch4#sec_storage_index_multicolumn)” và “[Sharding và chỉ mục phụ](/ch7#sec_sharding_secondary_indexes)”.

### serializable

Một bảo đảm *cô lập*: khi nhiều giao dịch chạy đồng thời, kết quả giống như chúng được thực thi lần lượt từng giao dịch theo một thứ tự tuần tự nào đó. Xem “[Serializable](/ch8#sec_transactions_serializability)”.

### shared-nothing

Kiến trúc trong đó các node độc lập (mỗi node có CPU, bộ nhớ và đĩa riêng) nối với nhau qua mạng thông thường; đối lập với kiến trúc chia sẻ bộ nhớ hoặc chia sẻ đĩa. Xem “[Kiến trúc chia sẻ bộ nhớ, chia sẻ đĩa và shared-nothing](/ch2#sec_introduction_shared_nothing)”.

### lệch tải (skew)

1. Tải không đều giữa các shard: một số shard có rất nhiều yêu cầu hoặc dữ liệu, số khác thì rất ít. Còn gọi là *hot spot*. Xem “[Khối lượng công việc lệch và giảm nhẹ hot spot](/ch7#sec_sharding_skew)”.
2. Một dị thường về thời gian khiến các sự kiện xuất hiện theo thứ tự không tuần tự, ngoài dự kiến. Xem *read skew* trong “[Snapshot isolation và repeatable read](/ch8#sec_transactions_snapshot_isolation)”, *write skew* trong “[Write skew và phantom](/ch8#sec_transactions_write_skew)”, và *clock skew* trong “[Timestamp để sắp xếp sự kiện](/ch9#sec_distributed_lww)”.

### split brain

Tình huống hai node cùng lúc tin rằng mình là leader, có thể phá vỡ các bảo đảm của hệ thống. Xem “[Xử lý sự cố node](/ch6#sec_replication_failover)” và “[Nguyên tắc đa số](/ch9#sec_distributed_majority)”.

### thủ tục lưu trữ (stored procedure)

Cách mã hóa logic của giao dịch để nó được thực thi hoàn toàn trên máy chủ cơ sở dữ liệu, không cần qua lại với client trong lúc giao dịch chạy. Xem “[Thực thi tuần tự thực sự](/ch8#sec_transactions_serial)”.

### xử lý luồng (stream process)

Phép tính chạy liên tục, nhận vào một luồng sự kiện không bao giờ kết thúc và suy ra kết quả từ đó. Xem [Chương 12](/ch12#ch_stream).

### đồng bộ (synchronous)

Trái nghĩa với *bất đồng bộ* (*asynchronous*).

<a id="权威记录系统system-of-record"></a>

### hệ thống ghi nhận gốc (system of record)

Hệ thống giữ phiên bản chính, có thẩm quyền của một loại dữ liệu, còn gọi là *nguồn chân lý* (*source of truth*). Mọi thay đổi được ghi vào đây trước, và các tập dữ liệu khác có thể được dẫn xuất từ nó. Xem “[Hệ thống ghi nhận gốc và dữ liệu dẫn xuất](/ch1#sec_introduction_derived)”.

### timeout

Một trong những cách đơn giản nhất để phát hiện sự cố: coi là lỗi nếu không nhận được phản hồi trong một khoảng thời gian nhất định. Tuy nhiên ta không thể biết nguyên nhân là node ở xa gặp sự cố hay mạng có vấn đề. Xem “[Timeout và độ trễ không giới hạn](/ch9#sec_distributed_queueing)”.

### thứ tự toàn phần (total order)

Cách so sánh (ví dụ timestamp) cho phép luôn xác định được trong hai thứ cái nào lớn hơn, cái nào nhỏ hơn. Nếu có những phần tử không so sánh được với nhau thì gọi là *partial order* (thứ tự bán phần).

### giao dịch (transaction)

Gom nhiều thao tác đọc và ghi thành một đơn vị logic, nhằm đơn giản hóa việc xử lý lỗi và các vấn đề đồng thời. Xem [Chương 8](/ch8#ch_transactions).

### commit hai pha (two-phase commit, 2PC)

Thuật toán bảo đảm nhiều node cơ sở dữ liệu hoặc cùng commit *nguyên tử* (*atomically*) một giao dịch, hoặc cùng hủy nó. Xem “[Commit hai pha (2PC)](/ch8#sec_transactions_2pc)”.

### khóa hai pha (two-phase locking, 2PL)

Thuật toán hiện thực *cô lập serializable*: giao dịch khóa mọi dữ liệu nó đọc hoặc ghi và giữ khóa đến khi giao dịch kết thúc. Xem “[Khóa hai pha (2PL)](/ch8#sec_transactions_2pl)”.

### không giới hạn (unbounded)

Không có giới hạn trên hay kích thước đã biết. Trái nghĩa với *có giới hạn* (*bounded*).
