# Ngày 1 — Bài Tập & Phản Ánh

## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:

```bash
python template.py
```

Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature

Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)

> Ở temperature 0.0, model luôn trả về cùng một câu trả lời với cách diễn đạt gần như y hệt nhau qua nhiều lần gọi. Khi temperature tăng lên 0.5 và 1.0, nội dung vẫn chính xác nhưng cách diễn đạt đa dạng hơn, đôi khi chọn những sự kiện khác nhau. Ở 1.5, câu trả lời trở nên sáng tạo và phong phú hơn nhưng cũng dễ xuất hiện thông tin kém chính xác hoặc văn phong không nhất quán.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**

> Nên đặt temperature khoảng 0.1 – 0.3. Chatbot hỗ trợ khách hàng cần ưu tiên độ chính xác và nhất quán — khách hàng hỏi cùng một câu hỏi phải nhận câu trả lời đáng tin cậy như nhau. Temperature thấp giảm thiểu rủi ro model sinh ra thông tin sai về chính sách hoặc sản phẩm.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí

Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**

> 10.000 users × 3 calls × 350 tokens = **10.500.000 tokens/ngày**.
>
> - GPT-4o: $0.010 / 1K token → $105/ngày
> - GPT-4o-mini: $0.0006 / 1K token → $6.30/ngày
>
> GPT-4o đắt hơn khoảng 16.7 lần.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**

> GPT-4o xứng đáng: Phân tích hợp đồng pháp lý hoặc chẩn đoán lỗi code phức tạp — nơi đầu ra cần độ chính xác cao và lỗi sai có thể gây hậu quả nghiêm trọng.
> GPT-4o-mini phù hợp hơn: Phân loại email, tóm tắt ngắn, hoặc trả lời FAQ đơn giản — các tác vụ lặp đi lặp lại, khối lượng lớn, không đòi hỏi suy luận sâu.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming

**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)

> Streaming quan trọng nhất khi response dài và người dùng cần phản hồi tức thì — ví dụ chatbot hội thoại, sinh code, hoặc viết essay — vì nó giảm perceived latency đáng kể: người dùng thấy chữ xuất hiện ngay thay vì chờ toàn bộ response. Non-streaming phù hợp hơn khi cần xử lý toàn bộ output trước khi làm bất cứ điều gì (ví dụ: parse JSON, pipeline tự động, batch processing) hoặc khi response rất ngắn và độ trễ thêm từ streaming overhead không đáng kể.

## Danh Sách Kiểm Tra Nộp Bài

- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định
