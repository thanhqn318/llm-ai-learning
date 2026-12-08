# Giai đoạn 0: Toán đủ dùng (tuần 1–2)

> Mục tiêu: đọc hiểu được công thức trong bài báo và code, không phải làm toán học thuật. Mỗi tuần 4 buổi × khoảng 2 giờ. **Mỗi khái niệm phải gắn với một dòng code NumPy.**

## Tuần 1: Đại số tuyến tính

| Buổi | Học | Làm |
|---|---|---|
| 1 | 3Blue1Brown *Essence of Linear Algebra* tập 1–5 (vector, tổ hợp tuyến tính, ma trận như phép biến đổi, nhân ma trận) | Dùng NumPy: tạo phép quay/co giãn 2D, áp dụng lên một tập điểm, vẽ trước/sau. |
| 2 | Tập 6–10 (định thức, nghịch đảo, hạng, không gian cột, dot product, tích có hướng) | Tự cài nhân ma trận bằng 3 vòng for, so tốc độ với `@`. Tính rank bằng SVD. |
| 3 | Tập 11–16 (đổi cơ sở, trị riêng/vector riêng) + trực giác SVD | Phân rã SVD một ma trận ảnh, giữ k giá trị kỳ dị, quan sát chất lượng ảnh theo k. Đây là trực giác cho LoRA (giai đoạn 3). |
| 4 | Dot product và cosine similarity là thước đo độ giống nhau | Embed 5 câu (có thể dùng vector giả), xếp hạng bằng cosine. Giải thích vì sao chuẩn hóa vector thì dot = cosine. |

**Kiểm tra:** Vì sao dot product đo "mức độ cùng hướng"? Rank của ma trận nói gì? Nhân ma trận (m×n)(n×p) cho shape gì và vì sao?

## Tuần 2: Giải tích và xác suất

| Buổi | Học | Làm |
|---|---|---|
| 1 | 3Blue1Brown *Essence of Calculus* (đạo hàm, chain rule); đạo hàm riêng và gradient (Khan Academy hoặc MML chương 5) | Tính tay gradient của f(x,y)=x²y+sin(y). Kiểm bằng đạo hàm số `(f(x+h)-f(x-h))/2h`. |
| 2 | Chain rule nhiều tầng, đồ thị tính toán | Tính tay gradient của một mạng 1 lớp ẩn với MSE; kiểm bằng numerical gradient. |
| 3 | Xác suất: phân phối, kỳ vọng, phương sai, xác suất có điều kiện, Bayes (StatQuest hoặc MML chương 6) | Mô phỏng Monte Carlo: kiểm chứng kỳ vọng và phương sai của tổng nhiều biến ngẫu nhiên. |
| 4 | Entropy, cross-entropy, KL divergence, log-likelihood; softmax | Cài `softmax` ổn định số (trừ max), `cross_entropy`, và đạo hàm của softmax+CE (kết quả gọn `p - y`). Kiểm bằng numerical gradient. |

**Kiểm tra:** Cross-entropy loss tối ưu điều gì về mặt xác suất? (cực đại hóa log-likelihood của dữ liệu). Vì sao softmax dùng hàm mũ? (mọi giá trị dương, khuếch đại chênh lệch, đạo hàm đẹp, liên hệ với phân phối Boltzmann/log-odds). Vì sao gradient của softmax+CE là `p - y`?

**Xong khi:** trả lời được các câu trên bằng lời và có notebook `math-foundations.ipynb` chạy được.

**Tài liệu:** 3Blue1Brown (hai loạt trên), *Mathematics for Machine Learning* (chương 2, 5, 6), StatQuest (xác suất, entropy).
