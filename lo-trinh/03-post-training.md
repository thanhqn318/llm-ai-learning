# Giai đoạn 3: Từ base model đến trợ lý AI (tuần 13–16)

> Mỗi tuần 4 buổi × khoảng 2 giờ. Phần này nhiều khái niệm; đọc bài báo gốc **sau** khi đã xem video tổng quan.

## Tuần 13: Pretraining và scaling laws

| Buổi | Học | Làm |
|---|---|---|
| 1 | Karpathy *Deep Dive into LLMs like ChatGPT* (phần dữ liệu và pretraining): lọc dữ liệu web, khử trùng lặp, trộn nguồn | Viết 1 trang: dữ liệu pretraining gồm gì, vì sao chất lượng dữ liệu quan trọng. |
| 2 | Scaling laws (Kaplan 2020), Chinchilla (Hoffmann 2022): quan hệ giữa tham số, token, compute | Tự tính: với ngân sách compute C ≈ 6·N·D, tìm N và D tối ưu theo tỉ lệ ~20 token/tham số. |
| 3 | Vì sao loss giảm theo lũy thừa, "năng lực xuất hiện" (emergence) và tranh luận về nó | Đọc 1 bài phản biện về emergence, ghi quan điểm của bạn. |
| 4 | Đánh giá mô hình: benchmark, contamination, vì sao điểm benchmark không bằng chất lượng thực tế | Xây bộ 30 câu hỏi riêng cho nhu cầu của bạn, thử trên 2–3 mô hình. |

**Kiểm tra:** Vì sao mô hình lớn hơn giỏi hơn? Chinchilla thay đổi quan điểm "càng lớn càng tốt" thế nào? Contamination là gì và vì sao nguy hiểm cho benchmark?

## Tuần 14: SFT, RLHF, DPO

| Buổi | Học | Làm |
|---|---|---|
| 1 | Video Karpathy phần post-training; SFT: dữ liệu hội thoại, chat template, loss chỉ trên token của trợ lý | Xem chat template của một mô hình mở (Qwen), in prompt đã định dạng. Hiểu vì sao đúng template quan trọng. |
| 2 | Bài báo InstructGPT: reward model, PPO, KL penalty | Vẽ sơ đồ ba bước SFT → reward model → RL và nói rõ dữ liệu mỗi bước. |
| 3 | DPO: bỏ reward model, tối ưu trực tiếp trên cặp ưa thích | Đọc phần dẫn xuất của bài báo ở mức ý tưởng; so sánh ưu nhược với RLHF. |
| 4 | Tác dụng phụ: sycophancy, từ chối quá mức, reward hacking, verbosity | So sánh base và instruct của cùng dòng trên 10 prompt. Ghi khác biệt hành vi. Thử vài prompt để kiểm tra sycophancy. |

**Kiểm tra:** Base và chat model khác nhau ở đâu, bước huấn luyện nào tạo ra? Vì sao RLHF có thể sinh sycophancy? KL penalty để làm gì?

## Tuần 15: Fine-tuning bằng LoRA

| Buổi | Học | Làm |
|---|---|---|
| 1 | Bài báo LoRA: ΔW = BA hạng thấp; vì sao giả thuyết "thay đổi khi fine-tune có hạng thấp" hợp lý; QLoRA (nén 4-bit + LoRA) | Tự cài LoRA vào một lớp Linear trong PyTorch (không dùng thư viện), kiểm chứng đạo hàm chỉ chảy vào A và B. |
| 2 | Dữ liệu: chất lượng hơn số lượng, định dạng, tách test | Xây bộ dữ liệu trích xuất thông tin văn bản hành chính Việt → JSON (500–1000 mẫu; nguồn công khai, có thể dùng LLM mạnh sinh nháp rồi người duyệt). Tách test riêng (≥100 mẫu) không đụng vào khi huấn luyện. |
| 3 | Hugging Face PEFT + TRL (SFTTrainer) | Fine-tune Qwen 0.5–1.5B bằng LoRA/QLoRA trên Colab/GPU. Theo dõi loss train/val. |
| 4 | Siêu tham số: rank r, alpha, learning rate, target modules, số epoch | Thử r = 4, 16, 64; ghi kết quả. |

**Kiểm tra:** Vì sao LoRA tiết kiệm tài nguyên, đánh đổi là gì (có thể kém hơn full fine-tune ở tác vụ khó, phải gộp trọng số khi triển khai)? Vì sao chỉ cập nhật ma trận hạng thấp lại đủ?

## Tuần 16: So sánh công bằng và reasoning

| Buổi | Học | Làm |
|---|---|---|
| 1 | Prompting nâng cao: few-shot, structured output, định dạng JSON ràng buộc | Chạy baseline: mô hình gốc zero-shot và few-shot trên tập test. |
| 2 | Chạy mô hình đã fine-tune trên tập test | Đo: JSON hợp lệ, độ chính xác từng trường, lỗi bịa trường. |
| 3 | Reasoning model: chain-of-thought, test-time compute, huấn luyện bằng RL có phần thưởng kiểm chứng được (ý tưởng) | Thử cùng 20 bài toán logic với/không "suy nghĩ từng bước", đo chênh lệch. |
| 4 | Tổng hợp quyết định | Viết `notes/when-to-finetune.md` với bảng số liệu 3 phương án (prompt, few-shot, LoRA), chi phí, độ trễ, và quy tắc chọn. |

**Kiểm tra:** Fine-tune có thêm kiến thức mới đáng tin không? Vì sao thường không bằng RAG cho kiến thức thay đổi? Vì sao "suy nghĩ lâu hơn" giúp?

**Xong khi (cả giai đoạn):** có bộ dữ liệu, mô hình LoRA, bảng so sánh ba phương án trên cùng tập test, và ghi chú quy tắc chọn phương án.

**Tài liệu:** Karpathy *Deep Dive into LLMs like ChatGPT*; bài báo InstructGPT, LoRA, QLoRA, DPO, Chinchilla; Hugging Face LLM Course; tài liệu TRL và PEFT.
