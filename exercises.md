# K3 — Ngày 1: Bài Tập & Phản Ánh
## Khám Phá LLM API | Phiếu Thực Hành

**Thời lượng:** 9h00–13h00
**Cách làm:** Trả lời từng câu ngay sau khi hoàn thành block tương ứng —
đừng để dồn hết về cuối buổi. Thay dòng `*Câu trả lời của bạn*` bằng câu
trả lời thật (chấm tự động sẽ đếm số câu đã trả lời).

---

## Block 1 — API Cơ Bản (trả lời sau Checkpoint 1)

### Câu 1.1 — Độ nhạy của temperature
Gọi `call_openai` với temperature 0.0, 0.5, 1.0 và 1.5 dùng prompt
**"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
Temperature càng thấp -> Câu trả lời càng rập khuôn theo đúng mẫu và tập trung vào tính chính xác. Temperature càng cao -> Câu trả lời càng sáng tạo và đa dạng.
Nếu Temperature quá cao -> Câu trả lời không còn phù hợp với thực tế và bắt đầu có hiện tượng bịa đặt, lộn xộn, phi logic.

### Câu 1.2 — Chọn temperature cho sản phẩm
**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
-> Đặt temperature thấp (khoảng 0.0 đến 0.2).
-> Lý do: Chatbot hỗ trợ khách hàng cần cung cấp thông tin chính xác, nhất quán và đáng tin cậy. Tránh việc mô hình sáng tạo ra thông tin sai lệch (hallucination) gây nhầm lẫn cho khách hàng.

### Câu 1.3 — Đánh đổi chi phí
Kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người gọi API 3 lần,
mỗi lần trung bình ~350 token đầu ra.

**Ước tính GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này? Nêu một
trường hợp GPT-4o xứng đáng với chi phí và một trường hợp nên dùng mini:**
-> GPT-4o đắt hơn GPT-4o-mini khoảng 16.6 lần (giá input 0.0025 vs 0.00015; output 0.010 vs 0.0006).
-> Trường hợp dùng GPT-4o: Khi cần giải quyết bài toán phức tạp, suy luận logic nhiều bước, phân tích dữ liệu chuyên sâu hoặc code phức tạp.
-> Trường hợp dùng mini: Khi xử lý lượng lớn dữ liệu cơ bản, phân loại văn bản, tóm tắt bài viết, hoặc làm chatbot hỏi đáp thông thường có ngữ cảnh sẵn.

---

## Block 2 — System Prompt & Token (trả lời sau Checkpoint 2)

### Câu 2.1 — Sức mạnh của persona
Gọi `chat_with_system_prompt` hai lần với cùng câu hỏi
**"Giải thích blockchain là gì?"** nhưng hai system prompt khác nhau:
- "Bạn là giáo viên tiểu học, giải thích thật đơn giản cho trẻ 8 tuổi."
- "Bạn là chuyên gia tài chính, trả lời chuyên sâu bằng thuật ngữ kỹ thuật."

**Hai phản hồi khác nhau như thế nào (độ dài, từ vựng, ví dụ)? System prompt
ảnh hưởng đến hành vi model ra sao?** (3–4 câu)
-> Với vai giáo viên: Câu trả lời ngắn gọn, dùng từ ngữ đơn giản, ví dụ gần gũi dễ hiểu và giọng điệu thân thiện.
-> Với vai chuyên gia: Câu trả lời dùng nhiều thuật ngữ chuyên môn (như sổ cái phân tán, mã hóa học), cấu trúc câu phức tạp và mang tính học thuật cao.
-> System prompt có sức mạnh định hình "tính cách" và "kiến thức nền" của model, quyết định trực tiếp đến văn phong, mức độ chi tiết và cách tiếp cận vấn đề của phản hồi.

### Câu 2.2 — tiktoken vs đếm từ
Chọn một đoạn văn tiếng Việt ~100 từ. So sánh số token theo `count_tokens`
(tiktoken) với ước lượng `số từ / 0.75` mà Part 1 đã dùng.

**Hai con số chênh nhau bao nhiêu phần trăm? Vì sao tiếng Việt thường tốn
nhiều token hơn tiếng Anh cùng độ dài?**
-> Số token đếm bằng tiktoken thường cao hơn ước lượng đếm từ (chia 0.75) khoảng 50% đến 100% đối với tiếng Việt.
-> Tiếng Việt tốn nhiều token hơn do bộ mã hóa (tokenizer) của OpenAI được tối ưu chủ yếu cho tiếng Anh. Nhiều từ tiếng Việt (đặc biệt các từ có dấu) không có sẵn nguyên vẹn trong từ điển của tokenizer nên bị cắt vụn thành nhiều token nhỏ (sub-words).

---

## Block 3 — Streaming & Độ Bền (trả lời sau Checkpoint 3)

### Câu 3.1 — Trải nghiệm người dùng với streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì
non-streaming lại phù hợp hơn?** (1 đoạn văn)
-> Streaming đặc biệt quan trọng trong các ứng dụng chat hoặc giao diện tương tác trực tiếp (UI/UX) vì nó giúp giảm thời gian chờ đợi cảm nhận (perceived latency), mang lại cảm giác phản hồi tức thì cho người dùng. Ngược lại, non-streaming phù hợp hơn cho các tác vụ chạy ngầm (batch processing, data extraction) nơi hệ thống chỉ cần lấy toàn bộ kết quả cuối cùng (thường là định dạng JSON) để xử lý tiếp mà không cần hiển thị từng chữ ra màn hình.

### Câu 3.2 — Vì sao backoff theo cấp số nhân?
**So với delay cố định (ví dụ luôn chờ 1 giây), exponential backoff có lợi
thế gì khi API bị quá tải? Điều gì xảy ra nếu hàng nghìn client cùng retry
với delay cố định giống nhau?**
-> Exponential backoff giúp giảm áp lực ngay lập tức lên server đang bị quá tải bằng cách giãn cách khoảng thời gian retry ngày càng thưa ra (ví dụ: 1s, 2s, 4s, 8s).
-> Nếu hàng nghìn client dùng delay cố định: Server sẽ bị "dội bom" request đồng loạt cùng lúc sau mỗi khoảng delay (hiệu ứng Thundering Herd), khiến hệ thống liên tục quá tải không thể phục hồi và có nguy cơ sập hoàn toàn.

---

## Block 4 — Mini-Project (trả lời sau Checkpoint 4)

### Câu 4.1 — Thiết kế persona
**Bạn chọn persona gì cho trợ lý của mình? Viết lại system prompt đó và giải
thích 1–2 lựa chọn từ ngữ quan trọng trong prompt (ví dụ: vì sao yêu cầu
"trả lời ngắn gọn", vì sao chỉ định ngôn ngữ...):**
-> Persona: "Bạn là một senior Python developer. Hãy trả lời ngắn gọn, luôn cung cấp code minh họa và giải thích bằng tiếng Việt."
-> Lựa chọn "ngắn gọn": Hạn chế việc model giải thích dài dòng các khái niệm cơ bản, giúp tiết kiệm token và thời gian đọc.
-> Lựa chọn "tiếng Việt": Đảm bảo model không tự động chuyển sang tiếng Anh khi gặp các từ khóa kỹ thuật.

### Câu 4.2 — Hạn chế & cải thiện
**Trợ lý của bạn hiện có hạn chế lớn nhất là gì (ví dụ: history chỉ 3 lượt,
không có bộ nhớ dài hạn, không kiểm duyệt nội dung...)? Đề xuất một cải
thiện cụ thể và mô tả ngắn cách triển khai:**
-> Hạn chế lớn nhất: Trợ lý chỉ có bộ nhớ (history) giới hạn 3 lượt, dẫn đến việc "mất trí nhớ" và quên ngữ cảnh nếu cuộc trò chuyện kéo dài.
-> Đề xuất cải thiện: Tích hợp cơ chế tóm tắt tự động (Summarization) cho lịch sử hội thoại.
-> Triển khai: Thay vì xóa hẳn tin nhắn cũ khi vượt quá 3 lượt, ta dùng model (như gpt-4o-mini) để tóm tắt các nội dung hội thoại cũ nhất, sau đó đưa bản tóm tắt này vào system prompt để duy trì ngữ cảnh dài hạn mà không tốn nhiều token.

---

## Danh Sách Kiểm Tra Nộp Bài

- [ ] `python grade.py` — xem điểm tự động, mục tiêu ≥ 75/100
- [ ] Cả 4 checkpoint pytest đều pass
- [ ] Tất cả 9 câu trong file này đã được trả lời
- [ ] Đã copy bài làm vào folder `solution/` và zip theo hướng dẫn README
