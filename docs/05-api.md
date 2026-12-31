# 05 · Tích hợp NeMo Gym và API

[Reward](04-rewards.md) · [Trang chính](../README.md) · [Triển khai →](06-operations.md)

Đây là hợp đồng đề xuất cho adapter SVG. Kiểm lại base class, request model và processor của phiên bản [NeMo Gym](https://docs.nvidia.com/nemo/gym/about) và NeMo RL đang dùng trước khi đăng ký config. Tên tool SVG là phần mở rộng của dự án.

## Bố cục implementation dự kiến

```text
responses_api_agents/svg_agent/
  app.py                 vòng Responses và kiểm soát lượt
  configs/               ba cấu hình L1, L2, L3
resources_servers/svg/
  app.py                 resource adapter và ánh xạ lỗi
  schemas.py             request, response và giới hạn tool
  service/
    app.py               controller, hàng đợi và readiness
    catalog.py           task riêng và seed
    state.py             revision, lease, receipt, cleanup
    operations.py        thao tác trên cây SVG
    render_pool.py       worker và giới hạn tài nguyên
    verifier.py          chọn profile và tính điểm
    vision_client.py     tùy chọn
  packaging/             build, prepare, qualify, canary
  tests/                 unit, contract, end-to-end, load
```

## Ghép dữ liệu và model

1. Đối chiếu cách `NemoGymDataset` lưu raw JSONL và cách `nemo_gym_data_processor` giải mã `extra_env_info`. Kiểm tra round-trip từng trường của [ba dòng mẫu](../examples/gym.jsonl) trước khi đưa file thật vào trainer.
2. Đăng ký ba agent dưới `responses_api_agents` cùng trỏ đến resource adapter SVG và policy server. `agent_ref.name` của row phải khớp cấu hình. Dùng một implementation với ba chế độ được khóa ở server.
3. Các dòng ví dụ là **đầu vào cho converter**. Converter chèn schema tool đầy đủ từ [tool definitions](../examples/tools.json) theo allowlist catalog. L1 không có tool. Đưa seed SVG công khai vào input nếu task yêu cầu, kiểm không bị chèn hai lần. Chỉ trường thuộc Responses API đi vào model request.
4. Kiểm chat template, tokenizer, stop token, EOS và parser tool cho checkpoint thật. Không tái sử dụng token ID từ checkpoint khác. Không parse lại assistant text nếu Responses đã trả function call.
5. Giữ nguyên token ID và logprob từ policy. Mask system, user, schema, observation và token do server chèn khỏi loss. Kiểm mapping từng token sau khi ghép lịch sử. Không dùng token hóa lại văn bản như thay thế logprob gốc.

### Vòng agent

```text
seed(task_id, dataset_revision, rollout_id)
try
    repeat until terminal
        response = policy(public_history, allowed_tools)
        record original tokens and logprobs
        if L1: freeze final SVG and stop
        parse exactly one decision
        if invalid: apply level-specific error rule
        else: dispatch action with stable operation id
        if L2 or submitted: stop
        if budget exhausted: freeze with budget_exhausted and stop
        append public observation
    receipt = verify(frozen revision or final output)
    return trajectory and validated receipt
finally
    close session or schedule TTL cleanup
```

L2 dùng đúng một model response. L3 cấm parallel tool calls trong pilot, mỗi response hợp lệ có đúng một tool call. Nếu lỗi chọn action, L3 tiêu tốn một lượt và nhận lỗi công khai. Với L3 hết lượt do lỗi model, verifier nhận trạng thái terminal. Nếu có lỗi hệ thống, dừng, lưu lỗi và chạy quy tắc loại hoặc retry trước khi trainer tính loss.

## Hai giao diện độc lập

**Agent → resource adapter.** Dùng cookie của session và các route POST `/seed_session`, `/<tool_name>`, `/verify`, `/close_session`. Model chỉ được chọn các function trong allowlist. Lifecycle, khóa phiên, task ID, deadline và operation ID do adapter giữ.

**Adapter → CPU service.** Dùng HTTP xác thực qua đường truyền được bảo vệ. Chỉ controller đọc catalog. Không gửi đường dẫn file hoặc URL tùy ý trong request.

| Route đề xuất | Input chính | Kết quả |
|---|---|---|
| `GET /health/live` | Không | Process còn hoạt động |
| `GET /health/ready` | Kiểm nội bộ | Phiên bản, trạng thái worker, preset và catalog |
| `POST /v1/sessions` | task_id, dataset_revision, rollout_id, level | session_id, revision, state công khai, tool được phép |
| `POST /v1/sessions/{id}/operations` | op_id, expected_revision, tool, arguments | Receipt ngay hoặc job_id |
| `GET /v1/jobs/{job_id}` | Quyền sở hữu job | pending, running, done, failed |
| `POST /v1/sessions/{id}/verify` | op_id, revision, final_svg chỉ với L1 | Receipt cuối hoặc job_id |
| `POST /v1/sessions/{id}/close` | op_id | Trạng thái đóng hoặc chờ kết thúc job |

`POST /v1/sessions` phải idempotent theo namespace của run và rollout ID. Retry cùng ID nhưng khác task hoặc revision trả 409. L1 cho phép adapter chuyển output qua verify mà không cần ghi editor trước. L2 adapter chuyển action rồi freeze, kể cả với ask hoặc inspect. L3 `submit` freeze revision và chỉ trả trạng thái đã nộp.

## Công cụ

| Tool | Đầu vào | Kết quả | Revision |
|---|---|---|---|
| `create_canvas` | width, height | Canvas trống đúng kích thước đã cho, chỉ trước bản vẽ đầu | +1 |
| `write_svg` | svg | Thay tài liệu, chỉ task cho phép ghi đè | +1 |
| `inspect_canvas` | region tùy chọn | Bounding boxes, thuộc tính và clipping | Giữ |
| `add_element` | tag và attributes | ID do service cấp | +1 |
| `update_element` | element_id và attributes | Trạng thái phần tử mới | +1 |
| `remove_element` | element_id | ID đã xóa | +1 |
| `render_svg` | preset preview | Chẩn đoán trên revision hiện tại | Giữ |
| `submit` | Object rỗng | Khóa revision | Giữ |
| `ask` | slot | Chỉ L2 cần làm rõ, không phải thao tác canvas | Giữ |

Có tám tool canvas và một quyết định hỏi có kiểu riêng. [Schema pilot](../examples/tools.json) giới hạn editor ở circle và rect. Mở thêm kiểu sau khi có test. Với circle yêu cầu cx, cy, r, fill. Với rect yêu cầu x, y, width, height, fill. Update chỉ sửa tập con không rỗng của thuộc tính hợp lệ cho tag và scope. Không cho sửa ID qua thuộc tính. Luôn kiểm scope lại tại server kể cả khi schema phía agent đã đúng.

### Một request minh họa

```json
{
  "op_id": "rollout-02.turn-1.call-1",
  "expected_revision": 0,
  "tool": "update_element",
  "arguments": {
    "element_id": "right",
    "attributes": {"fill": "#FF8800"}
  }
}
```

Phản hồi công khai cho thao tác thành công có thể là

```json
{
  "ok": true,
  "revision": 1,
  "element_id": "right",
  "changed": ["fill"]
}
```

## Idempotency, lỗi và queue

- Khóa thao tác là `(session_id, op_id)`. Agent tạo ID từ rollout, turn và vị trí call. Một call ID do provider cấp có thể lặp ở nhiều lượt.
- Trước khi so revision hiện tại, kiểm receipt theo khóa và digest của request gốc. Cùng ID và cùng digest trả kết quả cũ kể cả sau khi revision tăng. Cùng ID khác digest trả 409. Call mới với arguments giống nhau vẫn là hành động mới.
- Serialize thao tác theo session. Kiểm revision, ghi blob tạm bất biến, validate, sau đó commit con trỏ revision và receipt trong cùng transaction. Blob mồ côi được dọn sau. Không replay mù nếu mất ACK. Nếu không xác minh được commit, cách ly phiên.
- 200 là receipt đồng bộ. 202 nhận job và poll theo ID. 400 do action không hợp lệ là tool error. 401/403 là lỗi cấu hình phải dừng. 409 phải reconcile. 429/503 dùng backoff có jitter và giới hạn deadline. Retry giữ nguyên operation ID.
- Pilot thử tối đa hai retry cho lỗi transport, ngoại trừ thao tác đang có job thì tiếp tục poll. Hết hạn phải đối chiếu receipt trước khi đóng phiên. Không gọi lại model chỉ vì verifier chậm.
- Nếu một rollout hạ tầng lỗi, khôi phục chính rollout đó khi an toàn. Nếu trainer yêu cầu G cố định và không phục hồi được, loại hoặc lấy lại cả nhóm theo contract. Ghi số lần thay và báo thiên lệch theo độ khó. Không padding bằng reward 0.
- `max_pending_responses` là giới hạn theo process Gym. `max_pending` của controller là tổng queued và running. Số worker render là mức song song thật. Tách metric cho ba tầng.

## Receipt

[Schema receipt](../contracts/receipt.schema.json) phân biệt `scored`, `policy_invalid`, `environment_error` và `task_invalid`. Ví dụ [receipt tổng hợp](../examples/receipts.jsonl) dùng cho contract test. Khi chạy thật, lưu thêm run, step, checkpoint, rollout, family, agent, revision, render digest, task hash, trạng thái terminal, policy sampling, phiên bản và thời gian từng tầng trong trace nội bộ liên kết bằng rollout ID.

Trước khi truyền scalar cho trainer, adapter kiểm schema, ID, profile và kết quả join. Phản hồi từ verify không được nhập lại vào history của policy. Giới hạn kích thước observation, giữ metadata cần thiết và trả cờ truncated nếu lược bớt element.
