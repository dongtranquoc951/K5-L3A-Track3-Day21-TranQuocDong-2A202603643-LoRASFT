# LAB 21 · LoRA SFT trên Qwen3-0.6B

- **Bài cá nhân** · TranQuocDong · L3A · LogiX-VN. [Thành viên và repo](../TEAM.md)
- **Lượt chạy** · Adapter huấn luyện trên Colab, Tesla T4, CUDA FP16. Các lượt chấm mang nhãn `live`.
- **Tệp nộp** · Adapter Colab trên Google Drive. Ba bản GGUF có link ở mục 4. [n21-lora.zip](https://drive.google.com/file/d/1KHKc26kozLaPz6mQKhaeVv2JX8veaG3e/view?usp=sharing)
- **Công cụ AI đã dùng** · ChatGPT (Codex) để đối chiếu log, kiểm tra số liệu và soạn báo cáo.

## 1 · Mask audit

Ở dòng `A-0002`, chế độ `decision` tính loss trên 37/1.194 token (3,1%), gồm lệnh `assign_vehicle` và token kết thúc. Kết quả tool được giữ làm ngữ cảnh. Prompt inference khớp phần đầu của dòng train. [Bản audit](mask_audit.md)

## 2 · Train

Pool N19 có 1.058 trajectory, còn 782 sau khi lọc verdict PASS và 727 sau khử trùng. Contract tool tạo 1.040 dòng, mỗi dòng kết thúc ở một quyết định của assistant. Tập train và dev tách theo `task_id`. Có 3,08% token được tính loss.

LoRA r=16, α=32, `all-linear`, dropout 0,05, learning rate 2e-4, 1 epoch, batch hiệu dụng 8, seed 21. Train 130 bước trong 679,6 giây (11,3 phút). Loss giảm từ 0,6446 ở bước 5 xuống 0,005 ở bước 130. Khả năng hoàn thành task được đo riêng trên dev bằng checker. [Log train](../results/train_meta.json)

## 3 · Base vs adapted

Mỗi contract dùng cùng 5 dev task ID cho các cấu hình, k=3, temperature 0,7. Task đạt pass³ khi cả ba lượt đều PASS. Token/lượt PASS tính tổng token prompt và output, gồm cả lượt hỏng, chia cho số lượt PASS.

| Contract | Cấu hình | pass³ | Token/lượt PASS |
|---|---|---:|---:|
| Tool | Base zero-shot | 0.40 | 4.556 |
| Tool | Base few-shot (4 ví dụ) | 0.60 | 6.444 |
| Tool | Adapted zero-shot | 0.80 | 2.468 |
| SQL | Base few-shot | 0.20 | 1.529 |
| SQL | Adapted few-shot | 0.40 | 1.096 |

Adapted vượt baseline tool mạnh nhất từ 3/5 lên 4/5 task đạt cả ba lượt và giảm 61,7% token trên mỗi lượt PASS. Regression SQL giữ nguyên bốn ví dụ few-shot, với số task đạt cả ba lượt tăng từ 1/5 lên 2/5. [Kết quả CP3](../results/summary.md)

## 4 · Export

| File | MB | pass³ | Lượt PASS |
|---|---:|---:|---:|
| Adapter trước export (HF) | — | 0.80 | 12/15 |
| [n21-f16.gguf](https://drive.google.com/file/d/1JDxIrULRa1GbY6_aTEgvOMK0kXWW2AAq/view?usp=sharing) | 1.198,2 | 0.80 | 12/15 |
| [n21-Q8_0.gguf](https://drive.google.com/file/d/1rF-WhUVGqhVS59LNzbp_fFQSPJQHXodA/view?usp=sharing) | 639,4 | 0.80 | 12/15 |
| [n21-Q4_K_M.gguf](https://drive.google.com/file/d/1jjybfPRfb8ieLhz7Xc5cOZ9u04fqnFjX/view?usp=sharing) | 396,7 | 0.80 | 14/15 |

Ba bản GGUF được chấm trên cùng 5 task tool và giữ pass³ ở 0,80. Q4_K_M đạt 14/15 lượt PASS. Task `A-0036` còn trượt một lượt vì xe chưa đổi trạng thái, nên chỉ 4/5 task PASS cả ba lượt. Log export ghi nhận chat template trong GGUF và `enable_thinking=false` ở lượt chấm. [Kết quả CP4](../results/export.json)

## 5 · Giới hạn

Phép đo dùng 5 trong 60 task dev mỗi contract và một seed train. Với lát cắt này, mỗi task làm pass³ thay đổi 20 điểm phần trăm. Kết luận áp dụng cho nhóm task và cấu hình đã đo.
