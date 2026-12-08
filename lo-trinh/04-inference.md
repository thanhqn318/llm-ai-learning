# Giai đoạn 4: Suy luận và hệ thống (tuần 17–18)

> Mỗi tuần 4 buổi × khoảng 2 giờ. Giai đoạn này thiên về đo đạc và ước lượng.

## Tuần 17: Cơ chế

| Buổi | Học | Làm |
|---|---|---|
| 1 | Hai pha: **prefill** (xử lý prompt song song, bị giới hạn bởi tính toán) và **decode** (từng token, bị giới hạn bởi băng thông bộ nhớ). Chỉ số: TTFT, TPOT/ITL, throughput | Từ số liệu tuần 11, vẽ lại: thời gian theo độ dài prompt và độ dài đầu ra. |
| 2 | Quantization: fp16/bf16 → int8 → int4, GPTQ/AWQ/GGUF ở mức ý tưởng; vì sao ảnh hưởng chất lượng nhỏ (trọng số phân bố tập trung, nhiễu lượng tử hóa nhỏ so với tín hiệu) nhưng có ngoại lệ (outlier) | Tính tay bộ nhớ mô hình 7B ở fp16, int8, int4 (trọng số + KV cache cho context 8k). |
| 3 | Batching liên tục, PagedAttention (vLLM), FlashAttention, speculative decoding (ý tưởng và khi nào có lợi) | Đọc blog vLLM; vẽ sơ đồ vì sao PagedAttention giảm phân mảnh KV cache. |
| 4 | Chi phí API: giá token vào/ra khác nhau, prompt caching, batch API | Với 3 kịch bản (chatbot, RAG, agent dài), ước tính chi phí/tháng theo bảng giá hiện hành của một nhà cung cấp (tra giá thật tại thời điểm làm, giá thay đổi thường xuyên). |

**Kiểm tra:** Vì sao token đầu tiên chậm, các token sau nhanh (và nhanh theo nghĩa gì)? Vì sao decode bị giới hạn bởi băng thông bộ nhớ? Vì sao prompt caching rẻ hơn?

## Tuần 18: Đo đạc

| Buổi | Làm |
|---|---|
| 1 | Cài Ollama; chạy cùng một mô hình ở 2–3 mức quantization. Đo tokens/giây, TTFT, bộ nhớ dùng. |
| 2 | Cài vLLM (cần GPU, có thể thuê GPU theo giờ hoặc dùng Colab/Kaggle nếu tương thích); chạy mô hình tương đương, bật chế độ phục vụ nhiều request. |
| 3 | Load test: 1, 4, 16, 64 request đồng thời. Đo throughput tổng và độ trễ p50/p95. Lập bảng và biểu đồ. |
| 4 | Bài toán ước lượng: 1 triệu request/tháng (giả định 1500 token vào, 300 ra). Tính chi phí gọi API vs tự host (giá GPU theo giờ, tỉ lệ sử dụng, nhân sự vận hành). Ghi rõ giả định và điểm hòa vốn. |

**Kiểm tra:** Khi nào tự host rẻ hơn API? (tải cao, ổn định, yêu cầu dữ liệu nội bộ). Tại sao tỉ lệ sử dụng GPU quyết định kinh tế?

**Xong khi:** có `reports/inference-benchmark.md` (bảng đo, biểu đồ, giả định, kết luận) và bản ước lượng chi phí.

**Tài liệu:** blog vLLM (PagedAttention), bài báo FlashAttention (đọc tóm tắt), tài liệu Ollama, tài liệu giá của nhà cung cấp API, sách *AI Engineering* (Chip Huyen) chương về tối ưu suy luận.
