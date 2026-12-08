# Giai đoạn 7: Tổng hợp và triển khai (tuần 29–32)

> Mục tiêu: biến dự án thành sản phẩm chạy được, quan sát được, và kể lại được khi phỏng vấn. Mỗi tuần 4 buổi × khoảng 2 giờ.

## Tuần 29: Đóng gói dịch vụ

| Buổi | Làm |
|---|---|
| 1 | Chọn dự án (RAG hoặc agent). Thiết kế API: endpoint `/ask` (hoặc `/task`), schema request/response bằng Pydantic. |
| 2 | FastAPI: streaming (SSE), async, tách tầng (API / logic / adapter LLM) để đổi nhà cung cấp dễ. |
| 3 | Cấu hình bằng biến môi trường, không commit khóa API. Thêm test (unit cho logic, vài test tích hợp dùng LLM giả). |
| 4 | Docker: Dockerfile nhiều tầng, `docker compose` cho dịch vụ + vector DB. Chạy được bằng một lệnh. |

**Xong khi:** `docker compose up` là chạy, có test, README hướng dẫn.

## Tuần 30: Triển khai cloud

| Buổi | Làm |
|---|---|
| 1 | Chọn AWS hoặc Azure (hợp bối cảnh tuyển dụng). Học khái niệm: container service (ECS/App Runner hoặc Azure Container Apps), registry, IAM/role. |
| 2 | Đẩy image lên registry, triển khai dịch vụ. Đặt cấu hình và secret bằng dịch vụ quản lý bí mật, không đưa vào image. |
| 3 | Dữ liệu: vector DB/Postgres (managed hoặc container), lưu trữ tài liệu (S3/Blob). Thiết lập HTTPS và xác thực cơ bản. |
| 4 | Đặt ngân sách và cảnh báo chi phí (rất quan trọng với LLM); tài liệu hóa cách dỡ bỏ toàn bộ tài nguyên để không phát sinh phí. |

**Xong khi:** dịch vụ truy cập được qua URL, có cảnh báo chi phí, và có script/ghi chú dọn dẹp.

## Tuần 31: Vận hành và quan sát

| Buổi | Làm |
|---|---|
| 1 | Logging có cấu trúc, request ID xuyên suốt, tracing (Langfuse hoặc OpenTelemetry) cho từng lời gọi LLM, truy xuất, tool call. |
| 2 | Chỉ số: độ trễ p50/p95, token vào/ra, chi phí mỗi request, tỉ lệ lỗi, tỉ lệ từ chối. Dashboard đơn giản. |
| 3 | Độ tin cậy: timeout, retry có backoff + jitter cho lỗi tạm thời (429/5xx), circuit breaker, fallback sang mô hình khác, idempotency. |
| 4 | Bảo vệ: rate limit theo người dùng, giới hạn kích thước đầu vào, lọc dữ liệu nhạy cảm trong log (đừng ghi PII/khóa), quyền truy cập dữ liệu theo người dùng cho RAG. |

**Xong khi:** có dashboard, thử ngắt API nhà cung cấp để kiểm tra retry/fallback hoạt động, log không chứa dữ liệu nhạy cảm.

## Tuần 32: Hoàn thiện hồ sơ

| Buổi | Làm |
|---|---|
| 1 | Viết bài tổng kết kỹ thuật: bài toán, kiến trúc (có sơ đồ), quyết định thiết kế và lý do, số liệu, lỗi đã gặp, cái sẽ làm khác đi. |
| 2 | Làm gọn 3 repo (transformer/NN, RAG, agent): README có phần "Vấn đề – Cách làm – Kết quả – Cách chạy", ảnh/sơ đồ, số liệu thật. |
| 3 | Cập nhật CV theo kết quả đo được (ví dụ "tăng recall@5 từ X lên Y", "giảm chi phí Z%"), không liệt kê công cụ suông. Tối ưu hồ sơ GitHub. |
| 4 | Diễn tập phỏng vấn: trả lời miệng 10 câu lớn từ các giai đoạn (attention, KV cache, chunking, đánh giá RAG, lỗi cộng dồn của agent, prompt injection, chi phí tự host). Nhờ người hoặc agent đóng vai người phỏng vấn kỹ thuật và vặn hỏi. |

**Xong khi:** 3 repo + 1 bài tổng kết + CV cập nhật; bạn kể được từng quyết định thiết kế và con số đằng sau.

**Tài liệu:** tài liệu FastAPI, Docker, AWS hoặc Azure (container service), Langfuse/OpenTelemetry; sách *AI Engineering* (Chip Huyen) chương về triển khai và giám sát.
