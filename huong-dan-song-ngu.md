# Hướng dẫn song ngữ theo tuần (GĐ 2, 5, 6)

Mỗi tuần có: **ý chính bằng tiếng Việt**, **từ khóa tiếng Anh cần biết trước khi đọc/xem**, và **cách đọc tài liệu gốc**. Làm theo thứ tự: đọc phần này → xem/đọc bản gốc → nhờ agent giải thích chỗ chưa hiểu.

---

## Giai đoạn 2: Transformer

**Tuần 7 – Tokenization.** Máy chỉ xử lý số, nên văn bản phải được cắt thành mảnh (token) rồi gán mỗi mảnh một số. BPE bắt đầu từ từng byte rồi liên tục gộp cặp xuất hiện nhiều nhất thành token mới. Tiếng Việt tốn nhiều token vì dữ liệu tạo tokenizer ít tiếng Việt.
- Từ khóa: *token, tokenizer, byte, UTF-8, merge, vocabulary, encode, decode, special token, regex*.
- Cách đọc: video Karpathy rất chậm và nói dễ hiểu, bật phụ đề tiếng Anh, xem 0.75×. Khi bí, tạm dừng và chép câu đó cho agent giải thích.

**Tuần 8 – Self-attention.** Mỗi token đặt một câu hỏi (query), mọi token khác có nhãn (key) và nội dung (value). Độ khớp query–key quyết định lấy bao nhiêu value của từng token. Mask nhân quả để token không nhìn thấy tương lai.
- Từ khóa: *query, key, value, softmax, mask, scaled dot-product, attention weights, head dimension, lower-triangular matrix*.
- Cách đọc: đọc *The Illustrated Transformer* (nhiều hình, ít chữ) trước khi xem video.

**Tuần 9 – Khối Transformer.** Một khối = attention (trộn thông tin giữa các token) + MLP (xử lý từng token) + residual (đường tắt) + normalization (giữ số ổn định). Xếp nhiều khối thành GPT.
- Từ khóa: *residual connection, layer normalization, feed-forward, dropout, weight tying, pre-norm, post-norm, parameter count*.
- Cách đọc: tự vẽ sơ đồ khối trên giấy, ghi shape tensor ở mỗi bước.

**Tuần 10 – Vị trí và ablation.** Attention không biết thứ tự, nên cần mã hóa vị trí (sin/cos, learned, RoPE). Ablation là bỏ một thành phần để xem nó có tác dụng gì.
- Từ khóa: *positional encoding, permutation, relative position, rotation, ablation, seed, baseline, hypothesis*.

**Tuần 11 – Sinh văn bản và chi phí.** Mô hình cho ra xác suất của từng token tiếp theo, ta chọn theo temperature/top-k/top-p. KV cache lưu K, V cũ để không tính lại, nhưng chiếm bộ nhớ tăng theo độ dài context.
- Từ khóa: *sampling, temperature, nucleus sampling, KV cache, quadratic complexity, memory bandwidth, grouped-query attention*.

**Tuần 12 – Bài báo gốc.** Đọc *Attention Is All You Need*. Thứ tự đọc: Abstract → Hình 1 → Mục 3 (Model Architecture) → Mục 6 (Results). Bỏ qua phần BLEU score lần đầu.
- Từ khóa: *encoder, decoder, sequence transduction, recurrence, convolution, BLEU, state-of-the-art*.
- Mẹo: dán từng đoạn cho agent và hỏi "đoạn này nói gì, tương ứng dòng code nào của mini-GPT mình".

---

## Giai đoạn 5: RAG

**Tuần 19 – Nền tảng truy xuất.** Có hai cách tìm: theo từ khóa (BM25) và theo nghĩa (vector embedding). Từ khóa mạnh với tên riêng/mã số; vector mạnh khi diễn đạt khác nhau. Cross-encoder đọc cặp câu hỏi–đoạn cùng lúc nên chính xác nhưng chậm.
- Từ khóa: *inverted index, term frequency, document frequency, saturation, length normalization, bi-encoder, contrastive loss, negative sampling*.

**Tuần 20 – Bộ đánh giá.** Không có bộ câu hỏi kiểm tra thì không biết thay đổi nào tốt hơn. Mỗi câu có đáp án và ID đoạn nguồn đúng.
- Từ khóa: *ground truth, dev set, test set, recall@k, precision@k, MRR, nDCG, paraphrase, unanswerable question*.

**Tuần 21 – Chunking và ANN.** Chunk nhỏ thì chính xác nhưng mất ngữ cảnh; chunk lớn thì nhiễu. ANN tìm vector gần nhất nhanh hơn bằng cách chấp nhận sai số nhỏ.
- Từ khóa: *chunk size, overlap, recursive splitting, metadata filter, HNSW, IVF, ef_search, nprobe, exact search, flat index*.

**Tuần 22 – Hybrid, reranker, rewriting.** Gộp BM25 và vector bằng RRF, rồi dùng reranker xếp lại top đầu. Viết lại câu hỏi giúp truy xuất tốt hơn trong một số trường hợp.
- Từ khóa: *hybrid search, reciprocal rank fusion, reranker, top-k, latency, query expansion, HyDE, lost in the middle*.

**Tuần 23 – Câu trả lời và phân tích lỗi.** Tách hai loại lỗi: truy xuất sai và sinh sai. Dùng LLM chấm điểm nhưng phải kiểm tra lại bằng tay vì nó có thiên lệch.
- Từ khóa: *faithfulness, answer relevance, citation, LLM-as-judge, position bias, verbosity bias, error analysis, oracle context*.
- Cách đọc bài báo Zheng 2023 (LLM-as-a-judge): chỉ đọc Abstract, Mục 3 (biases), Mục 4 (agreement).

---

## Giai đoạn 6: Agent

**Tuần 24 – Vòng lặp agent.** Mô hình không tự chạy công cụ. Nó sinh ra yêu cầu có cấu trúc, code của bạn chạy công cụ và trả kết quả lại, lặp đến khi xong.
- Từ khóa: *tool schema, JSON schema, tool call, tool result, agent loop, stop condition, max steps, error handling*.
- Cách đọc *Building effective agents*: bài rất ngắn và dễ đọc, rất đáng đọc bản gốc. Đọc xong chép các đoạn khó cho agent giải thích.

**Tuần 25 – Coding agent và context.** Agent đọc/sửa file, chạy lệnh, rồi tự kiểm tra bằng test. Context chứa mọi thứ nó "nhìn thấy", nên phải cắt tỉa và tóm tắt khi dài.
- Từ khóa: *ReAct, context window, summarization, truncation, external memory, sandbox, timeout, verification*.

**Tuần 26 – Đánh giá agent.** Viết 20 tác vụ có test tự động, chạy nhiều lần, đọc mọi trace thất bại để phân loại lỗi.
- Từ khóa: *success rate, pass@1, trace, failure mode, compounding errors, flaky, benchmark, regression*.

**Tuần 27 – Framework, đa agent, MCP.** Framework giúp quản lý trạng thái và quan sát nhưng che giấu prompt thật. Đa agent giúp chia context nhưng tăng chi phí và lỗi. MCP là chuẩn chung để kết nối công cụ.
- Từ khóa: *graph, node, edge, state, checkpoint, orchestrator, subagent, MCP server, MCP client, transport (stdio/HTTP)*.

**Tuần 28 – An toàn.** Mô hình không phân biệt chỉ dẫn thật với chỉ dẫn nằm trong dữ liệu. Phòng thủ phải ở kiến trúc: quyền tối thiểu, cô lập, xác nhận của con người.
- Từ khóa: *prompt injection, indirect injection, threat model, least privilege, allowlist, confirmation, exfiltration, sandbox*.

---

## Cách đọc một bài báo khi tiếng Anh yếu (5 bước)
1. Đọc **Abstract** bằng bản dịch. Ghi 1 câu: bài này giải quyết vấn đề gì.
2. Xem **hình và bảng**, đọc caption bằng tiếng Anh (câu ngắn).
3. Đọc **Introduction** đoạn cuối (thường liệt kê các đóng góp).
4. Đọc **Conclusion** và **Limitations**.
5. Chỉ đọc phần **Method** khi cần, từng đoạn một, nhờ agent giải thích và đối chiếu với code bạn đã viết.
Ghi lại 3 ý: vấn đề, ý tưởng chính, hạn chế.
