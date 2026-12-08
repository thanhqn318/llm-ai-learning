# Giai đoạn 5: Truy xuất thông tin và RAG chuyên sâu (tuần 19–23)

> Triết lý: **RAG là bài toán tìm kiếm trước, bài toán LLM sau.** Phần lớn câu trả lời sai đến từ truy xuất sai. Vì vậy 3 tuần đầu gần như không đụng đến LLM sinh câu trả lời.
> Mỗi tuần 4 buổi, mỗi buổi khoảng 2 giờ.

**Chuẩn bị:** repo `vi-rag-eval`, thư mục `data/`, `eval/`, `retrievers/`, `reports/`. Chọn miền dữ liệu **một lần**, giữ nguyên đến hết dự án.

**Gợi ý chọn miền dữ liệu (chọn 1):**
- Văn bản pháp luật Việt Nam (công khai trên các cổng văn bản pháp luật nhà nước). Ưu: cấu trúc rõ (điều, khoản), câu hỏi dễ viết, đáp án kiểm chứng được.
- Tài liệu nội bộ/hướng dẫn sản phẩm mà bạn được phép dùng.
- Tài liệu quy chế của trường.
- Lưu ý bản quyền và dữ liệu nhạy cảm: chỉ dùng dữ liệu công khai hoặc được phép.

---

## Tuần 19: Nền tảng truy xuất

**Mục tiêu hiểu sâu:** hiểu hai họ phương pháp (từ khóa thưa, vector dày) và vì sao cần cả hai.

| Buổi | Học | Làm |
|---|---|---|
| 1 | Inverted index, TF-IDF, BM25 (ý nghĩa của k1 và b: bão hòa tần suất từ, chuẩn hóa độ dài tài liệu) | Tự cài BM25 từ đầu (không dùng thư viện), sau đó đối chiếu với `rank_bm25`. |
| 2 | Tiếng Việt: âm tiết vs từ, tách từ (`underthesea`, `pyvi`), chuẩn hóa Unicode (NFC), bỏ dấu | Thử BM25 với 3 cách tiền xử lý: tách theo khoảng trắng, tách từ, thêm bản không dấu. So sánh trên 10 truy vấn tự đặt. |
| 3 | Dense retrieval: bi-encoder, contrastive loss (InfoNCE), negative mẫu khó. Đọc Sentence-BERT và DPR (phần phương pháp) | Dùng `sentence-transformers` với `bge-m3` và `multilingual-e5`. Embed 1000 đoạn, so cosine với 10 truy vấn. |
| 4 | Vì sao embedding thất bại: tên riêng, số hiệu, phủ định, từ viết tắt. Cross-encoder khác bi-encoder thế nào | Cố ý tìm 10 truy vấn mà BM25 thắng và 10 truy vấn mà vector thắng. Ghi nhận xét. |

**Câu hỏi sâu:**
- Vì sao BM25 vẫn rất mạnh với mã số văn bản, tên riêng? Vì sao embedding làm kém ở đó?
- Bi-encoder nén cả đoạn văn thành 1 vector. Thông tin nào mất đi? Hệ quả cho đoạn dài?
- Vì sao cần "query prefix" như `query:` / `passage:` ở họ mô hình e5?
- Cosine similarity, dot product, L2: khi nào ba thứ này tương đương? (khi vector đã chuẩn hóa độ dài.)

**Xong khi:** bạn có bảng ví dụ cụ thể trong miền dữ liệu của mình: truy vấn nào BM25 thắng, truy vấn nào vector thắng và lý do.

---

## Tuần 20: Dữ liệu và bộ đánh giá (tuần quan trọng nhất)

**Mục tiêu hiểu sâu:** không có bộ đánh giá thì mọi cải tiến chỉ là cảm giác.

| Buổi | Học | Làm |
|---|---|---|
| 1 | Thiết kế bộ kiểm thử: các loại câu hỏi (tra cứu trực tiếp, diễn đạt lại, nhiều đoạn, so sánh, không có đáp án) | Thu thập và làm sạch corpus (PDF/HTML → văn bản). Giữ nguyên siêu dữ liệu (tên văn bản, điều, khoản, trang). |
| 2 | Cách viết câu hỏi tốt: tránh lặp từ y hệt trong đoạn nguồn (để không "lộ" cho BM25); đa dạng cách hỏi | Viết tay 50 câu hỏi đầu tiên kèm đáp án và **ID đoạn nguồn đúng**. |
| 3 | Dùng LLM hỗ trợ sinh câu hỏi, nhưng **người duyệt từng câu**. Rủi ro: câu hỏi quá dễ, quá giống đoạn nguồn | Sinh thêm 50 câu bằng LLM, duyệt và loại bỏ câu tệ. Thêm 10 câu "không có đáp án trong kho". |
| 4 | Chỉ số: recall@k, precision@k, MRR, nDCG@k, hit rate | Viết script `eval/run.py` nhận một retriever, xuất bảng chỉ số. Chia **dev set** (để chỉnh) và **test set** (khóa, chỉ chạy ở cuối). |

**Câu hỏi sâu:**
- recall@5 và MRR khác nhau ở điểm nào? Khi nào dùng cái nào?
- Với 100 câu hỏi, chênh 2% có đáng tin không? (khoảng tin cậy rất rộng; cần ước lượng bằng bootstrap.)
- Vì sao phải khóa test set? (tránh "học thuộc" bằng cách chỉnh theo test.)

**Xong khi:** có `eval/questions.jsonl` (≥100 câu, mỗi câu có đáp án và ID nguồn), script chấm điểm chạy lặp lại được, và số liệu baseline BM25 cùng baseline vector.

---

## Tuần 21: Chunking, ANN và xây các baseline

**Mục tiêu hiểu sâu:** chunk quyết định trần chất lượng truy xuất; ANN là sự đánh đổi tốc độ – độ chính xác.

| Buổi | Học | Làm |
|---|---|---|
| 1 | Đánh đổi kích thước chunk: nhỏ → chính xác nhưng mất ngữ cảnh; lớn → nhiễu. Chồng lấn (overlap). Chunk theo cấu trúc (điều/khoản, heading) | Cài 3 cách chunk: cố định theo token, đệ quy theo đoạn, theo cấu trúc tài liệu. |
| 2 | Bổ sung ngữ cảnh cho chunk: thêm tiêu đề văn bản/chương vào đầu mỗi chunk. Đọc bài *Contextual Retrieval* của Anthropic (ý tưởng) | Chạy bộ đánh giá cho 3 cách chunk × 2 retriever. Lập bảng. |
| 3 | ANN: tìm kiếm chính xác (flat) vs HNSW vs IVF; tham số `ef_search`, `nprobe`; recall của ANN so với flat | Dựng vector index bằng pgvector hoặc FAISS. Đo recall và độ trễ khi đổi tham số. |
| 4 | Lọc theo siêu dữ liệu (ví dụ chỉ trong một văn bản/năm) và ảnh hưởng đến ANN | Thêm metadata filter. Đo lại. |

**Câu hỏi sâu:**
- Vì sao chunk nhỏ làm recall tốt nhưng câu trả lời tệ? Vì sao ngược lại?
- HNSW hoạt động theo ý tưởng nào (đồ thị nhiều tầng, tìm tham lam từ trên xuống)? Chi phí bộ nhớ ra sao?
- Với 10.000 đoạn, ANN có thật sự cần không? (thường không; tìm chính xác đã đủ nhanh.)

**Xong khi:** bảng so sánh chunk × retriever, chọn được cấu hình baseline tốt nhất và ghi lý do.

---

## Tuần 22: Hybrid, reranking, query rewriting

**Mục tiêu hiểu sâu:** thêm thành phần nào cũng phải chứng minh bằng số.

| Buổi | Học | Làm |
|---|---|---|
| 1 | Hybrid search: kết hợp điểm (chuẩn hóa) hoặc **RRF** (Reciprocal Rank Fusion) | Cài RRF cho BM25 + vector. Đo. |
| 2 | Reranker: cross-encoder đọc cặp (câu hỏi, đoạn) cùng lúc nên chính xác hơn nhưng không mở rộng được cho cả kho (O(N) lần suy luận) | Thêm reranker (ví dụ `bge-reranker`) lên top-50 → top-5. Đo recall@5 và độ trễ. |
| 3 | Query rewriting, HyDE (sinh đáp án giả để truy xuất), tách câu hỏi nhiều ý, đa lượt hội thoại (viết lại câu hỏi theo ngữ cảnh) | Thử rewrite và HyDE. Đo cải thiện trên từng nhóm câu hỏi (không chỉ trung bình). |
| 4 | Bài báo *Lost in the Middle*: vị trí đoạn trong context ảnh hưởng độ chính xác | Thí nghiệm: đặt đoạn đúng ở đầu / giữa / cuối context, đo tỉ lệ đúng. Thử sắp xếp lại thứ tự đoạn. |

**Câu hỏi sâu:**
- Vì sao RRF không cần chuẩn hóa điểm? Nhược điểm là gì?
- Vì sao reranker không thay thế được bước truy xuất ban đầu?
- Query rewriting có lúc làm tệ hơn: trường hợp nào? (câu hỏi đã tốt; mô hình bịa thêm ý.)

**Xong khi:** bảng tiến hóa: BM25 → vector → hybrid → +reranker → +rewrite, mỗi dòng có recall@5, MRR, độ trễ, chi phí. Chỉ giữ thành phần nào có lợi ích rõ ràng.

---

## Tuần 23: Sinh câu trả lời, đánh giá và phân tích lỗi

**Mục tiêu hiểu sâu:** tách bạch lỗi truy xuất và lỗi sinh; đánh giá LLM-judge có kiểm chứng.

| Buổi | Học | Làm |
|---|---|---|
| 1 | Thiết kế prompt cho RAG: trích dẫn nguồn, cho phép "không biết", định dạng đầu ra | Ghép bước sinh. Yêu cầu trích dẫn ID đoạn. Xử lý trường hợp không có đáp án. |
| 2 | Chỉ số câu trả lời: correctness, faithfulness (bám nguồn), answer relevance, citation accuracy. Tham khảo RAGAS (ý tưởng, đọc kỹ cách tính) | Cài đánh giá bằng LLM-judge với rubric rõ ràng. |
| 3 | Thiên lệch của LLM-judge: ưa câu dài, ưa vị trí đầu, ưa mô hình cùng họ (Zheng et al. 2023, MT-Bench) | **Kiểm chứng judge:** tự chấm tay 30 mẫu, tính độ đồng thuận với judge. Thử đổi thứ tự và rubric. |
| 4 | Phân tích lỗi có hệ thống | Với 30 câu sai, phân loại: (A) truy xuất không có đoạn đúng, (B) có nhưng xếp thấp, (C) có trong context nhưng sinh sai, (D) tài liệu mâu thuẫn/lỗi thời, (E) câu hỏi mơ hồ. Lập biểu đồ tỉ lệ. |

**Câu hỏi sâu:**
- Làm sao phân biệt lỗi truy xuất với lỗi sinh? (kiểm tra xem đoạn đúng có nằm trong context hay không; chạy lại với đoạn đúng được đưa sẵn - "oracle context".)
- Faithfulness cao có đồng nghĩa correct không? (không; có thể bám nguồn sai/lỗi thời.)
- Hệ thống nên làm gì với câu hỏi không có đáp án? Đo thế nào? (tỉ lệ từ chối đúng và tỉ lệ từ chối nhầm.)

**Xong khi (Dự án lớn 1):** README có
1. Mô tả dữ liệu và cách xây bộ đánh giá.
2. Bảng tiến hóa mọi cấu hình, kèm số liệu trên **test set** (chạy một lần cuối).
3. Phân tích lỗi theo 5 nhóm.
4. Mục "Những thứ đã thử mà không hiệu quả".
5. Cách chạy lại toàn bộ.

---

## Bộ câu hỏi kiểm tra cuối giai đoạn 5
1. Khi câu trả lời sai, bạn xác định lỗi ở truy xuất hay ở sinh bằng cách nào?
2. Vì sao reranker chính xác hơn embedding nhưng không dùng cho cả kho?
3. Khi nào chọn chunk theo cấu trúc, khi nào chunk cố định?
4. Thiết kế cách đánh giá cho một RAG chưa có dữ liệu gán nhãn.
5. LLM-judge có những thiên lệch nào, bạn kiểm chứng ra sao?
6. Một hệ thống RAG chậm: bạn đo và tối ưu ở đâu trước?

## Tài liệu tổng hợp giai đoạn 5
- Bài báo: RAG (Lewis 2020), DPR (Karpukhin 2020), Sentence-BERT, ColBERT (ý tưởng), BEIR (benchmark truy xuất), Lost in the Middle, HNSW (Malkov), Judging LLM-as-a-Judge (Zheng 2023).
- Sách: *AI Engineering* (Chip Huyen), chương về RAG, evaluation.
- Công cụ: `sentence-transformers`, `rank_bm25`, FAISS, pgvector, `underthesea`/`pyvi`; MTEB leaderboard để chọn embedding (đối chiếu thêm với bộ dữ liệu tiếng Việt của bạn, đừng tin điểm tổng hợp).
- Blog: Anthropic *Contextual Retrieval*; các bài về RAG evaluation của Hamel Husain.
