# 01 · Kiến trúc và luồng rollout

[Trang chính](../README.md) · [Dữ liệu →](02-data.md)

## Phân công giữa các tiến trình

```mermaid
flowchart TB
  subgraph Train["Instance huấn luyện"]
    T["Trainer"] -->|task và G rollout| A["NeMo Gym SVG agent"]
    A -->|input và tools| P["Policy server"]
    P -->|text hoặc function call| A
    A -->|seed, thao tác, verify, close| R["SVG resource adapter"]
    R -->|observation hoặc receipt| A
    A -->|trajectory, reward, trạng thái| T
  end
  subgraph CPU["Instance dịch vụ CPU"]
    C["Controller và hàng đợi"] --> S["Kho session và revision"]
    C --> W["Worker render cô lập"]
    W -->|RGBA và diagnostics| V["Verifier"]
    O["Catalog và oracle riêng"] --> V
    V -->|receipt| C
  end
  R <-->|HTTP xác thực| C
  V -.->|chỉ profile cần thị giác| J["Vision scorer tùy chọn"]
  J -.->|điểm và phiên bản| V
```

Trainer quản lý checkpoint, phân nhóm prompt và tính advantage. Agent giữ thứ tự token, logprob và lời gọi công cụ. Adapter quản lý xác thực, session và ánh xạ lỗi. Controller là nơi duy nhất có thẩm quyền commit trạng thái. Renderer chỉ nhận tài liệu cùng preset. Verifier đọc thông tin đáp án qua catalog theo task đã được cố định.

Có thể đặt worker ở cùng máy vật lý với trainer nếu tài nguyên cho phép. Vẫn giữ giới hạn CPU, bộ nhớ, vùng lưu và quyền đọc riêng. Mô hình triển khai khởi điểm gồm một instance huấn luyện và một instance CPU. Dịch vụ chấm ngữ nghĩa chỉ cần cho profile tương ứng.

## Kế thừa kiến trúc môi trường bảng tính

| Mẫu thiết kế đã dùng cho workbook | Áp dụng với SVG | Thay đổi cần kiểm chứng |
|---|---|---|
| Bản sao file riêng mỗi rollout | Một revision SVG riêng mỗi session | Dùng document nhỏ bất biến và con trỏ revision hiện hành |
| Tính lại bằng office engine | Render bằng resvg | Cố định phiên bản, font, canvas, alpha và phép biến đổi |
| Vùng ô có đáp án riêng | Predicate, mask, quyền chỉnh sửa | Chấp nhận nhiều hình tương đương khi đề bài cho phép |
| HTTP adapter và vòng Responses | Giữ lịch sử, call ID, logprob | L2 kết thúc sau đúng một quyết định |
| Hàng đợi và worker chuyên trách | Hàng render, hàng chấm tùy chọn | Đo lại latency và dung lượng queue theo tải SVG |

Không cần môi trường thực thi Python cho policy trong bản đầu. Chỉ cung cấp các thao tác SVG đã định kiểu.

## Chuỗi sự kiện

```mermaid
sequenceDiagram
  participant A as Gym Agent
  participant P as Policy
  participant C as Controller
  participant W as Renderer
  participant V as Verifier
  A->>C: seed_session(task_id, revision, rollout_id)
  C-->>A: session và state công khai
  alt L1
    A->>P: Instruction
    P-->>A: Final SVG
    A->>C: verify(final_svg)
  else L2
    A->>P: Instruction, state, tools
    P-->>A: Một action
    A->>C: Thực thi một lần và verify
  else L3
    loop Đến khi nộp hoặc chạm giới hạn
      A->>P: History và observation
      P-->>A: Tool call
      A->>C: operation(op_id, expected_revision)
      opt Policy yêu cầu preview
        C->>W: Render revision hiện tại
        W-->>C: Diagnostics công khai
      end
      C-->>A: Observation hoặc trạng thái đã nộp
    end
    A->>C: verify(frozen_revision)
  end
  C->>W: Render cuối nếu chưa có trong cache
  W-->>C: Kết quả có hash
  C->>V: Artifact và task riêng
  V-->>C: Receipt
  C-->>A: Reward hoặc lỗi môi trường
  A->>C: close_session trong finally
```

Sơ đồ mô tả đường thành công của bài tạo hình. L2 hỏi lại, kiểm tra và dừng có verifier quyết định riêng. Các trường hợp đó không nhất thiết phải render lần nữa.

### L1 · Một output

1. Agent mở session không cấp tool cho policy. Model nhận instruction và SVG đầu vào nếu là bài sửa.
2. Lấy đúng final content theo giao thức. Đóng băng byte đầu ra trước khi parse. Một lỗi cú pháp kết thúc rollout với mã lỗi policy.
3. Controller kiểm tra tài liệu và render. Verifier chọn profile của catalog, trả một điểm cuối. Không gọi model lần hai để sửa lỗi.

### L2 · Một quyết định

1. Nạp seed từ catalog và tạo observation chỉ từ trạng thái công khai. Gắn revision 0.
2. Chấp nhận đúng một action hợp lệ với nhiệm vụ. Nhiều call trong cùng response là lỗi contract. Không thực thi từng phần.
3. Với edit, áp dụng lên bản tạm, kiểm tính hợp lệ và chấm trạng thái trước/sau. Với inspect hoặc ask, kiểm mục tiêu thông tin và tham số. Với submit, kiểm seed đã hoàn thành.
4. Chấm xong là kết thúc. Không đưa observation trở lại để model chọn lần hai.

### L3 · Nhiều quyết định

1. Tạo canvas trống hoặc seed theo catalog. Cấp tập tool tối thiểu. Mỗi lượt chỉ được một action để tuần tự hóa thay đổi.
2. Với thao tác ghi, khóa session, kiểm revision, áp patch lên bản tạm, validate, commit nguyên tử rồi tăng revision. Thao tác đọc giữ nguyên revision.
3. Trả kết quả cho policy. Một lỗi tham số có thể sửa trong lượt kế tiếp và vẫn tính vào ngân sách. Chỉ preview mới trả chẩn đoán render, không trả điểm riêng.
4. `submit` đóng băng revision. Nếu hết lượt trước khi nộp, thu trạng thái phục vụ phân tích và ghi `budget_exhausted` với điểm 0 theo hợp đồng pilot. Hết thời gian do hạ tầng phải được phân luồng riêng.

## Trạng thái phiên

```text
CREATED → ACTIVE → FROZEN → VERIFIED → CLOSED
             │         │
             └─────────┴──→ FAILED → CLOSED
```

- `CREATED` giữ task, dataset revision, profile, giới hạn và seed hash. Chỉ chuyển sang `ACTIVE` sau khi xác thực thành công.
- `FROZEN` không nhận ghi. L1 đóng băng output, L2 đóng băng sau quyết định, L3 sau submit hoặc hết lượt.
- `VERIFIED` chứa receipt bất biến. Gọi lại verify cùng đầu vào trả cùng receipt.
- `FAILED` dành cho lỗi hạ tầng không thể phục hồi an toàn trong session. Nếu mất kết nối lúc commit, truy vấn receipt trước khi quyết định replay.
- `CLOSED` giải phóng dữ liệu tạm. Chỉ dọn bằng TTL khi không còn job hoặc lease đang hoạt động. Giữ receipt đủ lâu cho cửa sổ retry.

## Ranh giới thông tin

| Thành phần | Được đọc | Không cấp |
|---|---|---|
| Policy | Instruction, seed công khai, tool schema, observation | Oracle, điểm riêng, key và file hệ thống |
| Adapter | Task ID, session handle, receipt, lịch sử rollout | Quyền chọn oracle bằng đường dẫn |
| Worker | SVG ứng viên, preset và font được phép | Catalog, secret, kết nối mạng, filesystem người dùng |
| Verifier | Predicate riêng, reference đã pin, kết quả render | Quyền thay đổi SVG đã nộp |
| Trainer | Reward, token, mask, lý do lỗi, aggregate | Trường oracle trong prompt |

Một prompt có G rollout tạo G session. Cache có thể dùng chung đầu ra bất biến nhưng không dùng chung document có thể chỉnh sửa hay gộp các trajectory trùng nhau.
