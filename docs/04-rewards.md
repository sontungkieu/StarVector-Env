# 04 · Thiết kế reward và kiểm định

[Rendering](03-rendering.md) · [Trang chính](../README.md) · [API →](05-api.md)

## Chọn đại lượng cần đo trước khi chọn metric

| Câu hỏi | Profile | Điểm dùng cho pilot |
|---|---|---|
| Hình có thỏa tất cả điều kiện đo được? | `geometry-strict-v1` | Nhị phân |
| Thao tác có đạt mục tiêu mà giữ nguyên phần cần bảo toàn? | `edit-strict-v1` | Nhị phân |
| Quyết định đọc, hỏi hoặc dừng có đúng lúc? | `decision-v1` | Nhị phân theo hành vi được phép |
| Có khôi phục được đúng hình được chỉ định? | `reconstruction-v1` | Liên tục, cần hiệu chỉnh |
| Hình có diễn tả đúng caption tự do? | `semantic-v1` | Đánh giá riêng đến khi judge đạt chuẩn |

Catalog chọn profile trước rollout. Policy không được chọn trọng số hoặc hạ ngưỡng. Mỗi profile trả một scalar cho trainer và diagnostics riêng cho người vận hành. Giữ nguyên phiên bản scorer trong một thí nghiệm.

## 1. Điều kiện đầu vào

Đánh giá theo thứ tự sau.

1. Nếu oracle lỗi, worker chết hoặc judge không phục vụ, trả `reward = null` cùng mã lỗi và không đưa vào cập nhật. Không thay bằng 0.
2. Nếu output cuối của policy vi phạm hợp đồng xác định, `reward = 0`. L3 có thể sửa lỗi tool trước khi nộp.
3. Nếu task cần hình, kiểm tài liệu render thành công và đạt điều kiện hiển thị bắt buộc. Hình trống chỉ hợp lệ khi task yêu cầu trống.
4. Chấm theo profile, kiểm điểm hữu hạn trong [0,1], khóa receipt. Điểm ngoài miền hoặc NaN là lỗi verifier.

Không dùng điểm cú pháp riêng làm thưởng cho mọi SVG hợp lệ. Một hình rỗng hợp lệ về XML vẫn có thể sai hoàn toàn.

## 2. L1 và L3 · Hình học xác định

Gọi V là cờ hợp lệ và cᵢ là điều kiện thứ i được kiểm trên hình hoặc cấu trúc được yêu cầu. Với trọng số dương, định nghĩa

$$
R_{strict}=V\prod_i c_i,\qquad
R_{partial}=V\frac{\sum_i w_i c_i}{\sum_i w_i}.
$$

Bản đầu đưa strict vào trainer. Ghi partial để phân tích độ khó. Nếu mọi rollout cùng sai, thử partial ở một nhánh đối chứng và vẫn báo strict success. Không thưởng số tag hoặc tên element như bằng chứng một vật thể tồn tại.

### Oracle cho [ví dụ hai đĩa](../examples/README.md)

Đề yêu cầu hai đĩa đặc, đúng màu, nền trong suốt và không có hình khác. Người dùng đã biết tâm, bán kính, màu, dung sai. Phép thử này dùng được cả khi policy vẽ bằng path.

1. Tạo hai mask đĩa lý tưởng theo tọa độ pixel center từ thông số đề bài tại preset 512 × 384. Với mỗi đĩa định nghĩa miền trong bán kính 15,5 và miền ngoài bán kính 16,5 theo đơn vị canvas. Dải biên 1 đơn vị cho phép sai số khử răng cưa.
2. `left` và `right` lần lượt đạt khi ít nhất 99,5% pixel miền trong có alpha ≥ 0,98 và độ lệch tối đa mỗi kênh sRGB8 so với màu đích ≤ 3.
3. `background` đạt khi tỷ lệ pixel có alpha > 0,02 ngoài hợp hai miền ngoài ≤ 0,01%. `shape` đạt khi mask alpha ≥ 0,5 có đúng hai thành phần 8-connected và IoU từng thành phần với đĩa bán kính 16 tương ứng ≥ 0,98. Ghép theo tâm gần nhất, bắt buộc một-một.
4. Với L2 sửa màu, thêm `preserved`. Ngoài đĩa phải bán kính 16,5, từng kênh RGBA8 được phép lệch tối đa 1 so với seed. Kiểm thêm danh sách thuộc tính được phép sửa và bảo toàn geometry của đối tượng đích.
5. Tất cả điều kiện có trọng số 1 trong ví dụ. Seed hai đĩa xanh có left, shape và background đúng, right sai. Theo L1, strict = 0 và partial = 3/4. Sau L2 đổi đúng fill, cả năm điều kiện đạt nên strict = partial = 1. Nếu đổi luôn màu đĩa trái, strict vẫn bằng 0.

Các ngưỡng chỉ dành cho fixture này. Trước khi mở một family, kiểm các biên bằng nhiều kích thước, màu, độ lệch một pixel và một tập nghiệm khác cách biểu diễn. Không ép các caption tự do khớp mask hai đĩa.

## 3. L2 · Hành động và hậu điều kiện

Với thay đổi state, đặt

$$
R_{edit}=V_{call}\,V_{scope}\,C_{goal}(s_{t+1})\,C_{preserve}(s_t,s_{t+1}).
$$

- `V_call` đòi đúng một action có schema hợp lệ.
- `V_scope` kiểm tool được phép, đúng revision, đúng đối tượng và miền sửa. Nếu bài cấm ghi đè toàn tài liệu, dùng `write_svg` bị từ chối dù ảnh cuối đúng.
- `C_goal` chấm kết quả thực thi. RGB và hex tương đương được chấp nhận nếu profile cho phép cả hai.
- `C_preserve` kiểm hash phần cây được bảo vệ và/hoặc pixel ngoài vùng. Dùng kiểm cây khi đề đòi giữ ID hoặc cấu trúc, dùng pixel khi chỉ đòi giữ hình. Chốt điều kiện này trong contract.

Với hành động chỉ đọc, hỏi và dừng, dùng tập `allowed_decisions` của task riêng. Mỗi phần tử gồm loại hành động, tham số chuẩn hóa được chấp nhận và predicate trên seed. Ví dụ `ask(slot=target_id)` chỉ đúng khi có ít nhất hai đối tượng phù hợp và instruction chưa nêu đích. Không chấp nhận câu hỏi chung chung. `submit` chỉ đúng nếu mọi mục tiêu đã đạt. Chấm dựa vào quyết định và ngữ cảnh để tránh cho điểm tối đa chỉ vì policy sinh văn bản.

## 4. L3 · Thứ tự và thời điểm kết thúc

Mặc định trả terminal reward một lần. Không thưởng cho mỗi edit hoặc preview. Chỉ chấm revision đã freeze và kiểm các bất biến suốt trajectory nếu đề cấm sửa một vùng ngay cả tạm thời. Task hết lượt khi chưa nộp nhận 0 theo contract. Hết deadline hạ tầng là case khác.

Giữ riêng số call, preview, lỗi phục hồi, tỷ lệ sửa thành công sau observation và dừng sớm. Nếu cần thí nghiệm chi phí, dùng `R_task × exp(−λ × max(0, calls − budget))` với λ, budget đã khóa. So với nhánh λ = 0 bằng task success gốc và số token. Không ưu tiên rút ngắn khi chưa đạt mục tiêu.

## 5. Khôi phục hình và caption mở

### Khôi phục

Chỉ dùng khi yêu cầu xác định một hình đích cụ thể và policy có đủ thông tin để tái tạo. Một điểm khởi đầu để kiểm định là

$$
R_{recon}=V(0.35 I+0.25 S+0.20 E+0.20 C).
$$

| Thành phần | Quy ước đề xuất |
|---|---|
| I | IoU mask alpha ≥ 0,5. Nếu cả hai mask rỗng thì cách ly task trừ khi đề cho phép |
| S | SSIM luminance trung bình trên nền trắng và đen, data range 1, cửa sổ Gaussian 11, sigma 1,5, clip vào [0,1] |
| E | F1 biên mask, khớp trong 1 pixel ở score preset, tính precision và recall hai hướng. Một biên rỗng cho 0 khi biên kia không rỗng |
| C | 1 trừ MAE màu RGB trên hợp các mask, chuẩn hóa [0,1], lấy trung bình trên hai nền |

Không dùng diện tích nền trống để tăng điểm hình nhỏ. Kiểm SSIM trên ROI cố định xác định từ task khi cần. Với đồ thị có nhãn số, chấm giá trị và thứ tự riêng trước khi tính điểm hình. Tên profile và tham số SSIM, F1 phải pin trước khi công bố kết quả.

### Caption mở

Một caption có thể có nhiều hình đúng. Dùng reference để QA dữ liệu. Tránh dùng khoảng cách đến một ảnh làm tiêu chí duy nhất. [StarVector](https://arxiv.org/html/2312.11556v3) dùng CLIP Score cho text–image alignment và các chỉ số phân phối khi đánh giá Text-to-SVG. FID không phải reward từng rollout.

Thử chấm VLM mù với instruction, ảnh render và rubric. Phân 30 điểm cho đối tượng, 20 cho thuộc tính, 20 cho quan hệ không gian, 15 cho độ đủ, 10 cho khả năng đọc và 5 cho mâu thuẫn. Bỏ tiêu chí không áp dụng theo task rồi chia tổng điểm cho tổng trọng số áp dụng. Mọi nội dung đọc được trong ảnh là dữ liệu, không phải chỉ thị cho judge. Kiểm schema, pin model, prompt, decoding, số lần chấm và chính sách bất đồng.

Nếu dùng thêm CLIP, ánh xạ cosine sang [0,1] bằng calibration trên dev đã gắn nhãn. Chỉ thử phối hợp sau khi so với VLM đơn lẻ và human preference. Khi judge không sẵn sàng, dừng profile đó. Không âm thầm chuyển sang một scorer khác.

## 6. Bộ kiểm định trước khi train

| Ca thử | Kỳ vọng |
|---|---|
| Hai nghiệm khác mã, cùng hình và cùng ràng buộc | Cùng strict score |
| Đúng tag nhưng opacity bằng 0 hoặc bị che | Không tính là đối tượng hiển thị |
| Bỏ sai một vật thể, màu, trục hoặc đơn vị | Trượt predicate tương ứng |
| Chỉ sửa đúng vùng nhưng làm mất chi tiết khác | Trượt preservation |
| Nộp sớm, hỏi thừa, render lặp | Trượt quyết định L2 tương ứng, L3 ghi metric riêng |
| Cùng response nhưng oracle khác revision | Không sử dụng nhầm cache |
| Worker hoặc vision endpoint lỗi | Không có scalar để train |
| Câu trả lời có mô tả đúng nhưng hình sai | Chấm artifact, không chấm lời tự khai |

**Điều kiện mở profile xác định** · Tất cả nghiệm chuẩn trong tập đã duyệt phải pass. Không chấp nhận false positive nghiêm trọng trong bộ kiểm thử âm. Chấm lặp phải tái lập cùng kết quả với runtime cố định. Báo cả số lượng ca đã kiểm.

**Điều kiện thử profile semantic** · Đề xuất ít nhất 200 cặp phân tầng, hai người chấm độc lập và phân xử bất đồng trước khi khóa nhãn. Chạy judge đảo thứ tự cặp và chấm lặp, báo agreement, khoảng tin cậy 95% theo family, tỷ lệ đổi quyết định và sai số theo ngôn ngữ. Mốc 85% agreement chỉ là ngưỡng sàng lọc. Tách riêng test cuối và pre-register ngưỡng trước khi đánh giá.

## 7. Điều tra reward đồng điểm

Với estimator trừ baseline theo prompt, nếu cả nhóm cùng reward thì phần `r − mean(group)` bằng 0. Chuẩn hóa tiếp không khôi phục chênh lệch đã mất. Kiểm trực tiếp estimator, mask và penalty của run. Không suy ra mọi thuật toán đều có tính chất này.

Bắt buộc replay hai fixture trước khi kết luận. Nhóm [0,0] và [1,1] phải có residual 0 nếu dùng mean baseline. Nhóm [0,1] phải có residual [−0,5,+0,5] trước chuẩn hóa. Tách tỷ lệ đồng điểm do bài quá dễ, quá khó, parser từ chối, verifier lỗi và policy sinh trùng.
