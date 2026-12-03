# TravelGo – Main User Flow theo Actor

- **Tài liệu:** Main User Flow / Luồng nghiệp vụ tổng thể
- **Phiên bản:** 1.0 – Bản đề xuất BA
- **Trạng thái:** Proposed – cần PO rà soát và xác nhận
- **Nguồn nền:** `docs/ba/BA_TRAVELGO_TIENg_VIET.md`
- **Mục đích:** Mô tả luồng chính theo từng Actor, xác định điểm vào/ra, nhánh thay thế và liên kết sang các luồng chi tiết, User Story và Use Case.

> Đây là mô hình nghiệp vụ đề xuất dựa trên tài liệu BA hiện có. Những quy tắc chưa được PO chốt được ghi là cần xác nhận; sơ đồ không hàm ý các tích hợp đặt phòng/thanh toán đã sẵn sàng.

## 1. Actor và luồng chính

| Actor | Mục tiêu | Luồng chính |
|---|---|---|
| Guest | Khám phá TravelGo trước khi đăng nhập | Mở app → Khám phá/tìm địa điểm → Xem chi tiết → Đăng ký/Đăng nhập khi cần lưu hoặc tạo chuyến |
| User / Member | Tham gia chuyến và phối hợp kế hoạch | Đăng nhập → Nhận lời mời hoặc mở chuyến được cấp quyền → Xem kế hoạch → Tìm/đề xuất địa điểm → Bình chọn → Xem lịch trình và thông tin quỹ được phép xem |
| Organizer | Tổ chức chuyến đi từ đầu đến cuối | Đăng nhập → Tạo chuyến → Thiết lập thông tin → Mời thành viên → Lập lịch trình → Tạo bình chọn → Chốt kế hoạch → Thiết lập ngân sách/quỹ → Ghi nhận góp/chi → Theo dõi chuyến → Quyết toán → Hoàn tất |
| Editor | Hỗ trợ cập nhật kế hoạch | Đăng nhập → Mở chuyến được cấp quyền → Thêm/sửa/sắp xếp hoạt động → Lưu thay đổi → Thành viên xem cập nhật |
| Admin | Quản trị nền tảng | Đăng nhập Admin → Kiểm tra quyền → Dashboard → Quản lý người dùng/nội dung/nhà cung cấp/báo cáo → Thực hiện thao tác được cấp quyền → Ghi audit log → Đăng xuất |
| AI Agent | Hỗ trợ người dùng lên kế hoạch | Nhận đầu vào → Kiểm tra dữ liệu/ràng buộc → Tạo bản nháp và thông tin nguồn/độ tin cậy → Người dùng xem/sửa/từ chối → Chỉ lưu sau xác nhận |

## 2. Main Flow – Organizer tạo và điều phối chuyến đi

### 2.1 Luồng thành công

1. Organizer mở TravelGo.
2. Đăng nhập hoặc đăng ký tài khoản.
3. Chọn **Tạo chuyến đi**.
4. Nhập tên chuyến, điểm đến, ngày bắt đầu/kết thúc và ngân sách dự kiến (nếu có).
5. Hệ thống kiểm tra dữ liệu:
   - Tên chuyến hợp lệ.
   - Ngày kết thúc không trước ngày bắt đầu.
6. Hệ thống tạo chuyến và gán người tạo vai trò Organizer.
7. Organizer mời thành viên; người được mời chấp nhận lời mời.
8. Organizer/Editor tạo lịch trình theo ngày, tìm và thêm địa điểm hoặc hoạt động thủ công.
9. Thành viên đề xuất địa điểm và tham gia bình chọn nếu có.
10. Organizer xem kết quả và xác nhận kế hoạch.
11. Organizer thiết lập ngân sách/quỹ và mức góp theo quy tắc đã được PO duyệt.
12. Trong quá trình chuẩn bị và chuyến đi, Organizer/ người có quyền ghi nhận khoản góp và khoản chi.
13. Hệ thống cập nhật tổng góp, tổng chi, phần chia và số dư/công nợ theo dữ liệu đã xác nhận.
14. Sau chuyến đi, Organizer xem báo cáo quyết toán.
15. Hoàn tất chuyến; thành viên có thể lưu nhật ký/ảnh nếu chức năng đã được bật.

### 2.2 Nhánh lỗi và ngoại lệ

- Nếu ngày kết thúc trước ngày bắt đầu: hệ thống báo lỗi, không tạo chuyến.
- Nếu người dùng chưa đăng nhập: chuyển sang đăng nhập/đăng ký; sau thành công quay lại thao tác dự định nếu phiên còn hợp lệ.
- Nếu mời thành viên thất bại: hiển thị trạng thái lỗi và cho phép gửi lại/thu hồi theo quyền.
- Nếu người dùng không có quyền sửa chuyến/lịch trình/quỹ: từ chối thao tác ở máy chủ.
- Nếu nguồn địa điểm không trả kết quả: hiển thị trạng thái không có dữ liệu; không tự bịa địa điểm/giá/đánh giá.
- Nếu AI lỗi hoặc hết hạn mức: cho phép tiếp tục lập lịch thủ công.
- Nếu khoản góp chưa xác minh: không cộng vào số dư quỹ đã nhận.
- Nếu giao dịch/đặt dịch vụ có trạng thái không rõ: hiển thị đang xác minh và đối soát trước khi thử lại.
- Quy tắc tiền dư/thiếu, thành viên vào/rời nhóm và Organizer có phải góp hay không: **CẦN PO XÁC NHẬN**.

### 2.3 Activity Diagram – Organizer

```mermaid
flowchart TD
    A([Start]) --> B[Open TravelGo]
    B --> C{Logged in?}
    C -- No --> D[Register / Login]
    D --> E[Create trip]
    C -- Yes --> E
    E --> F[Enter trip details]
    F --> G{Dates and data valid?}
    G -- No --> H[Show validation errors]
    H --> F
    G -- Yes --> I[Create trip and assign Organizer]
    I --> J[Invite members]
    J --> K[Members accept invitations]
    K --> L[Build itinerary by day]
    L --> M[Search / add places and activities]
    M --> N[Suggest and vote]
    N --> O[Organizer confirms plan]
    O --> P[Set budget and fund rules]
    P --> Q[Record contributions and expenses]
    Q --> R[Calculate shares and balances]
    R --> S[Execute trip and update expenses]
    S --> T[Review settlement report]
    T --> U[Close trip / optional journal]
    U --> V([End])
```

## 3. Main Flow – Member tham gia chuyến đi

1. Member đăng nhập TravelGo.
2. Mở lời mời hoặc chuyến đi được chia sẻ.
3. Hệ thống kiểm tra lời mời/quyền truy cập còn hiệu lực.
4. Member chấp nhận lời mời nếu cần.
5. Member xem thông tin chuyến, lịch trình, ngân sách và thông tin quỹ trong phạm vi quyền.
6. Member tìm/đề xuất địa điểm, bình chọn hoặc gửi góp ý.
7. Member theo dõi thay đổi lịch trình và thông báo.
8. Member xem nghĩa vụ góp, khoản chi được phân bổ và số dư cá nhân nếu được phép.
9. Trong chuyến đi, Member xem lịch trình và cập nhật thông tin/chi phí theo quyền được cấp.
10. Sau chuyến đi, Member xem kết quả quyết toán và lưu nhật ký nếu chức năng có sẵn.

### Activity Diagram – Member

```mermaid
flowchart TD
    A([Start]) --> B[Login]
    B --> C[Open invitation / shared trip]
    C --> D{Access valid?}
    D -- No --> E[Show access error]
    E --> Z([End])
    D -- Yes --> F[Accept invitation if required]
    F --> G[View trip and itinerary]
    G --> H[Suggest place / vote / comment]
    H --> I[View updates and notifications]
    I --> J[View permitted fund and expense details]
    J --> K[Follow itinerary during trip]
    K --> L[Review settlement / optional journal]
    L --> Z
```

## 4. Main Flow – Guest khám phá

1. Guest mở TravelGo.
2. Xem trang khám phá.
3. Tìm điểm đến, địa điểm, nhà hàng, quán ăn, cà phê hoặc hoạt động.
4. Lọc kết quả theo tiêu chí mà nguồn dữ liệu hỗ trợ.
5. Mở chi tiết để xem thông tin, ảnh, bản đồ, nguồn và thời điểm cập nhật.
6. Guest có thể tiếp tục khám phá hoặc chọn đăng ký/đăng nhập để lưu yêu thích/tạo chuyến.
7. Hệ thống không được yêu cầu đăng nhập cho thao tác khám phá công khai trừ khi PO/thiết kế quyết định khác.

### Activity Diagram – Guest

```mermaid
flowchart TD
    A([Start]) --> B[Open TravelGo]
    B --> C[Explore / Search]
    C --> D[Filter results]
    D --> E[View place details and source]
    E --> F{Need saved or trip features?}
    F -- No --> C
    F -- Yes --> G[Register / Login]
    G --> H[Save favorite / Create trip]
    H --> Z([End])
```

## 5. Main Flow – AI tạo lịch trình nháp

1. Người dùng mở tính năng AI Planning.
2. Nhập điểm đến, ngày đi, ngân sách, số người, sở thích và ràng buộc.
3. Hệ thống xác thực dữ liệu đầu vào và quyền truy cập ngữ cảnh chuyến.
4. AI tạo lịch trình nháp; dữ liệu bên ngoài phải có nguồn/thời điểm hoặc được đánh dấu chưa xác minh.
5. TravelGo hiển thị bản nháp, cảnh báo và thông tin có thể cần kiểm tra.
6. Người dùng xem, sửa, tạo lại hoặc từ chối bản nháp.
7. Chỉ khi người dùng xác nhận, hệ thống mới lưu lịch trình vào chuyến.
8. Nếu AI lỗi/hết hạn mức, người dùng tiếp tục lập lịch thủ công.

### Activity Diagram – AI Planning

```mermaid
flowchart TD
    A([Start]) --> B[Enter destination, dates, budget, preferences]
    B --> C{Input valid and authorized?}
    C -- No --> D[Show validation / permission error]
    D --> B
    C -- Yes --> E[Request AI draft]
    E --> F{AI response available?}
    F -- No --> G[Show failure; offer manual planning]
    G --> Z([End])
    F -- Yes --> H[Display draft, sources and warnings]
    H --> I{User accepts?}
    I -- Edit --> J[Edit draft]
    J --> H
    I -- Reject --> Z
    I -- Accept --> K[Save itinerary to trip]
    K --> Z
```

## 6. Main Flow – Admin

1. Admin đăng nhập vào Admin Web.
2. Hệ thống xác minh danh tính và quyền quản trị.
3. Admin mở Dashboard.
4. Chọn module: tài khoản, nội dung, danh mục, nhà cung cấp, đặt phòng/thanh toán hoặc báo cáo.
5. Hệ thống kiểm tra quyền đối với thao tác cụ thể.
6. Admin thực hiện thao tác được cấp quyền.
7. Hệ thống lưu audit log gồm người thao tác, hành động, đối tượng, thời gian, lý do và kết quả.
8. Admin xem kết quả hoặc lỗi, sau đó đăng xuất.

### Activity Diagram – Admin

```mermaid
flowchart TD
    A([Start]) --> B[Admin login]
    B --> C{Authentication and role valid?}
    C -- No --> D[Reject access]
    D --> Z([End])
    C -- Yes --> E[Open dashboard]
    E --> F[Select admin module]
    F --> G{Permission for action?}
    G -- No --> H[Reject and log denied action]
    H --> F
    G -- Yes --> I[Perform admin action]
    I --> J[Write audit log]
    J --> K[Show result]
    K --> F
```

## 7. Flow tài chính rút gọn

```mermaid
flowchart TD
    A([Start]) --> B[Organizer configures trip budget / fund]
    B --> C[Set contribution rules and eligible members]
    C --> D[Members contribute]
    D --> E{Contribution verified?}
    E -- No --> F[Mark pending; do not count as received]
    F --> D
    E -- Yes --> G[Record confirmed contribution]
    G --> H[Organizer records expense]
    H --> I[Select payer, category, participants and split method]
    I --> J{Allocation sum equals expense?}
    J -- No --> K[Correct allocation]
    K --> I
    J -- Yes --> L[Update ledger and member balances]
    L --> M[Review settlement]
    M --> N{Surplus / deficit policy approved?}
    N -- No --> O[Show unresolved balance; ask Organizer/PO]
    N -- Yes --> P[Apply approved settlement rule]
    O --> Q([End])
    P --> Q
```

> Không mô tả chuyển khoản/hoàn tiền tự động là khả năng đã có. Luồng tích hợp thực tế phụ thuộc nhà cung cấp, đối soát và phê duyệt pháp lý.

## 8. Liên kết với Use Cases và User Stories

| Flow | Use Case liên quan | User Story đề xuất |
|---|---|---|
| Organizer tạo chuyến | UC-01 Create Trip | US-02 Tạo/sửa chuyến |
| Mời thành viên | UC-04 Invite Member | US-03 Mời và phân quyền |
| Khám phá địa điểm | UC-03 Discover Place | US-05 Tìm địa điểm, US-06 Xem nguồn/lưu yêu thích |
| Lập lịch trình | UC-02 Manage Itinerary | US-07 Lập lịch trình |
| Bình chọn | UC-05 Group Voting | US-08 Bình chọn |
| Quỹ và khoản chi | UC-06, UC-07, UC-08 | US-09 đến US-12 |
| AI Planning | UC-09 AI Itinerary Draft | US-13 Tạo/chỉnh sửa bản nháp AI |
| Đặt phòng | UC-10, UC-11 | US-21 đến US-24 |
| Admin | UC-15 Admin Management | US Admin – cần phân rã backlog |
| Nhật ký/ngoại tuyến/vị trí | UC-13, UC-14 | US-28 đến US-31 |

## 9. Câu hỏi cần PO xác nhận

1. Guest có thể xem toàn bộ nội dung khám phá mà không đăng nhập không?
2. Organizer có phải thành viên góp quỹ như những người khác không?
3. Member được phép thêm/sửa lịch trình hay chỉ đề xuất/bình chọn?
4. Editor có quyền mời thành viên và quản lý quỹ không?
5. Thành viên mới/rời nhóm được tính góp và chia chi phí thế nào?
6. Chi phí chia đều toàn bộ thành viên hay chỉ những người tham gia khoản chi?
7. Tiền dư/thiếu cuối chuyến xử lý theo quy tắc nào?
8. Đặt phòng MVP là liên kết ngoài hay tích hợp trong ứng dụng?
9. Các thao tác Admin nhạy cảm nào cần phê duyệt kép?
10. AI được phép sử dụng dữ liệu chuyến và dữ liệu thành viên nào?

## 10. Definition of Ready cho Flow

- Actor và mục tiêu được xác định.
- Điểm bắt đầu/kết thúc rõ.
- Luồng thành công và nhánh lỗi chính được mô tả.
- Quyền truy cập và dữ liệu liên quan được xác định.
- Business Rules và câu hỏi chưa quyết định được đánh dấu.
- Có liên kết sang Use Case, User Story và Acceptance Criteria.
- PO/nhóm xác nhận trước khi dùng làm đặc tả triển khai.

## 11. Tài liệu liên quan

- `docs/ba/BA_TRAVELGO_TIENg_VIET.md` – Bộ tài liệu BA nền
- `docs/ba/11_product_backlog_sprint1.md` – Backlog đề xuất
- `docs/ba/05_use_cases_and_flows.md` – Use Case/Flow bản cũ, cần rà soát đồng bộ với tài liệu này
- `docs/ba/07_acceptance_criteria.md` – Acceptance Criteria
- `docs/ba/14_glossary_and_open_questions.md` – Glossary và câu hỏi nghiệp vụ
