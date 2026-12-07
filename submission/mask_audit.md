# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở chế độ `decision`, chỉ 37 trong tổng số 1194 token (~3,1%) được tính loss, gồm lời gọi `assign_vehicle` cho lô `LX-0260` và token kết thúc lượt. Lời gọi `find_vehicles` ở lượt trước và danh sách xe mà công cụ trả về được giữ làm ngữ cảnh để mô hình chọn xe. Phản hồi công cụ được loại khỏi loss vì dữ liệu đó do môi trường cung cấp, còn mục tiêu huấn luyện ở mẫu này là quyết định của trợ lý. Nếu dùng chế độ `everything`, cả 1194 token đều được tính loss, khiến mô hình học cả cách sinh lại phản hồi của công cụ. Prompt inference là tiền tố của mẫu huấn luyện ở quyết định đang kiểm tra, còn khi render cả trajectory thì điều kiện này chỉ đúng ở 1/4 lượt.
