# Feature Specification: Dịch các mục còn lại

**Feature Branch**: `017-translate-remaining-pages`

**Created**: 2026-11-30

**Status**: Draft

**Input**: User description: "Tiếp theo, dịch các mục còn lại."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Người đọc đọc được các trang cuối sách bằng tiếng Việt (Priority: P1)

Người đọc là dân IT/DEV mở các trang còn lại — `glossary` (Thuật ngữ), `colophon` (Lời kết), `indexes` (Chỉ mục), `contrib` (Người đóng góp) — và đọc toàn bộ bằng tiếng Việt tự nhiên, không còn chữ Hán. Trang `terms` (Bảng thuật ngữ Anh–Việt) được xuất bản để người đọc tra cứu.

**Why this priority**: Chương 1–14, lời nói đầu và ba phần đã dịch; đây là các trang nháp cuối cùng, nên site chưa thể coi là hoàn chỉnh.

**Independent Test**: Build xuất bản, mở từng trang trong năm trang trên; không gặp đoạn tiếng Trung, không link gãy, và không trang nào còn bị ẩn do cờ nháp.

**Acceptance Scenarios**:

1. **Given** năm trang đã dịch và xuất bản, **When** người đọc mở từng trang, **Then** toàn bộ văn bản hiển thị (tiêu đề, mô tả, tên mục chỉ mục, ghi chú) là tiếng Việt.
2. **Given** một mục trong `indexes` trỏ tới mục của một chương, **When** người đọc bấm vào, **Then** đến đúng vị trí và nhãn hiển thị khớp tên mục đó trong chương (bản vi).
3. **Given** một trang còn nháp, **When** build xuất bản, **Then** trang không lộ ra; chỉ lộ khi dịch xong và bỏ cờ nháp.

---

### User Story 2 - Thuật ngữ ghi dạng *thuật ngữ* (*english term*) (Priority: P1)

Ở lần đầu một thuật ngữ kỹ thuật xuất hiện trong trang, người đọc thấy bản Việt in nghiêng kèm term tiếng Anh gốc trong ngoặc ASCII, in nghiêng: `*độ trễ* (*latency*)`. Với `glossary`, mỗi mục giữ term tiếng Anh ở tiêu đề kèm bản Việt, và bản Việt khớp bảng thuật ngữ chung. Với `indexes`, mỗi mục chỉ mục dùng cùng bản Việt như trong các chương.

**Why this priority**: Yêu cầu trọng tâm của người dùng và Nguyên tắc III của constitution; các trang này là nơi người đọc tra thuật ngữ nhiều nhất.

**Independent Test**: `python3 bin/glossary-vi.py check` qua (và `--release` qua); mọi cặp khớp bảng thuật ngữ.

**Acceptance Scenarios**:

1. **Given** thuật ngữ kỹ thuật xuất hiện lần đầu trong một trang, **When** người đọc gặp nó, **Then** thấy `*thuật ngữ* (*english term*)`, bản Việt khớp bảng.
2. **Given** một thuật ngữ có trong `glossary`, `indexes` và các chương, **When** so sánh, **Then** cùng một bản dịch ở cả ba nơi.
3. **Given** thuật ngữ chưa có trong bảng, **When** người dịch cần dùng, **Then** thêm vào bảng trước rồi mới dùng.

---

### User Story 3 - Cấu trúc tương đương bản zh và qua kiểm tra tự động (Priority: P2)

Người bảo trì chạy kiểm tra và nhận kết quả sạch: cấu trúc 1:1 với bản zh, build và kiểm tra link thành công, cổng xuất bản của bảng thuật ngữ qua.

**Why this priority**: Nguyên tắc II và IV của constitution; cho phép đồng bộ khi upstream đổi.

**Independent Test**: `make vi-check` và `make vi-release-check` đều qua.

**Acceptance Scenarios**:

1. **Given** các trang đã dịch, **When** chạy kiểm tra cấu trúc, **Then** số heading bằng bản zh; ID, anchor, URL không đổi.
2. **Given** bản dịch dùng thuật ngữ khác bảng, **When** chạy kiểm tra thuật ngữ, **Then** bị chặn kèm chỉ rõ vị trí.
3. **Given** toàn bộ trang đã bỏ cờ nháp, **When** chạy cổng xuất bản, **Then** không còn trang nháp hay thuật ngữ `todo` bị chặn.

---

### Edge Cases

- `indexes` (3545 dòng) là chỉ mục theo thuật ngữ của bản zh; mục được sắp theo chữ cái đầu của term tiếng Anh. Khi dịch sang tiếng Việt, thứ tự trong cùng một nhóm chữ cái có thể không còn đúng theo bảng chữ cái — chỉ giữ nhóm chữ cái và cấu trúc lồng nhau như bản zh, không sắp xếp lại.
- Nhãn link trong `indexes` và `glossary` là tên mục của chương; nhãn tiếng Việt phải khớp tiêu đề mục bản vi, còn đích link (`/chN#anchor`) giữ nguyên.
- `contrib` và `colophon` chứa thông tin người dịch bản Trung và các link GitHub của upstream; giữ nguyên tên người, tài khoản và URL, chỉ dịch phần văn bản. Link repo trỏ về fork theo quy ước hiện có của `check-vi.py` (ngoại lệ `contrib`).
- `colophon` có ảnh từ URL ngoài và tên khoa học (*Sus scrofa cristatus*) — giữ nguyên.
- Thuật ngữ không có bản dịch phổ biến (tên sản phẩm, viết tắt như ACID, SLA, p99) → giữ nguyên tiếng Anh.
- Mục `glossary` có ghi chú tham chiếu chéo kiểu `另见 *isolation*` → dịch phần chữ, giữ nguyên term tiếng Anh in nghiêng.
- Giá trị front matter chứa `: ` không có ngoặc → bọc ngoặc kép hoặc dùng `—`.
- Ngoặc full-width `（ ）` quanh term trong zh → chuyển thành ngoặc ASCII.
- Bảng thuật ngữ `terms` không có bản zh tương ứng (trang riêng của bản Việt), nên không đối chiếu cấu trúc với zh.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Toàn bộ văn bản của `glossary`, `colophon`, `indexes`, `contrib` MUST được dịch sang tiếng Việt; không còn ký tự Hán ngoài URL/tên riêng.
- **FR-002**: Ở lần xuất hiện đầu của mỗi thuật ngữ kỹ thuật trong từng trang, văn bản MUST ghi `*thuật ngữ* (*english term*)` với ngoặc ASCII; các lần sau chỉ dùng tiếng Việt, trừ mục `show_en`. Riêng `glossary`, mỗi mục MUST ghi rõ term tiếng Anh.
- **FR-003**: Mọi thuật ngữ dùng MUST khớp bảng chung `data/glossary/vi.toml`; term mới MUST được thêm vào bảng trước khi dùng. Cùng một term MUST có cùng bản dịch trong `glossary`, `indexes` và các chương.
- **FR-004**: Thuật ngữ không có bản dịch phổ biến MUST giữ nguyên tiếng Anh theo chính sách của bảng.
- **FR-005**: Cấu trúc MUST tương đương 1:1 với bản zh: heading bằng nhau; anchor/ID, đích link, URL giữ nguyên; chỉ dịch text hiển thị. Nhãn link tới mục chương MUST khớp tiêu đề mục trong bản vi.
- **FR-006**: Front matter MUST giữ nguyên `translationKey`, `weight`, `book_kind` và các khóa bất biến khác; chỉ `title` là tiếng Việt, khớp dữ liệu trang chủ và menu.
- **FR-007**: Nội dung MUST trung thành với nguồn, không thêm/bớt/diễn giải lại; ghi chú của người dịch phải đánh dấu rõ. Thông tin ghi công người dịch và người bảo trì của upstream MUST được giữ.
- **FR-008**: Trang `terms` MUST được xuất bản khi cổng `glossary-vi.py check --release` qua.
- **FR-009**: Khi dịch xong, mỗi trang MUST bỏ cờ nháp và qua kiểm tra tự động (cấu trúc, thuật ngữ, build, link) không lỗi.
- **FR-010**: Văn phong MUST là tiếng Việt tự nhiên, không dịch word-by-word từ tiếng Trung.

### Key Entities

- **Trang nội dung** (`glossary`, `colophon`, `indexes`, `contrib`, `terms`): văn bản, mục chỉ mục, link tham chiếu; trạng thái nháp/đã xuất bản.
- **Mục thuật ngữ**: cặp Anh–Việt trong bảng chung, có thể kèm `show_en` và ghi chú ngữ cảnh.
- **Mục chỉ mục**: nhãn term, mục con lồng nhau, danh sách link tới mục chương.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% đoạn văn của năm trang hiển thị bằng tiếng Việt; 0 ký tự Hán ngoài URL, tên riêng, anchor upstream và các trích dẫn nguyên văn (ví dụ chỗ chữ được sửa trong tiêu đề issue/PR ở `contrib`).
- **SC-002**: 100% thuật ngữ ở lần đầu trong mỗi trang có dạng `*thuật ngữ* (*english term*)` và khớp bảng, 0 cảnh báo `show-en` (kiểm tự động).
- **SC-003**: 0 chênh lệch cấu trúc so với bản zh và 0 link gãy khi build.
- **SC-004**: Bộ kiểm tra của dự án và cổng xuất bản (`make vi-check`, `make vi-release-check`) chạy sạch; 0 trang còn cờ nháp.
- **SC-005**: Lấy mẫu 10 mục `indexes`, người đọc bấm link tới đúng mục chương ở 10/10 trường hợp.

## Assumptions

- "Các mục còn lại" là các trang còn cờ nháp trong `content/vi/`: `glossary`, `colophon`, `indexes`, `contrib` và `terms`. Mọi trang khác đã xuất bản.
- Nguồn dịch là `content/zh/<trang>.md` (đang là bản sao nháp ở `content/vi/`), đối chiếu `content/en/` khi mơ hồ; riêng `terms` không có nguồn zh.
- `contrib`: dịch văn bản, giữ nguyên ghi công và link của upstream; không tự thêm tên người dịch tiếng Việt — nếu cần thì người dùng bổ sung sau.
- `indexes`: không sắp xếp lại theo thứ tự chữ cái tiếng Việt; giữ thứ tự và nhóm chữ cái của bản zh.
- Bảng thuật ngữ đã điền cho ch1–14 (feature 002) và `glossary-vi.py check --release` đang qua; chỉ bổ sung term còn thiếu.
- Tên tiếng Việt của các trang đã có sẵn ở `title` trong front matter bản vi; giữ nguyên.
- Hình ảnh và URL ngoài dùng lại nguyên của upstream.
