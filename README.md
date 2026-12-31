# StarVector-Env

**Đặc tả môi trường RL cho mô hình sinh và chỉnh sửa SVG** · Thiết kế v0.1 · NeMo Gym

StarVector-Env mô tả cách biến yêu cầu bằng văn bản thành nhiệm vụ có thể thực thi và chấm điểm. Mô hình sinh mã hoặc gọi công cụ. Dịch vụ CPU render kết quả, kiểm các điều kiện của nhiệm vụ và trả reward cho trainer.

> **Trạng thái** · Repository chứa thiết kế, schema và ví dụ tổng hợp. Các API, worker và cấu hình dưới đây là hợp đồng đề xuất. Chưa có dịch vụ chạy được hoặc kết quả benchmark ở đây.

## Một bài toán, ba cách huấn luyện

Yêu cầu mẫu là tạo hai đĩa tròn bán kính 16 tại (32, 48) và (96, 48) trên canvas trong suốt 128 × 96. Đĩa trái màu xanh lam, đĩa phải màu cam. Không có hình khác.

| Trạng thái ban đầu của L2 | Một nghiệm hợp lệ |
|:---:|:---:|
| ![Hai đĩa xanh lam](examples/seed.svg) | ![Đĩa trái xanh lam và đĩa phải cam](examples/target.svg) |
| Đĩa bên phải sai màu | Vị trí, kích thước và đĩa trái được bảo toàn |

| Level | Policy nhận gì? | Policy làm gì? | Verifier chấm gì? |
|---|---|---|---|
| **L1** | Yêu cầu bằng chữ | Sinh toàn bộ SVG một lần | Hình cuối và các ràng buộc |
| **L2** | Yêu cầu và SVG đã có hai đĩa xanh | Chọn đúng một thao tác | Hậu điều kiện và phần phải giữ nguyên |
| **L3** | Yêu cầu và canvas trống | Thao tác, quan sát, sửa và nộp | Trạng thái đã nộp sau cả chuỗi |

Cả ba trường hợp đều có thể dùng cùng renderer. Level phụ thuộc vào quyền tương tác của policy trong một rollout. Với L1, renderer chạy sau câu trả lời cuối. Với L3, policy có thể yêu cầu kiểm tra hình hiện tại rồi thay đổi quyết định.

## Đọc theo công việc

| Công việc | Tài liệu | Đầu ra cần có |
|---|---|---|
| Thiết kế hệ thống | [01 · Kiến trúc và luồng rollout](docs/01-architecture.md) | Ranh giới tin cậy, trạng thái và xử lý lỗi |
| Chuẩn bị dữ liệu | [02 · Dataset và thiết kế nhiệm vụ](docs/02-data.md) | Manifest đủ điều kiện, train/dev/test theo họ SVG |
| Xây renderer | [03 · Render SVG an toàn và tái lập](docs/03-rendering.md) | Cấu hình render, kiểm tra đầu vào và cache |
| Xây verifier | [04 · Reward và kiểm định](docs/04-rewards.md) | Quy tắc chấm, ví dụ tính điểm và ca phản chứng |
| Tích hợp trainer | [05 · NeMo Gym và API](docs/05-api.md) | Vòng gọi tool, session, retry và định dạng dữ liệu |
| Đưa lên cụm | [06 · Triển khai và nghiệm thu](docs/06-operations.md) | Thứ tự triển khai, đo tải, theo dõi và rollback |
| Duyệt hợp đồng | [Ví dụ xuyên suốt](examples/README.md) | Ba task, action, SVG, receipt và ca lỗi đối chiếu được |

## Quyết định kỹ thuật quan trọng

- **Bắt đầu với bài có oracle xác định.** Dùng hình học, biểu đồ có dữ liệu và chỉnh sửa có miền bảo toàn. Các caption mở cần đánh giá ngữ nghĩa riêng.
- **Một lần sinh có thể có nhiều nghiệm đúng.** Hai mã khác nhau có thể render ra cùng hình. Trước khi so pixel, phải xác định người dùng có thực sự yêu cầu khôi phục đúng một ảnh hay không.
- **Phiên độc lập cho từng rollout.** Dùng chung tài sản tham chiếu bất biến. Giữ đáp án, trọng số và đường dẫn riêng ở dịch vụ chấm.
- **Tách lỗi policy khỏi lỗi môi trường.** Dịch vụ chết hoặc quá tải tạo rollout lỗi, không gán reward 0 cho model.
- **Đánh giá khả năng tự sửa bằng L3.** Với policy chỉ nhận text, observation là metadata và lỗi có thể đo từ SVG hiện tại. Kiểm tra thị giác bằng mô hình đa phương thức là một thí nghiệm riêng.

## Phạm vi và nguồn

Đây là thiết kế tích hợp độc lập, lấy cảm hứng từ [StarVector](https://github.com/joanrod/star-vector) và dùng mô hình agent/resource server của [NeMo Gym](https://docs.nvidia.com/nemo/gym/about). Tên các agent và endpoint SVG do dự án này đề xuất.

Giấy phép [MIT](LICENSE) áp dụng cho nội dung của repository theo phạm vi quyền của tác giả. Dữ liệu [Text2SVG-Stack](https://huggingface.co/datasets/starvector/text2svg-stack), font, model và thư viện bên ngoài có điều khoản riêng. Các hình hai đĩa tròn là ví dụ tự tạo.
