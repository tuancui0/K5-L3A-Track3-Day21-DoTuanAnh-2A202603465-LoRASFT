# LAB 21 · Báo cáo (1 trang)

Nhóm: Đỗ Tuấn Anh (cá nhân) · Máy: Colab T4 · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-DoTuanAnh-2A202603465-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1OZ9gzHQT6GxzbpzLtGI5nWm5koN8J2S5?usp=sharing (thư mục `lab21_out`: adapter `n21-lora` + results; file GGUF không được chép lên Drive trước khi phiên Colab đóng) · Công cụ AI đã dùng: Claude Code (hỗ trợ chạy lệnh, sửa notebook, soạn nháp báo cáo; mọi số lấy từ `results/`)

## 1 · Mask audit
Chỉ quyết định cuối của mỗi dòng (`<tool_call>…</tool_call><|im_end|>`) mang loss: 37/1194 token (3,1%) ở row mẫu A-0002. System prompt, câu hỏi, các lượt trước và mọi tool result chỉ là context, vì tool result là lời của môi trường; train lên nó dạy model tự bịa observation. Prompt lúc inference là prefix của text lúc train.

## 2 · Train
Config: r=16, α=32, target all-linear, lr 2e-4, **0,5 epoch** (giảm từ 1 epoch để kịp chạy trên Colab miễn phí) · rows: 1040 (pool 1058 trajectory → 782 sau lọc verdict → 727 sau khử trùng → 1040 dòng quyết định; tách theo `task_id`, task dev không vào train) · thời gian: không ghi lại (không lưu output ô train).
Loss giảm chỉ cho biết model chép lại dữ liệu train tốt hơn, không cho biết nó gọi tool đúng trên task chưa thấy, nên adapter được đánh giá bằng pass^k trên dev ở bước 3 chứ không bằng loss.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

20 dev task mỗi contract (`--limit 20`), temperature 0.7, cùng task IDs cho base và adapted.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.35 | 11072 |
| adapted | zero | 0.85 | 3260 |
| regression: contract còn lại | base → adapted | 0.20 → 0.15 | |

Base zero-shot chỉ đạt pass^k 0.15, few-shot 0.35, nên baseline cần thắng là few-shot.
Kết luận: trên contract A (tool-call), adapter với prompt zero thắng rõ prompt mạnh nhất của base (0.85 so với 0.35 pass^k) và tốn ít token hơn khoảng 3,4 lần cho mỗi task giải được (3260 so với 11072), vì không cần 4 ví dụ trong prompt (1028 so với 1920 token prompt mỗi call). Đổi lại, trên contract B (SQL, không train) pass^k giảm từ 0.20 xuống 0.15 (−0.05), trong khi pass^1 tăng nhẹ 0.30 → 0.33 và format 0.63 → 0.75. Với 20 task, chênh 0.05 chỉ là 1 task, nên mình coi đây là dấu hiệu regression nhẹ (kém ổn định hơn qua k lượt) chứ chưa chắc chắn.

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
- Train 0,5 epoch thay vì 1 epoch của cấu hình chuẩn, nên chưa biết adapter 1 epoch có hơn hay regression SQL nặng hơn.
- Một lần chạy trước đó (runtime Colab bị reset, mất file) cho số khác; báo cáo này chỉ dùng số của lần chạy có file trong `results/`.
- Không chạy bonus (sweep, `--no-template-kwargs`, train cả hai contract).
