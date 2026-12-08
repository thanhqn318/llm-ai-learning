# Giai đoạn 1: Mạng nơ-ron từ gốc (tuần 3–6)

> Mỗi tuần 4 buổi × khoảng 2 giờ. Quy tắc: xem video một lượt, **đóng video rồi tự gõ lại**, chỉ mở lại để kiểm tra khi bí.

## Tuần 3: Backpropagation (micrograd)

| Buổi | Học | Làm |
|---|---|---|
| 1 | Karpathy *micrograd*: đạo hàm số, đồ thị tính toán | Lớp `Value` với `+`, `*`, lưu `_prev`, `grad`. |
| 2 | Cùng video: backward cho từng phép toán, sắp xếp topo | Cài `backward()` với topological sort. Thêm `tanh`, `exp`, `pow`. |
| 3 | Neuron, Layer, MLP | Xây MLP từ `Value`. Huấn luyện phân loại tập 2 lớp (moons). |
| 4 | Kiểm chứng | So gradient của bạn với PyTorch trên cùng biểu thức. Lỗi hay gặp: quên cộng dồn (`+=`) gradient khi biến dùng nhiều lần. |

**Kiểm tra:** Backprop thực chất là gì? (chain rule áp dụng có hệ thống trên đồ thị). Vì sao hiệu quả hơn tính đạo hàm từng tham số? (dùng lại kết quả trung gian; chi phí backward cùng bậc với forward). Vì sao phải cộng dồn gradient?

## Tuần 4: Mô hình ngôn ngữ ký tự đầu tiên

| Buổi | Học | Làm |
|---|---|---|
| 1 | *makemore* phần 1: bigram bằng bảng đếm, negative log-likelihood | Thu thập 5–10 nghìn tên người Việt (nguồn công khai hoặc tự tổng hợp, nhớ tránh dữ liệu cá nhân thật). Làm bảng đếm bigram, tính NLL. |
| 2 | Bigram bằng mạng nơ-ron một lớp, one-hot, softmax | Chứng minh mạng một lớp hội tụ về gần bảng đếm. |
| 3 | *makemore* phần 2: MLP, embedding, train/dev/test split, tìm learning rate | Cài MLP nhiều ký tự ngữ cảnh. Dùng cách quét lr (lr finder). |
| 4 | Sinh tên, đánh giá | Sinh 50 tên, so sánh chất lượng bigram vs MLP bằng loss dev và mắt thường. |

**Kiểm tra:** Loss khởi đầu hợp lý là bao nhiêu và vì sao (≈ ln(vocab))? Vì sao tách train/dev/test? Embedding là gì về mặt toán học (bảng tra = nhân one-hot với ma trận)?

## Tuần 5: Chẩn đoán huấn luyện

| Buổi | Học | Làm |
|---|---|---|
| 1 | *makemore* phần 3: khởi tạo trọng số, loss "hockey stick", bão hòa tanh | In histogram activation từng lớp, thử khởi tạo sai/đúng (Kaiming, gain). |
| 2 | BatchNorm, LayerNorm, hiệu ứng điều hòa | Thêm BatchNorm, so sánh. Hiểu vì sao BatchNorm gây khó cho suy luận (running stats). |
| 3 | *makemore* phần 4: tự viết backward toàn bộ | Cài backward thủ công cho mạng 2 lớp và so với autograd. |
| 4 | Tổng hợp thành checklist | Viết **checklist chẩn đoán**: (1) overfit 1 batch nhỏ được không, (2) loss khởi đầu đúng không, (3) gradient có NaN/0 không, (4) tỉ lệ update/data ~1e-3, (5) learning rate, (6) dữ liệu/nhãn đúng không. |

**Kiểm tra:** Khi loss không giảm, kiểm tra gì, theo thứ tự nào? Vì sao mạng sâu cần normalization và residual? Vanishing/exploding gradient xảy ra khi nào?

## Tuần 6: PyTorch và regularization

| Buổi | Học | Làm |
|---|---|---|
| 1 | *makemore* phần 5 (WaveNet) và cấu trúc `nn.Module` | Viết lại mô hình bằng `nn.Module`. |
| 2 | Vòng lặp huấn luyện chuẩn: `zero_grad`, `backward`, `step`, scheduler, gradient clipping | Viết trainer có log, checkpoint, seed cố định. |
| 3 | Overfitting, dropout, weight decay, early stopping, đường cong học | Cố ý overfit rồi sửa bằng từng kỹ thuật, ghi biểu đồ. |
| 4 | Tổng kết | Viết README `nn-from-scratch`: các thí nghiệm, bảng kết quả, bài học. |

**Xong khi (cả giai đoạn):** có micrograd tự viết, mô hình sinh tên tiếng Việt, checklist chẩn đoán, repo gọn. Trả lời được 3 câu kiểm tra lớn của giai đoạn.

**Tài liệu:** Karpathy *Neural Networks: Zero to Hero* (micrograd, makemore 1–5), *Dive into Deep Learning* (d2l.ai) chương về MLP và tối ưu, tài liệu PyTorch (autograd, nn).
