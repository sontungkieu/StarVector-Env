# 06 · Triển khai và nghiệm thu

[API](05-api.md) · [Trang chính](../README.md) · [Ví dụ →](../examples/README.md)

Runbook thiết kế cho cụm huấn luyện có thể tách dịch vụ CPU ra khỏi node GPU. Các giới hạn dưới đây là giá trị thử nghiệm. Chưa đo throughput, độ chính xác hoặc tính tương thích của một cụm cụ thể.

## Tài nguyên và release

| Nơi chạy | Dữ liệu hoặc tiến trình | Kiểm tra trước khi chạy |
|---|---|---|
| Instance train | Trainer, model server, Gym agent và adapter | Checkout, tokenizer, parser, route đến service, GPU đã cấp |
| Instance CPU | Controller, state store, render pool và verifier | Linux ABI, memory, CPU quota, isolation, disk, font, network policy |
| Kho chia sẻ | Snapshot dữ liệu, manifest và runtime đã phát hành | Read-only cho client phù hợp, kiểm hash |
| Ổ local của service | Queue state, lease, staging, session và cache tạm | Quota, inode, quyền và khả năng phục hồi |
| Vision endpoint tùy chọn | Xử lý ảnh của profile semantic | Dữ liệu được phép chuyển, model revision, concurrency và deadline |

Tách source, runtime và dữ liệu thành ba thành phần phát hành độc lập. Ghi lại commit, khóa dependency, SHA-256 của binary/bundle, OS/arch, font digest, feature flags, dataset commit, catalog digest, profile và schema version. Không đưa secret hoặc mẫu private vào bundle. Chuẩn bị runtime trên môi trường build tương thích với target. Chép sang thư mục phiên bản mới, kiểm checksum và import offline, chạy canary trước khi chuyển traffic.

Cấu hình pilot có thể bắt đầu với 16–32 vCPU, 32–64 GiB RAM, thử 4, 8 rồi 16 renderer. Kiểm RSS thực và giới hạn CPU của container. Chỉ tăng worker nếu p95 cải thiện và lỗi không tăng. Tách số process Gym khỏi số renderer.

## Kế hoạch triển khai

| Mốc | Người phụ trách | Thực hiện | Bằng chứng để chuyển bước |
|---|---|---|---|
| SVG01 | Infra | Xác nhận instance, ABI, filesystem, mount, network và quota | Báo cáo preflight, không có secret |
| SVG02 | Data | Pin dữ liệu, quyền và hồ sơ chất lượng | Snapshot và báo cáo split theo family |
| SVG03 | Runtime | Build worker và preset trên target tương thích | Render hai lần fixture chuẩn, cùng digest pixel |
| SVG04 | Data | Qualify reference và tạo task | Manifest pass/reject theo lý do, không lẫn split |
| SVG05 | Reward | Chạy verifier trên nghiệm đúng, sai và gần ngưỡng | Ma trận pass/fail và phiên bản rubric |
| SVG06 | Backend | Tích hợp session, queue, retry và worker restart | Không ghi lặp, không rò trạng thái, không gán lỗi hạ tầng thành điểm |
| SVG07 | Infra | Đóng gói bản offline và cài sạch | Receipt có digest, smoke ở môi trường mới |
| SVG08 | Backend | Khởi động service thử trong namespace riêng | Health, auth, test tám công cụ và quyết định hỏi |
| SVG09 | Trainer | Đăng ký Gym config và converter | Ba row thật qua processor, xác minh mask, EOS và logprob |
| SVG10 | Trainer | Chạy inference L1 trước update | Đối chiếu raw output, RGBA và reward với fixture |
| SVG11 | Agent | Chạy L2 và L3, retry và sửa lỗi | Replay action, đúng revision và kết quả cuối |
| SVG12 | RL | Thử update nhỏ rồi mở rộng theo dữ liệu | Bảng advantage, throughput, dev và quyết định tiếp tục hoặc dừng |

**Thứ tự ưu tiên.** Có thể làm SVG02 và SVG03 song song sau preflight. SVG04 cần cả hai. Khóa profile xác định trước khi phát hành runtime. Đưa L1 lên trước, bật riêng L2 rồi L3. Mở semantic scorer qua release độc lập sau khi đạt kiểm định.

## Canary CPU

1. Mở hai session cùng task, sửa màu bên phải ở session A. B phải giữ nguyên seed. Khi có G session không được dùng chung state ghi được.
2. Gửi lại đúng op_id, payload và revision cũ sau khi mất ACK. Kỳ vọng trả receipt ban đầu và chỉ tăng revision một lần. Thử cùng ID khác payload phải bị từ chối.
3. Gửi patch sai kiểu. Document và revision không đổi. Kiểm tra L3 có thể sửa ở lượt sau.
4. Preview, sửa tiếp, submit, verify hai lần. Không dùng preview cũ để chấm revision mới. Không sửa được sau freeze.
5. Tạo lỗi hạ tầng có kiểm soát trong môi trường test. Xác nhận worker được thay và receipt lỗi có reward null. Không thực hiện thử lỗi chủ động trên hệ thống đang phục vụ.
6. Xác minh không thấy secret, reference hay rubric trong request model, tool result, log công khai và response cache.
7. Đóng session, kiểm cleanup bằng TTL. Không xóa session đang có job. Kiểm hàng đợi không tăng vô hạn sau lỗi.
8. Chạy [các ca chấm](04-rewards.md) cho từng profile với đúng renderer và font target.

## Smoke model và training

- Chạy trước một nhóm prompt dễ, vừa, khó cho mỗi level với G4. Lưu cả lỗi parser, lỗi render và lỗi hệ thống. Không dùng reward khác nhau giữa các prompt để kết luận có tín hiệu trong từng nhóm.
- Dùng prompt đối chứng đã biết có hai chất lượng output. Kiểm estimator với các vector [0,0], [1,1] và [0,1]. Sau đó kiểm actual rollout, token mask và gradient hữu hạn. Tách test estimator khỏi bằng chứng policy cải thiện.
- Khi có nhóm hợp lệ và có tín hiệu, thử 2–5 update với checkpoint thử. Đo lại dev cố định, kiểm mức sử dụng GPU và thời gian chờ. Đây là test tích hợp. Muốn kết luận hiệu quả, phải so A/B cùng base, budget, sampling và holdout.
- Giữ test khóa đến khi chọn profile. Báo strict success theo family, bootstrapped CI, độ dài output, tỷ lệ submit sớm, hỏi thừa và self-correction. Với L3, so thêm success theo ngân sách tool/token.

## Dự toán tải

Với P prompt mỗi step, tỷ lệ SVG f, group size G và trung bình r lần raster thực sự sau cache trên mỗi rollout, số render kỳ vọng là `P × f × G × r`. Cộng riêng chi phí render seed chưa cache và các phép chấm cần render thêm. Nếu hỗn hợp nhiều level, cộng từng loại. Đo cả burst tại thời điểm verify.

| Ví dụ L1 | G8 | G16 |
|---|---:|---:|
| 896 prompt, một lần render mỗi rollout | 7.168 | 14.336 |
| Bình quân trên 200 step khi trộn đều | 35,84 | 71,68 |
| Trường hợp 768 prompt cùng một step đều là SVG | 6.144 | 12.288 |

Với W worker, hiệu suất η và thời gian worker trung bình t giây, năng lực ước tính là `W × η / t`. Ví dụ W = 16, η = 0,8 và t = 0,05 thì được 256 ảnh/s. 6.144 ảnh cần 24 giây dịch vụ nếu dồn cùng lúc. Đây là phép tính giả định. Thời gian thêm vào step phụ thuộc mức chồng lấp generation và verification, queue, truyền dữ liệu và judge.

**Benchmark cần chạy** · Chia fixture theo size, số path, preset, level và tỷ lệ cache hit. Đo từng worker trước, sau đó chạy tải nóng/lạnh ở concurrency 1, 4, 8, 16, 32 và burst bằng một batch dự kiến. Ghi p50/p95/p99, RSS tối đa, timeout, độ dài queue, backlog còn lại và thời gian drain. Không suy throughput từ giới hạn pending.

## Theo dõi và tiêu chí dừng

| Nhóm | Metric | Quyết định |
|---|---|---|
| Oracle | Tỷ lệ nghiệm chuẩn pass, false positive nghiêm trọng, thay đổi hash | Dừng profile khi có sai khác chưa giải thích |
| Isolation | Giao session, secret hoặc oracle xuất hiện trong observation | Dừng release và cô lập receipt liên quan |
| Backend | Queue age, 429/503, timeout và worker restart | Giảm concurrency trước khi tăng queue |
| Reliability | Lỗi môi trường / tổng số rollout đã bắt đầu | Mục tiêu pilot dưới 0,1%. Báo số mẫu, thời lượng và CI. Với mẫu nhỏ, yêu cầu 0 lỗi rồi chạy tải dài hơn |
| RL | Mixed-group ratio, zero advantage, reward histogram, truncate và độ dài | Phân tích theo subtype và phiên bản trước khi tăng rollout |
| L3 | Success, preview thừa, lần gọi lặp, tỷ lệ sửa lỗi sau quan sát | So cùng ngân sách và độ khó |

Log nội bộ giữ run ID, step, group, rollout, source revision, family, token count, action, thời gian queue/render/judge, peak RSS, reward components và mã lỗi. Tránh label metric có cardinality cao. Chỉ giữ artifact lỗi theo thời hạn đã duyệt, giới hạn truy cập. Không ghi prompt nguyên văn vào dashboard mặc định.

## Rollback

1. Ngừng nhận session mới của release bị lỗi và drain job đang chạy. Snapshot receipt, digest và queue state theo quyền truy cập.
2. Giữ session cũ gắn đúng phiên bản. Chỉ đóng khi có kết quả cuối hoặc đã ghi nhận thất bại không thể phục hồi.
3. Chuyển adapter về tuple tương thích trước đó gồm agent, service, renderer, font, catalog và verifier. Nếu chưa có release cũ, tắt route SVG và cách ly batch liên quan.
4. Chạy lại canary trước khi cấp traffic. Không trộn hai phiên bản reward trong cùng group. Nếu thay đổi nhãn sau update, xác định checkpoint sạch và lập run mới để replay.
5. Lưu report gồm phạm vi rollout ảnh hưởng, nguyên nhân, hành động xử lý và các bước chưa xác minh.
