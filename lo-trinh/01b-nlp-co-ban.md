# Giai đoạn 1b (tùy chọn): NLP cơ bản, cầu nối sang Transformer (tuần 6.5, khoảng 1 tuần)

> Nằm giữa giai đoạn 1 và 2. Mục tiêu: hiểu **vì sao Transformer ra đời**, bằng cách đi qua những gì có trước nó. Nếu thiếu thời gian, đọc phần "Học" và làm bài ở buổi 2 và 3, bỏ qua phần còn lại.
> Ảnh tham khảo: [roadmap](../tai-lieu/roadmap-llm-agents.png), [cần hiểu](../tai-lieu/can-hieu-nlp-co-ban.png), [NLP tasks](../tai-lieu/nlp-tasks.png).

| Buổi | Học | Làm |
|---|---|---|
| 1 | **Biểu diễn văn bản cổ điển:** tiền xử lý (chuẩn hóa Unicode, bỏ ký tự thừa, tách từ), bag-of-words, TF-IDF. Hạn chế: không hiểu nghĩa, vector rất thưa và dài | Dùng `scikit-learn`: vector hóa 20–50 câu tiếng Việt bằng TF-IDF, xếp hạng độ giống bằng cosine. Ghi lại ví dụ hai câu cùng nghĩa nhưng khác từ bị chấm thấp. |
| 2 | **Word embedding (word2vec):** học vector cho từ bằng cách dự đoán từ lân cận ("bạn là ai qua bạn bè của bạn"). Vector dày, ~100–300 chiều, từ gần nghĩa nằm gần nhau | Dùng thư viện `gensim` huấn luyện word2vec nhỏ trên văn bản tiếng Việt, hoặc dùng vector có sẵn. Tìm từ gần nghĩa với vài từ; thử phép cộng/trừ vector. Ghi nhận chỗ nó sai. |
| 3 | **Từ embedding đến mô hình chuỗi:** RNN/LSTM đọc từng từ theo thứ tự, mang một "trạng thái" (hidden state). Vấn đề: chậm vì tuần tự, quên thông tin xa. Seq2seq (encoder–decoder) và attention ra đời để giải quyết, rồi Transformer bỏ luôn phần tuần tự | Viết RNN nhỏ bằng PyTorch (hoặc dùng `nn.LSTM`) để sinh tên ký tự như ở tuần 4. So loss với MLP. Vẽ sơ đồ seq2seq có attention. |
| 4 | **Bản đồ các bài toán NLP:** gán nhãn từ (tokenization, NER, POS), phân tích câu (parsing), phân loại văn bản (sentiment, intent, topic), sinh văn bản (dịch, tóm tắt, QA), so khớp cặp văn bản (similarity, NLI). Xem ảnh `nlp-tasks.png` | Với mỗi nhóm, tự nghĩ **một ví dụ trong công việc của bạn**. Chọn một nhóm và thử bằng một LLM qua API (ví dụ phân loại cảm xúc 20 câu tiếng Việt), ghi kết quả. |

## Câu hỏi kiểm tra
1. TF-IDF không hiểu điều gì mà embedding hiểu được? Cho ví dụ.
2. Vì sao RNN khó huấn luyện song song còn Transformer thì được?
3. Attention ban đầu được thêm vào seq2seq để giải quyết vấn đề gì? (nút thắt cổ chai khi nén cả câu vào một vector.)
4. Trong nhóm bài toán NLP, nhóm nào ngày nay thường được giải bằng một LLM duy nhất thay vì mô hình riêng?

## Xong khi
Giải thích được dòng thời gian **BoW/TF-IDF → word2vec → RNN/LSTM → seq2seq + attention → Transformer** trong 5 phút, với một nhược điểm của mỗi bước dẫn đến bước kế tiếp.

## Tài liệu
- Jay Alammar: *The Illustrated Word2vec*, *Visualizing A Neural Machine Translation Model (Seq2seq with Attention)*.
- Christopher Olah: *Understanding LSTM Networks*.
- Stanford CS224N (bài giảng đầu về word vectors và RNN), tài liệu `scikit-learn` và `gensim`.
- Với tiếng Việt: thư viện `underthesea`, `pyvi` (tách từ).
