# Ví dụ xuyên suốt · Hai đĩa tròn

[Trang chính](../README.md) · [Quy tắc chấm](../docs/04-rewards.md) · [Giao diện](../docs/05-api.md)

Ba task cùng họ `two-disks` thuộc dev. Tất cả dữ liệu ở đây được tạo riêng để giải thích contract. Các receipt là **kết quả kỳ vọng**, không phải log chạy agent.

| Seed của L2 | Đích |
|---|---|
| ![Hai đĩa xanh](seed.svg) | ![Một đĩa xanh và một đĩa cam](target.svg) |

## Cách đọc các file

1. Ghép [gym.jsonl](gym.jsonl) với [catalog.jsonl](catalog.jsonl) bằng `(dataset_revision, task_id)`. Mỗi khóa chỉ có đúng một cặp. Validate theo [schema Gym](../contracts/gym-row.schema.json) và [schema routing](../contracts/task.schema.json) với JSON Schema Draft 2020-12.
2. Mỗi tên trong `tools` của catalog chọn đúng một định nghĩa từ [tools.json](tools.json). Converter đưa các định nghĩa này vào `responses_create_params.tools`. L1 bỏ trường này. Không gửi catalog, target hay receipt vào input cho model.
3. [trajectories.jsonl](trajectories.jsonl) ghi thao tác kỳ vọng ở phía adapter. `expected_revision` do adapter điền. `final_asset` là cách fixture trỏ tới nội dung SVG của câu trả lời L1. Không chấp nhận đường dẫn do model cung cấp.
4. [oracle.json](oracle.json) chứa tham số của `two-disks-v1`. Áp dụng [quy tắc chấm](../docs/04-rewards.md) với các mã màu và dung sai đã công bố. ID của phần tử L3 có thể khác ID của [target.svg](target.svg).
5. Validate [receipts.jsonl](receipts.jsonl) theo [schema receipt](../contracts/receipt.schema.json). Ba dòng đầu ứng với ba trajectory. Bốn dòng sau minh họa các nhánh kết thúc khác nhau.

## Replay theo level

| Task | Trạng thái đầu | Diễn tiến | Revision cuối |
|---|---|---|---:|
| demo-01 | Chưa có tài liệu | L1 trả nội dung target làm final output, không qua editor | 0 |
| demo-02 | [seed.svg](seed.svg) | Sửa fill của `right`. Không thay vị trí, kích thước hoặc đĩa trái | 1 |
| demo-03 | Canvas 128 × 96 trống | Thêm e1 và e2 màu xanh, preview, đổi e2 thành cam, nộp | 3 |

Trong demo-03, fixture giả định service cấp ID `e1` và `e2` theo thứ tự thêm. Client thật lấy ID từ observation. Preview có thể trả hai bounding box và màu hiện tại. Policy tự đối chiếu yêu cầu để sửa đĩa thứ hai. Không trả lời giải gợi ý qua diagnostics. Hai lượt đọc và nộp không tăng revision.

## Ca âm cần thử

| Receipt hoặc thao tác | Đầu vào hoặc sự kiện | Kỳ vọng |
|---|---|---|
| sample-4 | L1 trả hai đĩa đều xanh như seed | `scored`, 0 |
| sample-5 | L1 trả XML chưa đóng | `policy_invalid`, 0 |
| sample-6 | L2 mất worker sau commit, hết retry | `environment_error`, null |
| sample-7 | L3 phát hiện reference sai digest trước khi khởi tạo | `task_invalid`, null |
| L2 sửa đĩa trái | Đúng kiểu đối số nhưng ngoài scope | 0, seed không đổi |
| L3 lặp request đã commit | Cùng op_id và payload | Trả receipt trước, không tăng revision |
| L3 đổi dữ liệu khi retry | Cùng op_id, payload khác | Xung đột, không ghi |
| L3 gọi tool sau submit | Revision đã khóa | Từ chối, không thay kết quả |

Schema chỉ kiểm cấu trúc. Bộ kiểm tra ngữ nghĩa còn phải đối chiếu level, quyền thao tác, thứ tự revision, tập thuộc tính theo tag, giới hạn lượt, split và khả năng tái lập điểm trên renderer thực.
