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

Trong dòng mẫu này, model chỉ được chấm điểm (tính loss) trên 37 trong 1194 token, khoảng 3%. Đó là đúng một lệnh gọi tool cuối cùng: `<tool_call>…</tool_call><|im_end|>`. Mọi thứ còn lại chỉ để model đọc làm ngữ cảnh: system prompt, câu hỏi của người dùng, các bước trước và kết quả tool trả về.

Kết quả tool không được tính loss vì nó do database trả về, không phải do model viết ra. Nếu bắt model học cả phần này, model sẽ quen tự bịa ra kết quả thay vì gọi tool rồi chờ kết quả thật.

Nếu dùng mode `everything`, cả 1194 token đều bị tính loss. Khi đó model tốn phần lớn công sức học chép lại system prompt và kết quả tool, còn phần quan trọng là chọn đúng tool chỉ chiếm khoảng 3% tín hiệu học.

Câu hỏi lúc chạy thật (inference) khớp đúng với phần đầu của văn bản lúc train, nên model được train đúng với cách nó sẽ được dùng. Nếu gộp cả cuộc hội thoại thành một dòng thì chỉ 1/4 lượt khớp như vậy. Đó là lý do mỗi quyết định được tách thành một dòng riêng.
