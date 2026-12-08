# Giai đoạn 2: Transformer và mô hình ngôn ngữ (tuần 7–12)

> Đây là giai đoạn quan trọng nhất. Mọi thứ phía sau (RAG, agent, fine-tune, chi phí) đều là hệ quả của cơ chế ở đây.
> Mỗi tuần có 4 buổi, mỗi buổi khoảng 2 giờ. Quy tắc: **mỗi buổi "Làm" bạn tự gõ, không copy.**

**Chuẩn bị trước tuần 7:** Python + PyTorch chạy được, GPU nếu có (Colab/Kaggle miễn phí vẫn đủ cho mini-GPT cỡ vài triệu tham số). Tạo repo `transformer-from-scratch` với thư mục `tokenizer/`, `gpt/`, `experiments/`, `notes/`.

---

## Tuần 7: Tokenization (BPE)

**Mục tiêu hiểu sâu:** vì sao văn bản phải bị cắt thành token, token ảnh hưởng thế nào đến chi phí, độ chính xác, và các "hành vi lạ" của LLM.

| Buổi | Học | Làm |
|---|---|---|
| 1 | Karpathy *Let's build the GPT Tokenizer* (phần 1: vì sao cần tokenizer, Unicode, UTF-8 byte) | Viết hàm chuyển chuỗi → UTF-8 bytes → danh sách int. In ra tiếng Việt có dấu (ký tự dựng sẵn vs tổ hợp) và đếm số byte. |
| 2 | Cùng video (phần BPE: gộp cặp phổ biến nhất) + bài báo Sennrich 2016 (đọc phần 3) | Tự cài `get_stats`, `merge`, `train(text, vocab_size)`. Không xem code của video khi gõ. |
| 3 | Video (regex pattern của GPT-2/4, special tokens) | Cài `encode` và `decode`. Test: `decode(encode(s)) == s` trên tiếng Việt, emoji, code. Thêm regex tách trước khi merge và so sánh kết quả. |
| 4 | Đọc nhanh về SentencePiece, WordPiece, vì sao byte-level BPE phổ biến | Train tokenizer trên 5–20 MB văn bản tiếng Việt (vocab 4k, 8k, 16k, 32k). Đếm số token cho cùng 10 đoạn văn so với `tiktoken`. Lập bảng. |

**Câu hỏi sâu (tự giải thích, đáp án gợi ý trong ngoặc):**
- Vì sao tiếng Việt thường tốn nhiều token hơn tiếng Anh ở tokenizer phổ biến? (dữ liệu huấn luyện tokenizer ít tiếng Việt → ít merge cho âm tiết có dấu → bị cắt thành byte/mảnh nhỏ.)
- Vì sao LLM đếm chữ cái trong từ kém? (mô hình thấy token, không thấy ký tự.)
- Vocab lớn hơn thì được gì, mất gì? (chuỗi ngắn hơn, attention rẻ hơn; nhưng embedding matrix lớn, token hiếm ít được huấn luyện.)
- Vì sao một số chuỗi như "SolidGoldMagikarp" gây hành vi lạ? (token tồn tại trong vocab nhưng gần như không xuất hiện trong dữ liệu huấn luyện mô hình.)

**Lỗi hay gặp:** quên xử lý special token; merge không dừng đúng khi hết cặp; so sánh số token mà không chuẩn hóa văn bản.

**Xong khi:** có bảng "số token / 1000 ký tự" cho tiếng Việt, tiếng Anh, code ở 4 mức vocab, và ghi chú giải thích số liệu.

---

## Tuần 8: Embedding và self-attention

**Mục tiêu hiểu sâu:** attention là gì về mặt tính toán và trực giác; vì sao chia √d; causal mask làm gì.

| Buổi | Học | Làm |
|---|---|---|
| 1 | *Let's build GPT* đoạn đầu: bigram, `nn.Embedding`, vòng lặp huấn luyện | Dựng bigram language model trên văn bản tiếng Việt. Sinh text, ghi loss khởi đầu (nên gần ln(vocab)). |
| 2 | Video: "mathematical trick" tính trung bình quá khứ bằng ma trận tam giác dưới, rồi self-attention | Cài lần lượt 3 phiên bản tính trung bình quá khứ (vòng for, ma trận tam giác, softmax có mask). Kiểm tra bằng nhau. |
| 3 | Q, K, V: "tôi đang tìm gì / tôi chứa gì / tôi sẽ đóng góp gì" | Cài 1 đầu attention. In ma trận attention (T×T) cho một câu và vẽ heatmap. |
| 4 | Bài *The Illustrated Transformer* của Jay Alammar | Thí nghiệm: không chia √d, d=64 vs d=512, quan sát độ lớn logits và độ "nhọn" của softmax. Ghi lại. |

**Câu hỏi sâu:**
- Vì sao dot product của Q và K có phương sai tăng theo d, và vì sao điều đó làm softmax bão hòa, gradient biến mất?
- Causal mask thực sự ngăn điều gì? Nếu bỏ mask khi huấn luyện, điều gì xảy ra ở lúc sinh?
- Attention là "trung bình có trọng số của V". Trọng số được tính từ cái gì? Nội dung hay vị trí?
- Self-attention khác convolution và RNN ở điểm nào về đường truyền thông tin giữa hai vị trí xa nhau?

**Lỗi hay gặp:** quên `transpose` K; mask áp sau softmax thay vì trước; nhầm chiều batch/time.

**Xong khi:** giải thích được toàn bộ luồng `x → Q,K,V → scores → mask → softmax → trọng số × V` bằng lời, và chỉ ra được shape tensor ở mỗi bước.

---

## Tuần 9: Khối Transformer hoàn chỉnh và mini-GPT

**Mục tiêu hiểu sâu:** vai trò từng thành phần (multi-head, MLP, residual, norm) và vì sao mạng sâu huấn luyện được.

| Buổi | Học | Làm |
|---|---|---|
| 1 | Multi-head attention: vì sao nhiều đầu nhỏ thay vì một đầu lớn | Cài multi-head (concat các đầu + projection). So sánh với 1 đầu cùng tổng số chiều. |
| 2 | MLP trong Transformer (mở rộng 4×, GELU), residual stream như "đường cao tốc chung" | Thêm MLP và residual. Thử bỏ residual rồi quan sát loss. |
| 3 | LayerNorm, pre-norm vs post-norm (Xiong et al. 2020, đọc phần tóm tắt) | Hoàn thiện khối, xếp N khối. Thử pre-norm và post-norm. |
| 4 | Dropout, weight tying, khởi tạo (scale theo 1/√(2·n_layer) cho projection cuối) | Huấn luyện mini-GPT trên corpus tiếng Việt (truyện, báo, 5–50 MB). Dùng tokenizer BPE của tuần 7. Lưu checkpoint, vẽ loss train/val. |

**Câu hỏi sâu:**
- Nếu mỗi khối là `x + f(x)`, thông tin và gradient đi qua mạng sâu thế nào? Vì sao điều này giúp huấn luyện?
- MLP và attention làm hai việc khác nhau. Việc nào là "trộn thông tin giữa các token", việc nào là "xử lý từng token"?
- Số tham số của mô hình nằm ở đâu nhiều nhất (embedding, attention, MLP)? Tự tính cho cấu hình của bạn rồi đối chiếu `sum(p.numel())`.

**Lỗi hay gặp:** loss ban đầu không gần ln(vocab) (khởi tạo sai); val loss tăng sớm (overfit trên corpus nhỏ → thêm dropout, giảm mô hình); NaN (lr quá cao, thiếu gradient clipping).

**Xong khi:** mini-GPT sinh ra văn bản có cấu trúc giống tiếng Việt, loss val được ghi lại, và bạn tính đúng số tham số bằng tay.

---

## Tuần 10: Mã hóa vị trí và thí nghiệm ablation

**Mục tiêu hiểu sâu:** vì sao Transformer cần thông tin vị trí và các cách cung cấp; học cách làm thí nghiệm khoa học nhỏ.

| Buổi | Học | Làm |
|---|---|---|
| 1 | Attention không có thứ tự (permutation-equivariant). Sin/cos và learned positional embedding | Chứng minh bằng code: hoán vị token, output hoán vị theo khi không có positional encoding. |
| 2 | RoPE: xoay Q và K theo góc phụ thuộc vị trí; thông tin vị trí tương đối nằm ở dot product. Đọc giải thích RoPE (bài báo RoFormer, phần 3) | Cài RoPE cho mini-GPT. |
| 3 | Phương pháp ablation: một biến mỗi lần, cùng seed, nhiều seed | Chạy: (a) không positional, (b) learned, (c) RoPE. Mỗi cấu hình ít nhất 2 seed. |
| 4 | Thí nghiệm tiếp | Chạy: bỏ residual, đổi số head (1, 4, 8), đổi số lớp. Lập bảng. Với mỗi kết quả, viết **giả thuyết trước** rồi đối chiếu. |

**Câu hỏi sâu:**
- Vì sao RoPE được dùng trong hầu hết LLM hiện đại thay cho learned absolute? (mã hóa vị trí tương đối, thuận lợi hơn cho kéo dài ngữ cảnh.)
- Mô hình có thể "ngoại suy" sang độ dài chưa từng huấn luyện không? Vì sao thường không?
- Chênh lệch loss 0.01 giữa hai cấu hình có đáng tin không? (cần nhiều seed, so sánh với độ lệch giữa các seed.)

**Xong khi:** có `experiments/RESULTS.md` với bảng, biểu đồ, và mỗi dòng có lời giải thích; kể cả kết quả bạn dự đoán sai.

---

## Tuần 11: Sinh văn bản và chi phí suy luận

**Mục tiêu hiểu sâu:** cách mô hình "chọn" token và vì sao ảo giác xảy ra; vì sao context dài đắt.

| Buổi | Học | Làm |
|---|---|---|
| 1 | Greedy, beam, sampling; temperature; top-k; top-p (Holtzman 2019) | Cài `generate()` với temperature, top-k, top-p. Vẽ phân phối xác suất token tiếp theo tại vài vị trí. |
| 2 | Tại sao mô hình tự tin mà vẫn sai: mục tiêu huấn luyện là khả năng xảy ra (likelihood), không phải sự thật | Thí nghiệm: hỏi mô hình (mini-GPT hoặc mô hình nhỏ công khai) các câu mà dữ liệu ít, quan sát xác suất token đầu. So sánh độ tự tin với độ đúng. |
| 3 | KV cache: khi sinh token thứ t, K và V của các token trước không đổi | Cài KV cache cho mini-GPT. Đo thời gian sinh 500 token trước và sau. |
| 4 | Chi phí attention O(n²) về tính toán, KV cache tăng tuyến tính theo n về bộ nhớ. Đọc tóm tắt FlashAttention (ý tưởng: không ghi ma trận T×T ra bộ nhớ chậm) | Tính tay: mô hình 32 lớp, 32 head, head_dim 128, fp16, context 32k → KV cache bao nhiêu GB cho 1 request? |

**Câu hỏi sâu:**
- Temperature = 0 có đồng nghĩa với "luôn đúng" không? Vì sao không?
- Vì sao chi phí đầu vào (prefill) và đầu ra (decode) khác nhau về bản chất?
- Công thức KV cache: `2 × n_layer × n_kv_head × head_dim × seq_len × bytes`. Vì sao GQA (grouped-query attention) giảm được con số này?

**Xong khi:** có bảng benchmark KV cache và bài tính bộ nhớ có đáp số đúng; giải thích được "vì sao prompt dài đắt và chậm".

---

## Tuần 12: Củng cố bằng tài liệu gốc

| Buổi | Học | Làm |
|---|---|---|
| 1 | Đọc *Attention Is All You Need* (lần này đọc hết, hiểu từng công thức nhờ đã tự cài) | Đánh dấu chỗ nào trong bài báo khác với mini-GPT của bạn (encoder-decoder, post-norm, sin/cos). |
| 2 | Sách Raschka *Build a LLM from Scratch* (chương về attention và GPT) hoặc CS336 bài 1–2 | So sánh code của sách với code của bạn, ghi các khác biệt. |
| 3 | Đọc về GQA, SwiGLU, RMSNorm (những thay đổi của các LLM hiện đại so với bản gốc) | Nâng cấp mini-GPT: RMSNorm + SwiGLU. Đo khác biệt. |
| 4 | Viết bài tổng kết | Viết blog "Giải thích Transformer cho lập trình viên chưa biết ML" (5 phút đọc). Nhờ một người hoặc AI agent đóng vai người đọc và đặt câu hỏi ngược lại. |

**Bài kiểm tra cuối giai đoạn (trả lời miệng, không nhìn tài liệu):**
1. Giải thích attention trong 5 phút cho người chưa biết ML.
2. Vì sao Transformer huấn luyện song song được còn RNN thì không?
3. Vì sao mô hình có thể sai mà vẫn tự tin?
4. Vì sao context càng dài càng chậm, càng đắt? KV cache giải quyết được phần nào, không giải quyết được phần nào?
5. Tính số tham số của một mô hình với cấu hình cho trước.
6. Vì sao tiếng Việt tốn nhiều token hơn và hệ quả về chi phí là gì?

**Dấu hiệu đã sẵn sàng sang giai đoạn sau:** bạn trả lời được 5/6 câu mà không phải suy nghĩ lâu, và repo có đủ tokenizer, mini-GPT, bảng thí nghiệm, bài blog.

---

## Tài liệu tổng hợp giai đoạn 2
- Karpathy: *Let's build GPT*, *Let's build the GPT Tokenizer* (repo `nanoGPT`, `minbpe`).
- Jay Alammar: *The Illustrated Transformer*, *The Illustrated GPT-2*.
- Raschka: *Build a Large Language Model (From Scratch)* và repo đi kèm.
- Stanford CS336: *Language Modeling from Scratch*.
- Bài báo: Attention Is All You Need; BPE (Sennrich 2016); RoFormer (RoPE); The Curious Case of Neural Text Degeneration; FlashAttention (đọc tóm tắt).
- Tùy chọn nâng cao: Anthropic *A Mathematical Framework for Transformer Circuits*.
