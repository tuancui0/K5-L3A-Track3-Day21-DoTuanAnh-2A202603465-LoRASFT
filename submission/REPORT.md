# LAB 21 · Báo cáo (1 trang)

Nhóm: Đỗ Tuấn Anh (cá nhân) · Máy: Colab T4 · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-DoTuanAnh-2A202603465-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1OZ9gzHQT6GxzbpzLtGI5nWm5koN8J2S5?usp=sharing (thư mục `lab21_out`: adapter `n21-lora` + results; file GGUF không được chép lên Drive trước khi phiên Colab đóng) · Công cụ AI đã dùng: Claude Code (hỗ trợ chạy lệnh, sửa notebook, soạn nháp báo cáo; mọi số lấy từ `results/`)

## 1 · Mask audit
Chỉ quyết định cuối của mỗi dòng (`<tool_call>…</tool_call><|im_end|>`) mang loss: 37/1194 token (3,1%) ở row mẫu A-0002. System prompt, câu hỏi, các lượt trước và mọi tool result chỉ là context, vì tool result là lời của môi trường; train lên nó dạy model tự bịa observation. Prompt lúc inference là prefix của text lúc train.

## 2 · Train
Config: r=16, α=32, target all-linear, lr 2e-4, 1 epoch · rows: 1040 (pool 1058 trajectory → 782 sau lọc verdict → 727 sau khử trùng → 1040 dòng quyết định; tách theo `task_id`, task dev không vào train) · thời gian: không ghi lại (không lưu output ô train).
Loss giảm chỉ cho biết model chép lại dữ liệu train tốt hơn, không cho biết nó gọi tool đúng trên task chưa thấy, nên adapter được đánh giá bằng pass^k trên dev ở bước 3 chứ không bằng loss.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

20 dev task mỗi contract (`--limit 20`), temperature 0.7, cùng task IDs cho base và adapted.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.35 | 11072 |
| adapted | zero | 0.85 | 3260 |
| regression: contract còn lại | base → adapted | 0.20 → 0.15 | |

Base zero-shot chỉ đạt pass^k 0.15, few-shot 0.35, nên baseline cần thắng là few-shot.
Kết luận:
- **Có, fine-tune thắng.** Trên việc gọi tool (contract A), model đã fine-tune giải đúng ổn định cả 3 lượt ở 85% số task (pass^k 0.85). Model gốc dù được cho 4 ví dụ mẫu (cách prompt tốt nhất của nó) chỉ đạt 35% (0.35).
- **Rẻ hơn.** Model fine-tune không cần ví dụ mẫu trong prompt (khoảng 1028 so với 1920 token mỗi lần gọi), nên mỗi task giải được chỉ tốn khoảng 3260 token, so với 11072 của model gốc, tức ít hơn khoảng 3,4 lần.
- **Cái giá phải trả có thể là SQL kém đi một chút.** Ở SQL (contract B, không được train), tỉ lệ đúng cả 3 lượt giảm từ 0.20 xuống 0.15, dù tỉ lệ đúng một lượt lại tăng nhẹ (0.30 → 0.33). Với 20 task, mức chênh này chỉ là 1 task, nên mình chưa dám khẳng định adapter làm hỏng SQL. Chỉ có thể nói nó có vẻ kém ổn định hơn một chút.

## 4 · Export
Round-trip trên 10 dev task đầu (`--limit 10`), k = 3, so với adapter HF trên đúng 10 task đó.

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.80 |
| n21-f16.gguf | 1198.2 | 0.80 |
| n21-Q4_K_M.gguf | 396.7 | 0.80 |

Export không làm mất điểm trên slice này: f16 và Q4_K_M đều giữ pass^k 0.80 (pass^1 0.87) như trước export, và file GGUF mang chat template (`template_in_gguf: true`, có gửi `enable_thinking=false`). Q4_K_M nhỏ hơn khoảng 3 lần so với f16 mà không mất điểm, nhưng 10 task là quá ít để thấy khác biệt nhỏ.

## 5 · Điều chúng tôi chưa chắc
- Mẫu nhỏ: so sánh chỉ trên 20 task mỗi contract, export chỉ 10 task, k = 3, một seed train và một lần đánh giá ở temperature 0.7. Khác biệt cỡ 0.05 (1 task) không đáng tin.
- Chỉ một cấu hình train (r=16, lr 2e-4, 1 epoch), không sweep, nên chưa biết regression SQL có do cấu hình này hay không.
- Một lần chạy trước đó (runtime Colab bị reset, mất file) cho số khác; báo cáo này chỉ dùng số của lần chạy có file trong `results/`.
- Không chạy bonus (sweep, `--no-template-kwargs`, train cả hai contract).
