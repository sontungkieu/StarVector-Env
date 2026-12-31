# 02 · Dữ liệu và đặc tả nhiệm vụ

[Kiến trúc](01-architecture.md) · [Trang chính](../README.md) · [Rendering →](03-rendering.md)

## Đầu vào

[Text2SVG-Stack](https://huggingface.co/datasets/starvector/text2svg-stack) liệt kê khoảng 2,17 triệu dòng train ở thời điểm tra cứu. Các cột hiển thị gồm `Filename`, `Svg`, `caption_blip2`, `caption_cogvlm` và `caption_llava`. Khi ingest phải đối chiếu schema với revision được dùng. Ba trường caption là các mô tả do mô hình sinh. Một mô tả có thể thiếu chi tiết, sai màu, sai số lượng hoặc nói đến vật thể không có trong hình.

[StarVector](https://arxiv.org/abs/2312.11556) bao gồm cả tác vụ nhận ảnh. Thiết kế này tập trung vào policy nhận text. Ảnh reference ở backend chỉ phục vụ kiểm định và các nhiệm vụ có mục tiêu phù hợp.

## Quy trình offline

| Bước | Thao tác | Kết quả cần lưu |
|---|---|---|
| 1. Snapshot | Pin revision, hash shard, số dòng, quyền dùng và nguồn | Manifest bất biến cùng danh sách nguồn bị cách ly |
| 2. Parse | Kiểm UTF-8, root, kích thước, profile SVG, độ phức tạp | Hash raw, trạng thái và mã loại |
| 3. Render chuẩn | Hai lần render độc lập cùng preset, đối chiếu hash RGBA | Kích thước, alpha, cảnh báo, thời gian, phiên bản |
| 4. Kiểm caption | Tách yêu cầu đo được, kiểm khớp với hình, duyệt mẫu bất đồng | Caption được chọn, lý do, ngôn ngữ, nhãn chất lượng |
| 5. Gom họ | Hash chính xác, hash ảnh, phát hiện gần trùng rồi xác minh | `family_id` và bằng chứng ghép |
| 6. Chia split | Khóa cả họ vào một split, loại giao benchmark | Báo cáo giao train/dev/test và tập chưa rõ |
| 7. Dựng task | Chọn level, tạo seed, constraint và các nghiệm phản chứng | Public row, private task, version của generator |
| 8. Qualification | Chạy nghiệm đúng, bài sai và replay thao tác | Báo cáo pass/fail theo profile |
| 9. Đếm token | Render đúng chat template và tool schema của checkpoint | Input token, kích thước SVG, dự phòng generation |
| 10. Export | Join chính xác theo task ID và revision, kiểm row count | JSONL cho Gym, catalog riêng và thống kê theo split |

Không sửa âm thầm SVG lỗi. Nếu cần chuyển đổi có chủ đích, lưu cả hash trước/sau, phiên bản transformer và kết quả so hình. Nhiệm vụ unresolved không được tính vào dung lượng sẵn sàng train.

### Phân họ và split

- Giữ nguyên biên giới test/validation có sẵn của nguồn. Nếu một họ giao held-out, loại toàn bộ họ khỏi train. Với phần train còn lại, tạo dev nội bộ bằng hash ổn định của family và salt phiên bản.
- Dùng hash SVG và hash RGBA để phát hiện trùng chính xác. Dùng perceptual hash hoặc embedding để đề cử cặp gần trùng, duyệt ngưỡng theo từng loại hình. Tránh ghép toàn bộ icon đơn sắc chỉ vì nền giống nhau.
- Giữ chung split cho bản dịch, caption khác, seed hỏng, lịch sử sửa, bản đổi màu và mọi level cùng họ. Với đồ thị hoặc biểu đồ tổng hợp, tách thêm theo template và dữ liệu nền.
- Ghi báo cáo giao theo ID nguồn, family, hash hình và prompt. Không đảm bảo sạch CPT/SFT khi chưa có fingerprint tương ứng.

## Biến nguồn thành task

### L1

| Kiểu | Đầu vào công khai | Oracle |
|---|---|---|
| Hình học | Mô tả đầy đủ vật thể, vị trí, màu và dung sai | Predicate vùng nhìn thấy và bố cục |
| Repair | SVG hỏng và thông báo parse đã lọc | SVG render được và điều kiện mục tiêu |
| Chỉnh sửa | SVG, vùng được phép sửa và yêu cầu | Điều kiện đích và bảo toàn ngoài vùng |
| Biểu đồ | Bảng dữ liệu, quy ước trục, đơn vị | Giá trị, thứ tự, nhãn, tỷ lệ và hình học |
| Caption mở | Yêu cầu tự do | Rubric riêng đã hiệu chỉnh, hoặc chỉ eval |

Với biểu đồ, pin font và kiểm lớp text trước khi mở profile. Nếu task bắt buộc nhãn nhưng runtime chưa hỗ trợ text, đưa vào hàng chờ. Không đổi đề để bỏ nhãn khi chấm.

### L2

Tạo lỗi có kiểm soát từ tài liệu đã đạt chuẩn. Bỏ một hình, đổi màu, dịch vị trí, sai kích thước hoặc thay thứ tự lớp. Trước khi giữ task, kiểm seed thật sự vi phạm điều kiện, có ít nhất một thao tác sửa đúng trong toolset, và no-op không đạt. Nếu có hai lỗi độc lập bắt buộc hai lần sửa thì chuyển sang L3.

| Nhãn | Cách dựng | Điều kiện pass |
|---|---|---|
| Edit | Một lỗi có thể sửa bằng một thao tác | Đúng thay đổi và bảo toàn phần còn lại |
| Inspect | Có thuộc tính cần lấy, chưa hiện trong observation | Đúng tool, đúng phạm vi, thông tin có ích |
| Render | Cần biết lỗi hiển thị mà metadata hiện tại không cho biết | Preview đúng revision và preset |
| Ask | Có nhiều đích hợp lệ và thiếu thông tin quyết định | Hỏi đúng thuộc tính thiếu, không tự sửa |
| Stop | Seed đã hoàn thành | Nộp đúng revision, không sửa thêm |

Tạo cặp đối chứng cùng hình như hoàn thành/chưa hoàn thành hoặc đủ/thiếu thông tin. Không đánh dấu Inspect đúng nếu dữ kiện đã có và có thể thực hiện trực tiếp. Với Ask phiên bản đầu dùng câu hỏi có slot định kiểu để chấm bằng rule.

### L3

Dựng tình huống từ canvas trống, seed có nhiều lỗi hoặc chuỗi yêu cầu chỉnh sửa. Mỗi task phải có một trajectory tham chiếu chạy qua API công khai trong ngân sách, đồng thời có ít nhất một trajectory sai dừng sớm. Không bắt policy lặp lại đúng chuỗi tham chiếu. Quyền ghi đè toàn bộ tài liệu phải đúng với mục tiêu.

Để đánh giá tự sửa, tạo tập con có lỗi hiển thị chỉ phát hiện sau khi kiểm trạng thái. Báo riêng task thực sự cần quan sát và task có thể giải trong một lần ghi. Không cộng điểm cho tool call thừa.

## Hợp đồng dữ liệu

Một dòng Gym chứa `agent_ref`, `task_id`, `dataset_revision` và `responses_create_params`. Model chỉ thấy phần input và tool được cấp. Private catalog khóa theo cặp `(dataset_revision, task_id)`. Xem [ba task mẫu](../examples/README.md).

Manifest phát hành cần thêm `source_revision`, `source_row_id`, `family_id`, `split`, `level`, `subtype`, `locale`, `source_rights_status`, `generator_version`, `seed_hash`, `profile`, `render_contract_hash`, `verifier_version` và `input_tokens`. Khi tạo dữ liệu thật, ID phải opaque, không chứa nhãn hành động hay đáp án. Bản demo dùng ID dễ đọc để review.

## Lấy mẫu pilot

Đây là ngân sách thử nghiệm đề xuất. Mỗi prompt chỉ được đếm vào một subtype chính. Bài chưa có verifier đạt chuẩn không được dùng để lấp quota.

| Tập | Phân bổ mục tiêu | Tổng |
|---|---|---:|
| L1 | Hình học 256, repair 192, edit 192, biểu đồ 128, sơ đồ 128 | 896 |
| L2 | Sửa element 256, bố cục và màu 192, inspect/render 128, stop 128, ask 64 | 768 |
| L3 | Tạo mới 128, sửa nhiều bước 128, biểu đồ và sơ đồ 128, chỉnh sửa lặp 128 | 512 |

Tổng 2.176 prompt ứng viên nếu tất cả đạt chuẩn. L2 và L3 là ngân sách mở rộng riêng. Chỉ đưa vào mix sau khi tính lại nguồn cung từng level. Giai đoạn CPU đầu tiên có thể bắt đầu bằng subset hình học.

### Đo độ khó

Probe bốn rollout độc lập theo checkpoint và sampling config đã pin. Với reward nhị phân, lưu số lần đúng và tỷ lệ nhóm có cả đúng lẫn sai. Nếu xác suất đúng mỗi lần là p, xác suất có cả hai loại trong G lần độc lập là `1 − p^G − (1 − p)^G`. Kết quả 0/4 hoặc 4/4 vẫn có độ bất định lớn. Lấy lại một phần các nhóm biên theo loại task, độ dài và ngôn ngữ.

Với reward liên tục, chấm lại cùng output trước để ước lượng nhiễu. Tách biến thiên scorer khỏi biến thiên policy. Đo token sau khi ghép cả system, tool schema và lịch sử. Không cắt giữa SVG hoặc một cặp call/observation để ép vào bin độ dài.
