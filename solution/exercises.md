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

Kết quả test lại thực tế (gọi trực tiếp `call_openai`):
- temperature = 0.0 | latency ~3.69s: Một sự thật thú vị về Việt Nam là đất nước này có một trong những hệ thống hang động lớn nhất thế giới, đó là hang Sơn Đoòng. Nằm trong Vườn quốc gia Phong Nha-Kẻ Bàng ở tỉnh Quảng Bình, hang Sơn Đoòng được phát hiện vào năm 1991 và chính thức được công nhận là hang động lớn nhất thế giới vào năm 2009. Hang có chiều dài hơn 5 km, cao 200 m và rộng 150 m. Bên trong hang có cả một hệ sinh thái riêng với rừng cây, sông ngầm và các loài động thực vật độc đáo. Hang Sơn Đoòng đã trở thành một điểm đến hấp dẫn cho những người yêu thích khám phá và phiêu lưu từ khắp nơi trên thế giới.
- temperature = 0.5 | latency ~4.16s: Một sự thật thú vị về Việt Nam là đất nước này có một trong những hệ thống hang động lớn nhất thế giới, đó là hang Sơn Đoòng. Nằm trong Vườn quốc gia Phong Nha-Kẻ Bàng thuộc tỉnh Quảng Bình, hang Sơn Đoòng được phát hiện vào năm 1991 và được khảo sát chi tiết vào năm 2009. Hang có chiều dài hơn 5 km, cao 200 mét và rộng 150 mét, đủ lớn để chứa cả một tòa nhà chọc trời 40 tầng. Bên trong hang có cả một dòng sông ngầm và một khu rừng riêng biệt, tạo nên một hệ sinh thái độc đáo và phong phú. Hang Sơn Đoòng đã trở thành một điểm đến hấp dẫn cho những người yêu thích khám phá và phiêu lưu từ khắp nơi trên thế giới.
- temperature = 1.0 | latency ~3.67s: Một sự thật thú vị về Việt Nam là đất nước này có Hang Sơn Đoòng, hang động tự nhiên lớn nhất thế giới. Nằm trong Vườn quốc gia Phong Nha-Kẻ Bàng thuộc tỉnh Quảng Bình, Hang Sơn Đoòng được hình thành khoảng 2-5 triệu năm trước, nhưng chỉ được phát hiện vào năm 1991 và công nhận rộng rãi vào năm 2009. Hang động này có chiều dài hơn 5 km, cao khoảng 200 mét và rộng 150 mét, thậm chí có một khu rừng riêng và hệ sinh thái bên trong. Điều này khiến Hang Sơn Đoòng trở thành một điểm đến hấp dẫn cho những người đam mê khám phá và du lịch mạo hiểm.
- temperature = 1.5 | latency ~3.97s: Một sự thật thú vị về Việt Nam là quốc gia này có "hang động lớn nhất thế giới" được biết đến là Hang Sơn Đoòng. Hang này nằm trong Vườn quốc gia Phong Nha-Kẻ Bàng, thuộc tỉnh Quảng Bình. Sơn Đoòng có chiều dài hơn 5 km, cao 200 m và rộng 150 m. Bên trong hang, có cả một dòng sông ngầm và hệ sinh thái độc đáo, với rừng cây và các loài động vật đa dạng. Hang động này được phát hiện vào năm 1991 bởi một người dân địa phương tên Hồ Khanh và được thám hiểm chi tiết bởi đoàn thám hiểm người Anh vào năm 2009.

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Quy luật chính là: temperature càng thấp thì câu trả lời càng ổn định, nhất quán và dễ kiểm soát; temperature càng cao thì cách diễn đạt càng đa dạng và ngẫu hứng. Trong lần test lại này, cả 4 mức đều trả lời đúng chủ đề, nhưng mức 0.0-0.5 gần như "giữ khung" thông tin cố định, còn 1.0-1.5 linh hoạt hơn trong cách dùng từ và triển khai ý. Nói ngắn gọn, temperature là tham số cân bằng giữa tính nhất quán và tính sáng tạo.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Mình sẽ đặt temperature khoảng 0.2-0.4 (khuyến nghị mặc định 0.3) cho chatbot hỗ trợ khách hàng. Lý do là nhóm tác vụ này ưu tiên đúng chính sách, đúng quy trình và trả lời nhất quán hơn là sáng tạo, nên cần mức ngẫu nhiên thấp để giảm rủi ro sai lệch. Nếu cần thân thiện hơn trong một số kịch bản mềm (chào hỏi, chăm sóc), có thể tăng nhẹ lên 0.5 nhưng không nên cao hơn lâu dài.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> *Câu trả lời của bạn*
> Tổng output token mỗi ngày: 10,000 x 3 x 350 = 10,500,000 token. Chi phí ước tính: GPT-4o = (10,500,000 / 1000) x 0.010 = 105 USD/ngày; GPT-4o-mini = (10,500,000 / 1000) x 0.0006 = 6.3 USD/ngày. Vì vậy GPT-4o đắt hơn khoảng 105 / 6.3 = 16.67 lần (xấp xỉ 16.7 lần).

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *Câu trả lời của bạn*
> GPT-4o xứng đáng khi cần suy luận phức tạp và độ chính xác cao, ví dụ trợ lý phân tích hợp đồng, tư vấn quy trình nội bộ quan trọng hoặc tác vụ đa bước ảnh hưởng trực tiếp đến quyết định kinh doanh. GPT-4o-mini phù hợp hơn cho khối lượng lớn tác vụ lặp lại như FAQ, phân loại ticket, tóm tắt ngắn, nơi yêu cầu chính là tốc độ và chi phí thấp nhưng vẫn giữ chất lượng chấp nhận được.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> *Câu trả lời của bạn*
> Streaming quan trọng nhất ở các trải nghiệm hội thoại thời gian thực, nơi người dùng cần cảm giác phản hồi ngay (chat hỗ trợ, trợ lý học tập, copilot viết nội dung), vì việc thấy token xuất hiện dần làm giảm cảm nhận chờ đợi và tăng độ tin cậy rằng hệ thống đang xử lý. Ngược lại, non-streaming phù hợp hơn khi ứng dụng cần toàn bộ kết quả mới xử lý tiếp (ví dụ parse JSON, hậu kiểm định dạng, lưu báo cáo hoàn chỉnh, hoặc pipeline backend), vì lúc đó tính toàn vẹn đầu ra quan trọng hơn trải nghiệm “hiện dần”.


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
