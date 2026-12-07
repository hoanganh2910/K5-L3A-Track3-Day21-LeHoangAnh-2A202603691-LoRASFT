# LAB 21 · Báo cáo

Lê Hoàng Anh · 2A202603691 · L3A · Bài cá nhân<br>
Đường tự do: orders train + benchmark · Model: Qwen/Qwen3-0.6B · Máy: Colab Tesla T4<br>
Repo: K5-L3A-Track3-Day21-LeHoangAnh-2A202603691-LoRASFT · Adapter: live, train trên Colab<br>
Công cụ AI: Copilot SDK. Link adapter/GGUF: chưa có link chia sẻ; không commit các file này vào Git.

## 1 · Mask audit

Train có 210 rows. Ở row mẫu, loss chỉ áp lên JSON completion và token kết thúc (37/122 token); prompt là ngữ cảnh. Mask `last` không bỏ row nào. Benchmark được tách theo group; overlap exact/near/same group là 0/0/0.

## 2 · Train

LoRA r=16, α=32, all-linear, learning rate 2e-4, 1 epoch · 210 rows · 1.2 phút · final train loss 0.04584. Loss phản ánh fit trên train, không phải khả năng tổng quát; kết luận dựa trên dev benchmark.

## 3 · Base vs adapted (k=3, 30 benchmark items)

| Model | Prompt | pass^k | Tokens / solved |
|---|---|---:|---:|
| Base (prompt tốt nhất) | few, 4 shots | 0.87 | 432 |
| Adapted | zero | 0.93 | 129 |
| Regression: LogiX SQL | few, base → adapted | 0.13 → 0.00 | — |

Adapted tăng pass^3 khoảng 0.07 so với base few-shot và giảm token/task giải được. Tuy nhiên regression SQL giảm từ 0.13 xuống 0.00, nên kết quả không phải cải thiện đồng đều trên mọi contract.

## 4 · Export

| Model | Kích thước | pass^k |
|---|---:|---:|
| HF trước export | — | 0.93 |
| custom-f16.gguf | 1198.2 MB | 0.93 |
| custom-Q8_0.gguf | 639.4 MB | 0.93 |
| custom-Q4_K_M.gguf | 396.7 MB | 0.93 |

Ba file GGUF giữ pass^3 trên cùng task IDs và đều có chat template. pass^1 sau export lần lượt là 0.94, 0.96 và 0.94, so với 0.93 của HF.

## 5 · Giới hạn

Benchmark chỉ có 30 item synthetic, một seed và k=3. Scorer JSON cho phép key thừa và lấy JSON đầu tiên nên có thể PASS dù câu trả lời còn văn bản dư; LogiX run riêng bị CUDA OOM và không thuộc các số liệu trong báo cáo này. Cần thêm link chia sẻ adapter/GGUF trước khi nộp.
