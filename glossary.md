# Bảng thuật ngữ LLM & AI (Anh – Việt)

Cách dùng: gặp từ lạ trong tài liệu, tra ở đây trước. Từ nào chưa có, nhờ agent thêm vào (xem `CLAUDE.md`). Cột "Giai đoạn" cho biết nơi bạn gặp từ đó lần đầu.

## Toán và học máy cơ bản (GĐ 0–1)
| English | Tiếng Việt | Giải thích ngắn | GĐ |
|---|---|---|---|
| vector | vector | danh sách số, biểu diễn một điểm/hướng | 0 |
| matrix | ma trận | bảng số; nhân ma trận = biến đổi vector | 0 |
| dot product | tích vô hướng | nhân từng cặp rồi cộng; lớn khi hai vector cùng hướng | 0 |
| cosine similarity | độ tương đồng cosine | dot product của hai vector đã chuẩn hóa độ dài | 0 |
| rank (of matrix) | hạng ma trận | số chiều thông tin độc lập thực sự | 0 |
| SVD | phân rã giá trị kỳ dị | tách ma trận thành các thành phần xếp theo độ quan trọng | 0 |
| derivative / gradient | đạo hàm / gradient | độ dốc; gradient chỉ hướng làm hàm tăng nhanh nhất | 0 |
| chain rule | quy tắc chuỗi | cách tính đạo hàm của hàm lồng nhau, nền tảng của backprop | 0 |
| probability distribution | phân phối xác suất | cách xác suất chia cho các kết quả có thể | 0 |
| expectation | kỳ vọng | giá trị trung bình có trọng số xác suất | 0 |
| entropy | entropy | mức "bất ngờ" trung bình của một phân phối | 0 |
| cross-entropy | cross-entropy | mức bất ngờ khi dùng phân phối dự đoán để giải thích dữ liệu thật; làm loss | 0 |
| KL divergence | độ phân kỳ KL | đo hai phân phối khác nhau bao nhiêu | 0 |
| log-likelihood | log khả năng xảy ra | log xác suất mô hình gán cho dữ liệu | 0 |
| softmax | softmax | biến danh sách số thành xác suất cộng bằng 1 | 0 |
| neural network | mạng nơ-ron | chuỗi phép nhân ma trận xen hàm phi tuyến | 1 |
| neuron / layer | nơ-ron / lớp | đơn vị tính / nhóm đơn vị tính cùng tầng | 1 |
| activation function | hàm kích hoạt | hàm phi tuyến (ReLU, tanh, GELU) | 1 |
| parameter / weight | tham số / trọng số | số mô hình học được | 1 |
| bias | độ lệch (bias) | tham số cộng thêm, không nhân với đầu vào | 1 |
| loss function | hàm mất mát | đo mô hình sai bao nhiêu; huấn luyện = giảm loss | 1 |
| gradient descent | hạ gradient | cập nhật tham số ngược hướng gradient | 1 |
| backpropagation (backprop) | lan truyền ngược | tính gradient mọi tham số bằng chain rule | 1 |
| learning rate | tốc độ học | độ lớn mỗi bước cập nhật | 1 |
| batch / mini-batch | lô | nhóm mẫu xử lý cùng lúc mỗi bước | 1 |
| epoch | epoch (vòng) | một lần duyệt hết dữ liệu huấn luyện | 1 |
| overfitting | quá khớp | học thuộc dữ liệu train, kém trên dữ liệu mới | 1 |
| regularization | điều hòa | kỹ thuật chống overfit | 1 |
| dropout | dropout | tắt ngẫu nhiên một số nơ-ron khi train | 1 |
| weight decay | suy giảm trọng số | phạt trọng số lớn | 1 |
| train / validation / test set | tập huấn luyện / kiểm định / kiểm thử | ba phần dữ liệu để học / chỉnh / đánh giá cuối | 1 |
| initialization | khởi tạo | giá trị ban đầu của trọng số | 1 |
| BatchNorm / LayerNorm | chuẩn hóa theo lô / theo lớp | giữ phân phối activation ổn định | 1 |
| vanishing / exploding gradient | gradient biến mất / bùng nổ | gradient quá nhỏ/lớn qua nhiều lớp | 1 |
| residual connection | kết nối tắt | cộng đầu vào vào đầu ra của khối: x + f(x) | 1 |
| autograd | tự động tính đạo hàm | thư viện tự tính gradient | 1 |
| tensor | tensor | mảng nhiều chiều (mở rộng của ma trận) | 1 |

## Transformer và mô hình ngôn ngữ (GĐ 2)
| English | Tiếng Việt | Giải thích ngắn | GĐ |
|---|---|---|---|
| language model | mô hình ngôn ngữ | mô hình dự đoán token tiếp theo | 2 |
| token | token | đơn vị văn bản mô hình xử lý (mảnh từ/ký tự) | 2 |
| tokenizer / tokenization | bộ tách token / tách token | chuyển văn bản ↔ danh sách số nguyên | 2 |
| BPE (byte-pair encoding) | mã hóa cặp byte | gộp dần cặp ký tự phổ biến thành token | 2 |
| vocabulary (vocab) | từ vựng | tập token mô hình biết | 2 |
| embedding | embedding (vector nhúng) | vector biểu diễn một token/đoạn văn | 2 |
| self-attention | tự chú ý | mỗi token lấy thông tin từ các token khác theo độ liên quan | 2 |
| query / key / value (Q, K, V) | truy vấn / khóa / giá trị | ba vector mỗi token dùng trong attention | 2 |
| causal mask | mặt nạ nhân quả | chặn token nhìn thấy token tương lai | 2 |
| multi-head attention | attention nhiều đầu | nhiều attention song song, mỗi đầu học kiểu quan hệ khác | 2 |
| positional encoding | mã hóa vị trí | cho mô hình biết thứ tự token | 2 |
| RoPE | mã hóa vị trí xoay | mã hóa vị trí bằng xoay Q, K | 2 |
| MLP / feed-forward | mạng truyền thẳng | phần xử lý riêng từng token trong khối Transformer | 2 |
| Transformer block | khối Transformer | attention + MLP + residual + norm | 2 |
| context window | cửa sổ ngữ cảnh | số token tối đa mô hình xử lý một lần | 2 |
| logits | logits | điểm thô trước softmax | 2 |
| temperature | nhiệt độ | điều chỉnh độ ngẫu nhiên khi chọn token | 2 |
| top-k / top-p (nucleus) | top-k / top-p | chỉ chọn trong k token / nhóm token đủ xác suất p | 2 |
| greedy decoding | giải mã tham lam | luôn chọn token xác suất cao nhất | 2 |
| hallucination | ảo giác | mô hình sinh nội dung sai nhưng nghe hợp lý | 2 |
| KV cache | bộ nhớ đệm KV | lưu K, V của token cũ để không tính lại | 2 |
| inference | suy luận | chạy mô hình đã huấn luyện để sinh kết quả | 2 |
| ablation | thí nghiệm loại bỏ | bỏ/đổi một thành phần để xem tác dụng | 2 |
| GQA | attention nhóm truy vấn | nhiều đầu Q chia sẻ ít đầu K,V, giảm KV cache | 2 |
| FlashAttention | FlashAttention | cách tính attention nhanh, tiết kiệm bộ nhớ | 2 |

## Huấn luyện mô hình (GĐ 3)
| English | Tiếng Việt | Giải thích ngắn | GĐ |
|---|---|---|---|
| pretraining | tiền huấn luyện | huấn luyện trên lượng dữ liệu rất lớn để dự đoán token | 3 |
| base model | mô hình nền | mô hình sau pretraining, chưa biết làm trợ lý | 3 |
| instruct / chat model | mô hình hướng dẫn / chat | mô hình đã được dạy làm theo chỉ dẫn | 3 |
| SFT (supervised fine-tuning) | tinh chỉnh có giám sát | dạy bằng các cặp (câu hỏi, câu trả lời mẫu) | 3 |
| RLHF | học tăng cường từ phản hồi người | tối ưu mô hình theo sở thích con người | 3 |
| reward model | mô hình phần thưởng | mô hình chấm điểm câu trả lời | 3 |
| DPO | tối ưu theo sở thích trực tiếp | thay thế RLHF, học từ cặp tốt/xấu | 3 |
| sycophancy | xu nịnh | mô hình chiều theo người dùng dù họ sai | 3 |
| scaling laws | quy luật mở rộng | quan hệ giữa kích thước, dữ liệu, compute và loss | 3 |
| fine-tuning | tinh chỉnh | huấn luyện thêm mô hình có sẵn | 3 |
| LoRA / QLoRA | LoRA / QLoRA | tinh chỉnh bằng ma trận hạng thấp (QLoRA thêm nén 4-bit) | 3 |
| few-shot / zero-shot | vài ví dụ / không ví dụ | đưa vài / không ví dụ mẫu trong prompt | 3 |
| chain-of-thought | chuỗi suy luận | cho mô hình suy nghĩ từng bước trước khi trả lời | 3 |
| benchmark | bộ đánh giá chuẩn | bộ bài kiểm tra dùng chung để so sánh mô hình | 3 |
| contamination | nhiễm dữ liệu | dữ liệu test lọt vào dữ liệu train | 3 |

## Suy luận và hệ thống (GĐ 4, 7)
| English | Tiếng Việt | Giải thích ngắn | GĐ |
|---|---|---|---|
| prefill / decode | pha nạp prompt / pha sinh token | xử lý prompt song song / sinh từng token | 4 |
| latency | độ trễ | thời gian chờ | 4 |
| TTFT | thời gian đến token đầu | từ lúc gửi đến khi có token đầu tiên | 4 |
| throughput | thông lượng | số token/request xử lý mỗi giây | 4 |
| quantization | lượng tử hóa | giảm độ chính xác số (fp16→int4) để tiết kiệm bộ nhớ | 4 |
| batching | gom lô | xử lý nhiều request cùng lúc | 4 |
| PagedAttention | PagedAttention | quản lý KV cache theo trang, giảm lãng phí bộ nhớ | 4 |
| speculative decoding | giải mã dự đoán trước | mô hình nhỏ đoán trước, mô hình lớn kiểm tra | 4 |
| prompt caching | lưu đệm prompt | tái dùng phần prompt lặp lại, rẻ và nhanh hơn | 4 |
| self-host | tự lưu trữ | tự chạy mô hình trên hạ tầng của mình | 4 |
| endpoint | điểm cuối API | URL nhận request | 7 |
| tracing / observability | truy vết / khả năng quan sát | ghi lại từng bước để debug và đo | 7 |
| rate limit | giới hạn tần suất | giới hạn số request mỗi khoảng thời gian | 7 |
| retry / backoff | thử lại / giãn cách | gọi lại khi lỗi, chờ lâu dần | 7 |
| container / Docker | container | gói ứng dụng cùng môi trường để chạy ở đâu cũng giống nhau | 7 |

## RAG và truy xuất (GĐ 5)
| English | Tiếng Việt | Giải thích ngắn | GĐ |
|---|---|---|---|
| RAG | sinh có truy xuất | tìm tài liệu liên quan rồi đưa cho mô hình trả lời | 5 |
| retrieval / retriever | truy xuất / bộ truy xuất | tìm đoạn liên quan trong kho | 5 |
| corpus | kho văn bản | tập tài liệu | 5 |
| chunk / chunking | đoạn / chia đoạn | cắt tài liệu thành các phần để lập chỉ mục | 5 |
| overlap | phần chồng lấn | phần trùng giữa hai chunk liền nhau | 5 |
| BM25 / TF-IDF | BM25 / TF-IDF | xếp hạng theo từ khóa trùng, có trọng số | 5 |
| sparse / dense retrieval | truy xuất thưa / dày | theo từ khóa / theo vector embedding | 5 |
| bi-encoder | bi-encoder | mã hóa câu hỏi và đoạn riêng, so bằng vector | 5 |
| cross-encoder / reranker | cross-encoder / xếp hạng lại | đọc cặp (câu hỏi, đoạn) cùng lúc, chính xác hơn | 5 |
| contrastive learning | học đối sánh | kéo cặp liên quan lại gần, đẩy cặp không liên quan ra xa | 5 |
| vector database | cơ sở dữ liệu vector | lưu và tìm vector gần nhất | 5 |
| ANN | tìm kiếm gần đúng láng giềng gần nhất | tìm nhanh, chấp nhận sai số nhỏ | 5 |
| HNSW / IVF | HNSW / IVF | hai cấu trúc chỉ mục ANN (đồ thị / chia cụm) | 5 |
| hybrid search | tìm kiếm lai | kết hợp BM25 và vector | 5 |
| RRF | hợp nhất theo thứ hạng | gộp hai bảng xếp hạng theo thứ hạng, không cần chuẩn hóa điểm | 5 |
| query rewriting | viết lại câu hỏi | biến câu hỏi thành dạng dễ truy xuất hơn | 5 |
| HyDE | đáp án giả định | sinh đáp án giả để dùng làm truy vấn | 5 |
| recall@k | recall@k | tỉ lệ đoạn đúng nằm trong k kết quả đầu | 5 |
| precision@k | precision@k | tỉ lệ kết quả đúng trong k kết quả đầu | 5 |
| MRR | thứ hạng nghịch đảo trung bình | thưởng khi đoạn đúng xếp cao | 5 |
| nDCG | nDCG | đo chất lượng xếp hạng, ưu tiên đúng ở đầu danh sách | 5 |
| faithfulness / groundedness | độ bám nguồn | câu trả lời có dựa vào đoạn được cung cấp | 5 |
| LLM-as-judge | LLM làm giám khảo | dùng LLM chấm câu trả lời | 5 |
| ground truth | đáp án chuẩn | nhãn đúng do người xác nhận | 5 |
| lost in the middle | lạc ở giữa | mô hình bỏ sót thông tin nằm giữa context dài | 5 |
| oracle context | ngữ cảnh lý tưởng | đưa sẵn đoạn đúng để tách lỗi sinh khỏi lỗi truy xuất | 5 |

## Agent (GĐ 6)
| English | Tiếng Việt | Giải thích ngắn | GĐ |
|---|---|---|---|
| agent | agent | LLM chạy trong vòng lặp, tự chọn công cụ để hoàn thành việc | 6 |
| workflow | quy trình cố định | các bước do code định sẵn, LLM chỉ làm từng bước | 6 |
| tool use / function calling | dùng công cụ / gọi hàm | mô hình sinh yêu cầu gọi công cụ, hệ thống thực thi | 6 |
| tool call / tool result | lời gọi / kết quả công cụ | hai message trong vòng lặp tool use | 6 |
| ReAct | ReAct | xen kẽ suy luận và hành động | 6 |
| context engineering | thiết kế ngữ cảnh | quyết định đưa gì vào context, lúc nào | 6 |
| system prompt | prompt hệ thống | chỉ dẫn nền cho mô hình/agent | 6 |
| trace | vết chạy | bản ghi mọi bước của một lượt chạy agent | 6 |
| sandbox | môi trường cô lập | nơi chạy mã không ảnh hưởng hệ thống thật | 6 |
| subagent / multi-agent | agent con / đa agent | nhiều agent chia việc | 6 |
| orchestrator | bộ điều phối | agent giao việc cho agent khác | 6 |
| MCP | giao thức ngữ cảnh mô hình | chuẩn kết nối agent với công cụ và dữ liệu | 6 |
| human-in-the-loop | có con người tham gia | con người xác nhận bước quan trọng | 6 |
| prompt injection | tiêm chỉ dẫn độc hại | nội dung bên ngoài chứa chỉ dẫn lừa mô hình làm theo | 6 |
| indirect prompt injection | tiêm gián tiếp | chỉ dẫn độc hại nằm trong dữ liệu agent đọc (web, file, email) | 6 |
| least privilege | quyền tối thiểu | chỉ cấp quyền cần thiết | 6 |
| compounding errors | lỗi cộng dồn | lỗi mỗi bước nhân lên qua nhiều bước | 6 |
| pass@1 | pass@1 | tỉ lệ đúng ngay lần chạy đầu | 6 |
| guardrail | rào chắn | cơ chế kiểm tra/chặn đầu vào, đầu ra, hành động | 6 |

## NLP cổ điển (GĐ 1b)
| English | Tiếng Việt | Giải thích ngắn | GĐ |
|---|---|---|---|
| NLP (natural language processing) | xử lý ngôn ngữ tự nhiên | máy xử lý và hiểu văn bản | 1b |
| preprocessing | tiền xử lý | làm sạch, chuẩn hóa văn bản trước khi đưa vào mô hình | 1b |
| vectorization | vector hóa | biến văn bản thành vector số | 1b |
| bag-of-words (BoW) | túi từ | đếm từ, bỏ qua thứ tự | 1b |
| stemming / lemmatization | rút gọn gốc từ / đưa về dạng gốc | gom các biến thể của một từ | 1b |
| stop words | từ dừng | từ rất phổ biến, ít thông tin (và, là, của) | 1b |
| word2vec | word2vec | học vector từ bằng cách dự đoán từ lân cận | 1b |
| NER (named entity recognition) | nhận diện thực thể có tên | tìm tên người, nơi chốn, tổ chức trong văn bản | 1b |
| POS tagging | gán nhãn từ loại | xác định danh từ, động từ... | 1b |
| sentiment analysis | phân tích cảm xúc | xác định văn bản tích cực hay tiêu cực | 1b |
| RNN / LSTM | mạng hồi quy / LSTM | đọc từng từ, mang trạng thái ẩn qua các bước | 1b |
| hidden state | trạng thái ẩn | bộ nhớ RNN truyền qua từng bước | 1b |
| seq2seq | chuỗi sang chuỗi | encoder nén chuỗi vào, decoder sinh chuỗi ra | 1b |
| encoder / decoder | bộ mã hóa / bộ giải mã | hai nửa của mô hình seq2seq | 1b |
| NLI (natural language inference) | suy luận ngôn ngữ tự nhiên | xác định câu này suy ra, mâu thuẫn hay không liên quan câu kia | 1b |
