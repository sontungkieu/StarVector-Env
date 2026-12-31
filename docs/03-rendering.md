# 03 · Hợp đồng render SVG

[Dataset](02-data.md) · [Trang chính](../README.md) · [Reward →](04-rewards.md)

## Kết quả một lần render

Renderer nhận byte SVG bất biến và tên preset được server phê duyệt. Đầu ra thành công gồm buffer RGBA, kích thước, hash pixel, alpha mask và diagnostics. Verifier có thể đọc buffer trong bộ nhớ. Chỉ encode PNG khi cần lưu, chuyển sang vision scorer hoặc kiểm tra thủ công. Không dùng JPEG trong phép chấm chính vì nén mất dữ liệu.

Chọn [usvg](https://docs.rs/usvg/latest/usvg/) cho parse và [resvg](https://docs.rs/resvg/latest/resvg/fn.render.html) cho rasterization. Đóng gói worker có phiên bản riêng. Đường dẫn tài liệu trỏ đến API tham khảo, bản chạy phải khóa chính xác phiên bản crate, build flags, kiến trúc và digest binary. Không tự động đổi engine khi một ảnh thất bại.

## Từ output của model tới pixel

```mermaid
flowchart LR
  A["Final output"] --> B["Extract<br/>one SVG"]
  B --> C["Check XML<br/>and limits"]
  C --> D["Check profile<br/>and resources"]
  D --> E["Parse tree<br/>and resolve<br/>transforms"]
  E --> F["Check cost<br/>of expanded<br/>tree"]
  F --> G["Render RGBA"]
  G --> H["Alpha and<br/>light / dark<br/>backgrounds"]
  H --> I["Verifier"]
  C -->|Rejected| J["Policy error"]
  D -->|Rejected| J
  F -->|Over budget| J
  G -->|Worker failure| K["Retry or<br/>drop rollout"]
```

### 1. Trích xuất

- Chỉ lấy final assistant content hoặc trường `svg` của `write_svg`. Không tìm XML trong reasoning, lịch sử hay tool output.
- Chấp nhận một tài liệu UTF-8 thuần hoặc đúng một fenced block `svg`/`xml` khi profile cho phép. Ngoài khối chỉ cho whitespace. Kiểm byte cap trước khi parse.
- Từ chối hơn một root, XML chưa đóng, phần cuối bị truncate và dữ liệu nén. Không tự sửa ký tự hoặc thêm thẻ đóng. Lưu hash của raw output và payload đã trích xuất tách biệt.
- Kết thúc vì policy vượt ngân sách đã công bố là lỗi policy. Cắt dữ liệu do lỗi truyền tải phải retry hoặc loại rollout.

### 2. Profile tính năng

| Profile | Cho phép | Mục đích |
|---|---|---|
| `shapes-v1` | `svg`, `g`, `circle`, `rect`, `ellipse`, `line`, `polygon`, `polyline`, `path` và thuộc tính hình học, fill/stroke tĩnh trong danh sách cho phép | Hình học và chỉnh sửa |
| `diagram-v1` | Mở rộng đã kiểm riêng cho text, font, marker và lớp | Biểu đồ có nhãn, chưa mở trong pilot đầu |
| `open-v1` | Tập tính năng đã được kiểm cho caption mở | Chỉ mở sau calibration |

Profile quyết định danh sách thuộc tính và giá trị, kể cả sau chuẩn hóa namespace. Mặc định từ chối phần tử hoặc tính năng lạ, animation, event handler, script, foreignObject, image, style sheet, URL, data URI, file reference, DTD, entity do người dùng khai báo và XInclude. Pilot không cần `use`, filter hoặc link nội bộ. Nếu mở rộng, giới hạn chuỗi tham chiếu, phát hiện cycle và tính chi phí sau mở rộng.

[ImageHrefResolver](https://docs.rs/usvg/latest/usvg/struct.ImageHrefResolver.html) mặc định có thể mở đường dẫn file. Cấu hình cả `resolve_string` và `resolve_data` luôn từ chối, đồng thời loại `image` trước khi chuyển cho renderer. Tắt external entity trong XML parser theo [hướng dẫn OWASP](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html). Không dựa vào biểu thức chính quy để xác nhận XML an toàn.

### 3. Giới hạn tài nguyên

| Giới hạn | Giá trị khởi điểm | Xử lý |
|---|---:|---|
| SVG UTF-8 | 256 KiB | Chặn trước parse |
| Độ sâu XML | 64 | Chặn ngay lúc đọc |
| Element | 2.000 | Tính toàn cây |
| Lệnh path | 20.000 | Đếm lệnh đã parse kể cả tham số lặp |
| Cạnh raster | 1.024 px | Chọn từ preset máy chủ |
| Bộ nhớ worker | 512 MiB | Giới hạn hệ thống, theo dõi RSS |
| Deadline render | 2 giây | Tách thời gian chờ queue khỏi thời gian worker |

Đây là giới hạn đề xuất. Chạy phân tích P50/P95/P99 theo số path, font và độ phức tạp trước khi khóa. Kiểm NaN, vô cực, dimension âm, phép biến đổi suy biến và overflow khi tính bounding box hoặc byte allocation. Không cấp phát theo width/height do policy tự chọn.

Worker chạy bằng tài khoản hạn chế, không mạng, không secret, không đọc oracle, không mount thư mục người dùng. Chỉ nhận byte qua kênh nội bộ và tài nguyên read-only đã pin. Tách process với giới hạn CPU/RAM, kill đúng process group khi quá hạn và thay worker. Thiếu isolation thì readiness thất bại. Trình xem kết quả chỉ hiển thị PNG đã rasterize hoặc source đã escape.

### 4. Chuẩn hóa canvas

1. Lấy không gian tọa độ và aspect ratio từ task. Yêu cầu viewBox hữu hạn có chiều rộng và cao dương. Với `shapes-v1` dùng đúng viewBox công bố. Đề yêu cầu tọa độ tuyệt đối thì không tự căn lại hình.
2. Raster preset định nghĩa cạnh dài nhất. Giữ tỷ lệ, làm tròn cạnh ngắn về pixel gần nhất, tối thiểu 1. Ví dụ viewBox 128 × 96 cho raster 512 × 384. Hai ảnh dùng cùng phép biến đổi.
3. Đặt nền ban đầu trong suốt. Không crop theo bbox, không tự đổi màu hay normalize dịch chuyển để tăng điểm.
4. Pin DPI, bảng màu sRGB, bộ font và fallback cố định. Tắt tự tìm font hệ thống. Khi font bị thiếu trên worker, phân loại lỗi môi trường nếu font đã thuộc manifest. Loại task khi cần font không được phép.
5. Quy ước đầu ra logic RGBA8 straight alpha, sRGB, thứ tự hàng từ trên xuống. Nếu backend trả premultiplied alpha thì unpremultiply có làm tròn, đặt RGB = 0 khi alpha = 0. Hash cả width, height và byte RGBA liên tiếp theo thứ tự đã pin.

| Preset | Cạnh dài | Dùng khi |
|---|---:|---|
| `preview-v1` | 256 | Chẩn đoán L3 |
| `score-v1` | 512 | Reward và qualification chính |
| `audit-v1` | 1.024 | Kiểm tra sai khác do rasterization |

Không dùng kết quả preview làm điểm cuối nếu khác preset. Ở `score-v1`, một pixel tại ví dụ hai đĩa bằng 0,25 đơn vị canvas.

### 5. Tín hiệu nhìn thấy

Giữ alpha chuẩn hóa `a ∈ [0,1]`. Mask chính là `a ≥ 0,5`. Tính thêm hai ảnh composite theo `a × RGB + (1 − a) × background` với màu đã chuyển về không gian tuyến tính trước khi trộn. Nền sáng và tối phát hiện hình trắng trên trắng hoặc đen trên đen. Đo diện tích theo alpha và vùng nhìn thấy sau occlusion.

Đối với bài edit, render cả seed và candidate. Với nhiệm vụ kiểm tra phần tử bị che, có thể render lại khi bỏ từng phần tử liên quan rồi so chênh lệch pixel. Chỉ dùng trên tập phần tử mục tiêu đã giới hạn chi phí. Không để việc tách lớp tạo hàng nghìn render cho một rollout.

Các trường dành cho policy gồm revision, viewport, bounding box quan sát được, loại phần tử, clipping và cảnh báo của chính document. Không trả độ giống reference, mask đích, phần tử phải thêm hoặc điểm. Bài cần quan sát ngữ nghĩa vượt quá thông tin của text phải có phương thức quan sát tương ứng hoặc bị loại.

## Cache và khôi phục

| Tầng | Khóa gồm | Giá trị |
|---|---|---|
| Render | Tenant, SHA-256 payload chính xác, renderer build, font digest, profile, preset, viewport, color policy | Buffer hoặc PNG bất biến và diagnostics |
| Reference | Task revision, reference hash và toàn bộ khóa render | Artifact chuẩn chỉ verifier đọc |
| Scoring | Task ID, revision, seed hash, artifact hash, action nếu cần, rubric, judge và verifier version | Điểm thuần của verifier |

Tách namespace reference và candidate. Không trả trạng thái cache cho policy. Không tái sử dụng receipt có session ID cho rollout khác. Với judge ngẫu nhiên, khóa seed và sampling config hoặc tắt cache trong thí nghiệm đo nhiễu. Không cache timeout như kết quả sai.

## Phân loại thất bại

| Sự kiện | Trạng thái | Hành động |
|---|---|---|
| XML sai, tính năng cấm, quá cap xác định | `policy_invalid` | L1/L2 nhận 0. L3 trả lỗi tool, cho sửa trong ngân sách |
| SVG hợp lệ nhưng ảnh sai | `scored` | Giao verifier chấm |
| Queue đầy, crash, thiếu tài nguyên đã pin | `environment_error` | Retry có giới hạn, nếu vẫn lỗi thì loại khỏi update |
| Worker quá hạn, nguyên nhân chưa rõ | `environment_error` | Cô lập mẫu, kiểm lại trên worker sạch, chưa gán 0 |
| Reference không tái lập | `task_invalid` | Cách ly task và mọi biến thể phụ thuộc |

Không dùng timeout làm bằng chứng duy nhất cho lỗi policy. Báo tỷ lệ loại theo kích thước SVG để phát hiện lệch phân phối do môi trường.
