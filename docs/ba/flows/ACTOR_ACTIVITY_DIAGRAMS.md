# TravelGo – Activity Diagram theo Actor

- **Tài liệu:** Actor Activity Diagrams
- **Phiên bản:** 1.0 – Đề xuất BA
- **Trạng thái:** Proposed – cần PO rà soát
- **Tài liệu tổng thể:** [MAIN_USER_FLOW.md](./MAIN_USER_FLOW.md)
- **Cơ sở:** Use Case & Business Flows, Roles, Group Fund & Settlement, AI Travel Assistant, Booking Requirements trong bộ BA hiện tại.

> Các sơ đồ biểu diễn hành vi nghiệp vụ đề xuất, không xác nhận rằng mọi chức năng/đối tác đã được triển khai. Quy tắc chưa chốt được đánh dấu TBD / CẦN PO XÁC NHẬN.

## 1. Guest – Khám phá địa điểm

**Mục tiêu:** Tìm hiểu điểm đến/địa điểm công khai và chỉ đăng nhập khi cần chức năng cá nhân hoặc chuyến đi.

**Main path:** Mở ứng dụng → khám phá/tìm kiếm → lọc → xem chi tiết và nguồn dữ liệu → tiếp tục khám phá hoặc đăng nhập để lưu/tạo chuyến.

```mermaid
flowchart TD
    A([Start]) --> B[Open TravelGo]
    B --> C[Open Explore]
    C --> D[Enter destination, keyword or category]
    D --> E[Search and apply supported filters]
    E --> F{Results available?}
    F -- No --> G[Show empty state and allow query change]
    G --> D
    F -- Yes --> H[Show results with source and freshness]
    H --> I[Open place details]
    I --> J{Need personal / trip feature?}
    J -- No --> C
    J -- Yes --> K[Register or login]
    K --> L{Authentication successful?}
    L -- No --> M[Show error / retry]
    M --> K
    L -- Yes --> N[Save favorite or start trip]
    N --> Z([End])
```

**Alternate / exception**
- Nguồn dữ liệu lỗi hoặc stale: thông báo trạng thái; không tự bịa giá, giờ mở cửa, đánh giá hay tình trạng hoạt động.
- Guest chọn tính năng yêu cầu tài khoản: chuyển đăng nhập/đăng ký; cần xác nhận cơ chế quay lại thao tác trước đó.

## 2. User / Member – Tham gia và cộng tác trong chuyến

**Mục tiêu:** Truy cập chuyến được mời/chia sẻ, xem nội dung theo quyền và tham gia đóng góp.

```mermaid
flowchart TD
    A([Start]) --> B[Login or register]
    B --> C[Open invitation or trip link]
    C --> D{Invitation / access valid?}
    D -- No --> E[Show invalid, expired or denied state]
    E --> Z([End])
    D -- Yes --> F{Membership active?}
    F -- No --> G[Accept invitation]
    G --> H[Create membership with assigned role]
    F -- Yes --> H
    H --> I[View trip details and itinerary]
    I --> J[Suggest place / comment / vote]
    J --> K[Receive and review trip updates]
    K --> L[View permitted fund obligation and expense summary]
    L --> M[Follow itinerary during trip]
    M --> N[Review settlement and optional journal]
    N --> Z
```

**Alternate / exception**
- Link hết hạn, lời mời bị thu hồi hoặc người dùng không có quyền: từ chối truy cập.
- Member chỉ được chỉnh sửa nội dung theo role; quyền Member tự sửa itinerary là **CẦN PO XÁC NHẬN**.
- Dữ liệu quỹ chỉ hiển thị trong phạm vi quyền; Member không được sửa ledger theo baseline hiện tại.

## 3. Organizer – Tạo và điều phối chuyến đi

**Mục tiêu:** Tạo trip, mời nhóm, chuẩn bị kế hoạch, quản lý quỹ/chi phí và rà soát quyết toán.

```mermaid
flowchart TD
    A([Start]) --> B[Login]
    B --> C[Select Create Trip]
    C --> D[Enter name, destination, dates, currency and optional budget]
    D --> E{Input valid?}
    E -- No --> F[Show validation messages]
    F --> D
    E -- Yes --> G[Create trip and assign Organizer]
    G --> H[Invite members]
    H --> I[Members accept / invitation status updates]
    I --> J[Build itinerary by day]
    J --> K[Search, select or manually add places / activities]
    K --> L[Collect suggestions and votes]
    L --> M[Review and confirm trip plan]
    M --> N[Configure budget and fund rules]
    N --> O[Record / verify contributions]
    O --> P[Record expenses and participants]
    P --> Q[Calculate shares, balances and ledger]
    Q --> R[Execute trip and update actual expenses]
    R --> S[Review settlement report]
    S --> T{PO-approved surplus / deficit rule available?}
    T -- No --> U[Keep unresolved amount visible; request decision]
    T -- Yes --> V[Apply approved settlement policy]
    U --> W[Close trip after review]
    V --> W
    W --> X[Optional journal / archive]
    X --> Z([End])
```

**Alternate / exception**
- Invalid dates/data: block trip creation until corrected.
- Invitation failure: show status; Organizer can retry or revoke if authorized.
- Unauthorized update: server rejects action.
- Pending contributions excluded from confirmed fund balance.
- Unknown booking/payment status: reconcile before retry to prevent duplicate.
- Organizer contribution, members joining/leaving, over/underfunding and surplus/deficit treatment: **CẦN PO XÁC NHẬN**.

## 4. Editor – Cập nhật lịch trình

**Mục tiêu:** Hỗ trợ Organizer chỉnh sửa nội dung lịch trình trong quyền được cấp.

```mermaid
flowchart TD
    A([Start]) --> B[Login]
    B --> C[Open trip]
    C --> D{Editor role and trip access valid?}
    D -- No --> E[Reject action]
    E --> Z([End])
    D -- Yes --> F[Select trip day]
    F --> G[Add / edit / reorder itinerary item]
    G --> H[Validate date, time and required fields]
    H --> I{Valid?}
    I -- No --> J[Show validation errors]
    J --> G
    I -- Yes --> K[Save changes]
    K --> L[Update itinerary and audit / revision history if required]
    L --> M[Notify affected members according to preference]
    M --> Z
```

**Quyền Editor:** Baseline cho phép chỉnh itinerary; quyền mời member, quản lý quỹ, chốt booking hoặc quyết toán mặc định không cấp. Mở rộng quyền cần PO xác nhận.

## 5. AI Agent – Tạo lịch trình nháp

**Mục tiêu:** Sinh bản nháp có thể chỉnh sửa, AI chỉ tư vấn và không tự ghi dữ liệu hoặc thực hiện booking/payment.

```mermaid
flowchart TD
    A([Start]) --> B[User opens AI planning]
    B --> C[Enter destination, dates, budget, group size, preferences and constraints]
    C --> D[Validate input and authorized trip context]
    D --> E{Input valid?}
    E -- No --> F[Show validation / permission error]
    F --> C
    E -- Yes --> G[Generate itinerary draft]
    G --> H{AI response usable?}
    H -- No --> I[Show failure / quota / timeout]
    I --> J[Offer manual planning]
    J --> Z([End])
    H -- Yes --> K[Show draft, source metadata and uncertainty warnings]
    K --> L{User decision}
    L -- Edit --> M[Edit selected items or regenerate]
    M --> K
    L -- Reject --> Z
    L -- Accept --> N[Explicitly confirm save]
    N --> O[Save to itinerary without duplicate items]
    O --> Z
```

**Guardrails**
- AI output phải được gắn nhãn bản nháp; nguồn không có thì ghi chưa xác minh.
- Không tự đặt booking, thanh toán, chia sẻ vị trí hay truy cập dữ liệu riêng của thành viên khác.
- Không tự động ghi vào itinerary trước khi user xác nhận.
- Timeout/malformed response phải có fallback và tránh tạo duplicate.

## 6. Admin – Quản trị nền tảng

**Mục tiêu:** Thực hiện thao tác quản trị có scope quyền, có ghi audit.

```mermaid
flowchart TD
    A([Start]) --> B[Admin sign-in]
    B --> C[Authenticate and evaluate admin role]
    C --> D{Authentication / role valid?}
    D -- No --> E[Reject access and log security event]
    E --> Z([End])
    D -- Yes --> F[Open Admin Dashboard]
    F --> G[Select user, content, provider or reporting module]
    G --> H[Choose action and target]
    H --> I{Permission / policy allows?}
    I -- No --> J[Reject action and log denial]
    J --> G
    I -- Yes --> K[Confirm sensitive action if required]
    K --> L[Execute action]
    L --> M[Write audit log: actor, action, target, time, reason, outcome]
    M --> N[Display result]
    N --> G
```

**Nguyên tắc:** Admin không được truy cập quỹ cá nhân, vị trí live hay dữ liệu riêng tư ngoài quyền hỗ trợ có scope và audit. Phạm vi Admin cụ thể cần PO/Tech Lead xác nhận.

## 7. Booking – Tìm và đặt dịch vụ

**Mục tiêu:** Tách rõ luồng chuyển sang đối tác và luồng đặt trong app khi provider API/contract hỗ trợ.

### 7.1 External provider / deep link

```mermaid
flowchart TD
    A([Start]) --> B[Enter destination, dates and guests]
    B --> C[Search provider offers]
    C --> D{Offers returned?}
    D -- No --> E[Show no result / retry filters]
    E --> B
    D -- Yes --> F[Display provider, price timestamp and terms]
    F --> G[Select offer]
    G --> H[Open provider website / app]
    H --> I[User completes booking on provider]
    I --> J{Provider confirmation available to TravelGo?}
    J -- No --> K[Show external booking; confirmation not assumed]
    J -- Yes --> L[Save provider-confirmed reference / status]
    K --> Z([End])
    L --> Z
```

### 7.2 In-app booking (only if supported)

```mermaid
flowchart TD
    A([Start]) --> B[Select provider-supported offer]
    B --> C[Backend revalidates price and availability]
    C --> D{Offer still valid?}
    D -- No --> E[Refresh offer and ask user to review]
    E --> B
    D -- Yes --> F[Enter guest details and review total / cancellation terms]
    F --> G[Explicit user confirmation]
    G --> H[Create provider booking with idempotency key]
    H --> I{Authoritative provider response?}
    I -- Confirmed --> J[Persist provider reference and confirmed status]
    I -- Pending / unknown --> K[Mark pending and reconcile before retry]
    I -- Failed --> L[Show failure; do not claim booked]
    J --> Z([End])
    K --> Z
    L --> Z
```

**Cần xác nhận:** OTA/provider, API access/contract, who collects payment, cancellation/refund/customer support and booking status reconciliation.

## 8. Group Fund – Góp quỹ, ghi chi và quyết toán

**Mục tiêu:** Chỉ Organizer quản lý ledger theo baseline; Member xem thông tin được phép.

```mermaid
flowchart TD
    A([Start]) --> B[Organizer creates fund for trip]
    B --> C[Set currency, contribution rule, due date and eligible members]
    C --> D[System creates member obligations]
    D --> E[Record contribution and evidence/reference]
    E --> F{Contribution verified?}
    F -- No --> G[Mark pending; exclude from confirmed balance]
    G --> E
    F -- Yes --> H[Add confirmed contribution to ledger]
    H --> I[Organizer records shared expense]
    I --> J[Set payer, category, date, participants and split method]
    J --> K{Shares reconcile to expense total?}
    K -- No --> L[Correct shares]
    L --> J
    K -- Yes --> M[Update ledger and member net balances]
    M --> N[Review settlement report]
    N --> O{Approved surplus / deficit policy?}
    O -- No --> P[Flag open decision; do not auto-refund or auto-collect]
    O -- Yes --> Q[Apply policy and record adjustment/refund]
    P --> R[Organizer reviews and closes fund]
    Q --> R
    R --> Z([End])
```

**Công thức hiện tại trong tài liệu nền**
- Số dư quỹ = góp đã xác nhận − chi quỹ đã xác nhận − hoàn/rút đã xác nhận + điều chỉnh đã xác nhận.
- Số dư ròng thành viên = khoản đã thanh toán xác nhận − phần chi được phân bổ +/− điều chỉnh được duyệt.
- Quy tắc làm tròn phần chia và xử lý tiền dư/thiếu: **TBD / CẦN PO XÁC NHẬN**.

## 9. Cross-flow rules

- Mọi hành động ghi dữ liệu phải kiểm tra authentication, role và trip membership phía server.
- Không cho phép UI thay thế authorization của backend.
- Trạng thái pending không được hiển thị như confirmed.
- Mọi thao tác tài chính chỉnh sửa cần lịch sử/audit; ưu tiên reversal/adjustment thay vì xóa ledger history.
- External data cần source/fetched-at hoặc đánh dấu không xác minh.
- Khi offline, cached data phải ghi rõ thời điểm; conflict khi sync cần quy tắc xử lý.
- Notification có thể cấu hình; không giả định mọi event đều gửi push nếu chưa chọn kênh.
- Tất cả các quyết định “TBD/CẦN PO XÁC NHẬN” phải được chuyển thành decision log trước khi phát triển.

## 10. Review checklist

- [ ] Actor, mục tiêu và trigger rõ ràng.
- [ ] Happy path và các nhánh lỗi chính có trong sơ đồ.
- [ ] Quyền truy cập được kiểm tra tại backend.
- [ ] Input validation và trạng thái empty/loading/error được mô tả.
- [ ] Pending, confirmed, failed và unknown không bị nhập nhằng.
- [ ] AI và provider không tự quyết định giao dịch thay người dùng.
- [ ] Các quy tắc chưa chốt có owner/PO decision.
- [ ] Flow được liên kết với UC, User Story, FR và AC.
- [ ] PO và team rà soát trước khi đưa vào Sprint.
