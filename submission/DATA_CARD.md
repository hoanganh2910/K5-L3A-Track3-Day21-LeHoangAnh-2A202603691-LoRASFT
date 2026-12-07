# Data card · orders (đường tự do)

## Dữ liệu train
- Nguồn: 240 ví dụ synthetic do `examples/free/make_orders.py` sinh từ template, tên sản phẩm, tỉnh/thành và lựa chọn giao nhanh/chậm; không dùng dữ liệu khách hàng hoặc dataset ngoài.
- License, quyền dùng: dữ liệu được tạo cho bài lab trong repo; không có nguồn hay license dữ liệu bên thứ ba.
- Số example → số row train: 210 → 210 · token p50 / p95: 121 / 127 · share được tính loss: 30.84%.
- Tách theo group/template với seed 21 thành 210 train và 30 dev. Dùng mask `last`; 0 row train bị bỏ.

## Benchmark
- Đo trích xuất tên sản phẩm, số lượng, tỉnh/thành và chọn giao nhanh từ tin nhắn tiếng Việt thành JSON.
- Nguồn và số item: `data/custom/dev.jsonl`, 30 items · scorer: `json` · ngưỡng PASS: 1.0.
- Held-out bằng split theo group/template; overlap exact / near / same group = 0 / 0 / 0.
- Scorer yêu cầu đủ key và giá trị tham chiếu nhưng cho phép key thừa, đồng thời lấy JSON đầu tiên trong phản hồi. Vì vậy JSON đúng kèm văn bản dư vẫn có thể PASS; cách biểu diễn giá trị tương đương nhưng khác chuẩn hóa có thể FAIL.

## Regression
- Đo LogiX SQL, contract không được train. pass^3 base few-shot là 0.13; adapted là 0.00.
