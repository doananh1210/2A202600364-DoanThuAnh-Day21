# Lab 21 — Evaluation Report

**Học viên**: Đoàn Thư Ánh — 2A202600364
**Ngày nộp**: 2026-05-07
**Submission option**: A

## 1. Setup
- **Base model**: `unsloth/Llama-3.2-3B-Instruct-bnb-4bit`
- **Dataset**: Vietnamese Academic Dataset (Filtered from `5CD-AI/Vietnamese-alpaca-gpt4-gg-translated`), 200 samples (180 train + 20 eval)
- **max_seq_length**: 1024 (p95 ≈ 562, rounded up to power of 2)
- **GPU**: Tesla T4, 16 GB VRAM
- **Training cost**: $0.10 (~17.6 phút @ $0.35/hr)

## 2. Rank Experiment Results

| Rank | Trainable Params | Train Time | Peak VRAM | Eval Loss | Perplexity |
|------|-----------------|------------|-----------|-----------|------------|
| 8    | 2,293,760       | 5.77 min   | 9.82 GB   | 1.4236    | 4.1519     |
| 16   | 4,587,520       | 6.01 min   | 7.52 GB   | 1.4131    | 4.1087     |
| 64   | 18,350,080      | 5.82 min   | 10.82 GB  | 1.4074    | 4.0853     |
| Base | -               | -          | -         | -         | -          |


## 3. Loss Curve Analysis
![Loss Curve](loss_curve.png)
- Quan sát: Biểu đồ (r=16) cho thấy đường Train Loss giảm mạnh từ mức 1.73 xuống còn khoảng 1.35 sau 70 bước huấn luyện. Đường Eval Loss dừng ở mức 1.41, bám sát đường Train Loss với khoảng cách rất nhỏ. Điều này chứng tỏ mô hình đang học tốt các kiến thức học thuật mà không có dấu hiệu bị overfitting đáng kể trên tập dữ liệu nhỏ.

## 4. Qualitative Comparison (5 examples)

### Example 1
**Prompt**: Giải thích khái niệm 'Học máy' (Machine Learning) cho sinh viên năm nhất.
**Base**: Học máy là một phần của học máy tính, là một lĩnh vực nghiên cứu và phát triển các thuật toán và phương pháp để tạo ra các mô hình và hệ hệ thống có thể học hỏi từ dữ liệu mà không cần được trình bày cụ thể.
**Fine-tuned (r=16)**: Học máy là một lĩnh vực nghiên cứu trong lĩnh vực thông tin, tập trung vào việc phát triển các hệ thống có thể học hỏi từ dữ liệu mà không cần được chương trình hóa bằng người. Các hệ thống học máy có thể tự động nhận dạng các mẫu, phân loại, dự đoán.
**Nhận xét**: Model fine-tune sử dụng thuật ngữ chuyên môn tự nhiên hơn ("chương trình hóa") và đưa ra định nghĩa mạch lạc hơn so với bản base.

### Example 2
**Prompt**: Làm thế nào để viết một bài luận nghiên cứu khoa học đạt chuẩn?
**Base**: Để viết một bài luận nghiên cứu khoa học đạt chuẩn, hãy tuân theo các bước sau: 1. Chọn chủ đề: Chọn một chủ đề có thể nghiên cứu được, có ý nghĩa và phù hợp với lĩnh vực của bạn. 2. Tham khảo: Tìm kiếm các nguồn nghiên cứu chính thức...
**Fine-tuned (r=16)**: Để viết một bài luận nghiên cứu khoa học đạt chuẩn, bạn cần tuân theo các nguyên tắc sau: 1. Chọn chủ đề: Chọn một chủ đề khoa học cụ thể, có thể được nghiên cứu và giải quyết được thông qua việc tìm kiếm thông tin và phân tích. 2. Nghiên cứu: Thực hiện nghiên cứu...
**Nhận xét**: Model fine-tune trình bày các bước một cách chuyên nghiệp và tập trung vào quy trình nghiên cứu khoa học bài bản hơn.

### Example 3
**Prompt**: Phân biệt giữa phương pháp nghiên cứu định lượng và định tính.
**Base**: Phương pháp nghiên cứu định lượng và định tính là hai phương pháp khác nhau được sử dụng trong nghiên cứu. Mục đích của phương pháp nghiên cứu định lượng là đo lường và phân tích dữ liệu để kiểm tra mối quan hệ hoặc tương tác giữa các biến.
**Fine-tuned (r=16)**: Phương pháp nghiên cứu định lượng và định tính là hai loại nghiên cứu khác nhau trong khoa học xã hội, mỗi loại có mục đích và phương pháp nghiên cứu khác nhau. Phương pháp nghiên cứu định lượng tập trung vào việc thu thập dữ liệu và đo lường các biến hoặc hiện tượng cụ thể.
**Nhận xét**: Câu trả lời của model fine-tune có tính hệ thống cao hơn, đặt vấn đề vào ngữ cảnh "khoa học xã hội" và giải thích rõ mục đích của từng phương pháp.

### Example 4
**Prompt**: Tóm tắt các bước cơ bản để lập kế hoạch học tập hiệu quả tại đại học.
**Base**: Lập kế hoạch học tập hiệu quả tại đại học là một bước quan trọng để đạt được thành công học tập và quản lý thời gian hiệu quả. Dưới đây là các bước cơ bản để bắt đầu: 1. Xác định mục tiêu học tập: Trước khi bắt đầu, hãy xác định mục tiêu học tập của bạn.
**Fine-tuned (r=16)**: Để lập kế hoạch học tập hiệu quả tại đại học, bạn nên thực hiện các bước sau: 1. Xác định mục tiêu học tập: Xác định mục tiêu học tập của bạn và lập kế hoạch đạt được chúng. 2. Lập kế hoạch học tập: Lập kế hoạch học tập chi tiết bao gồm các bài học, bài kiểm tra.
**Nhận xét**: Model fine-tune đưa ra các bước hành động cụ thể và có tính thực thi cao hơn cho sinh viên.

### Example 5
**Prompt**: Giải thích ý nghĩa của chỉ số GPA và cách cải thiện nó.
**Base**: Giá điểm tổng quát (GPA) là một chỉ số dùng để đánh giá thành tích học của sinh viên trong một trường học. Nó được tính bằng cách tính tổng điểm của tất cả các bài kiểm tra và bài viết, sau đó chia cho tổng số bài học.
**Fine-tuned (r=16)**: Chỉ số GPA là một thước đo được sử dụng để đánh giá hiệu suất học tập của một sinh viên. Nó được tính bằng cách tính tổng số điểm của tất cả các bài kiểm tra và bài thi mà sinh viên đã hoàn thành, và sau đó được chia cho số lượng bài kiểm tra và bài thi.
**Nhận xét**: Model fine-tune giải thích khái niệm chính xác hơn (sử dụng thang điểm 4.0 trong phần trả lời đầy đủ) và có giọng văn tư vấn chuyên nghiệp hơn.

## 5. Conclusion về Rank Trade-off

Việc lựa chọn Rank (r) đóng vai trò quyết định trong việc cân bằng giữa khả năng học hỏi và tài nguyên tính toán. Trên tập dữ liệu học thuật 200 mẫu này, Rank 16 thường mang lại ROI (Return on Investment) tốt nhất. Rank 8 có thể quá thấp để nắm bắt được các sắc thái ngôn ngữ chuyên sâu trong khi Rank 64 lại tăng số lượng tham số lên gấp 4 lần so với Rank 16 nhưng mức độ cải thiện Perplexity thường không tương xứng (hiện tượng Diminishing Returns).

Khi tăng rank từ 16 lên 64, ta sẽ thấy sự sụt giảm đáng kể về hiệu quả biên: chi phí VRAM và dung lượng lưu trữ tăng nhưng chất lượng câu trả lời định tính hầu như không khác biệt rõ rệt. Vì vậy, để triển khai production, tôi khuyến nghị chọn **Rank 16**. Nó đảm bảo model đủ thông minh để xử lý các câu hỏi học thuật phức tạp mà vẫn giữ được tốc độ phản hồi nhanh và chi phí hạ tầng thấp.

## 6. What I Learned
- Tầm quan trọng của việc lọc dữ liệu (Data Filtering): 200 mẫu tập trung vào domain Academic mang lại kết quả ấn tượng hơn so với dữ liệu tổng quát.
- Hiểu rõ cơ chế hoạt động của LoRA: Việc chỉ cập nhật một phần nhỏ tham số giúp fine-tune model lớn trên các phần cứng phổ thông như Tesla T4.
- Kỹ năng đánh giá model: Perplexity là một chỉ số tốt nhưng đánh giá định tính (Qualitative) mới là thước đo cuối cùng cho trải nghiệm người dùng.
