---
title: "Tự đánh giá"
date: 2026-11-13
weight: 6
chapter: false
pre: " <b>6.</b> "
---

Trong kỳ thực tập First Cloud AI Journey, em cùng nhóm xây dựng Ownword cho người học tiếng Anh vốn nhận ra khá nhiều từ nhưng ít dùng được khi viết. Người học có thể mô tả ý định diễn đạt để tìm từ phù hợp, lưu vào WordBoard rồi luyện nhớ lại sau. Em góp phần định hình luồng từ vựng, phần luyện tập và tham gia dựng bản thử nghiệm trên AWS.

[Workshop Ownword](../5-workshop/) ghi lại mô hình triển khai nhóm đã dùng, với ứng dụng chạy trên Lightsail và dữ liệu người học nằm trong cơ sở dữ liệu RDS riêng tư. Em phụ trách một phần cấu hình đăng nhập Google qua Cognito và kiểm tra email cảnh báo sao lưu. Những lúc kết quả thực tế khác với hướng dẫn lab, em cùng các bạn kiểm tra lại cách dịch vụ chạy rồi tìm cách gỡ.

## Mức tự đánh giá

| STT | Tiêu chí | Nội dung tự đánh giá | Tốt | Khá | Trung bình |
| ---: | --- | --- | :---: | :---: | :---: |
| 1 | Kiến thức chuyên môn | Nắm các dịch vụ AWS đã dùng trong Ownword (Lightsail, RDS, Cognito, S3, CloudWatch, SNS, KMS, Bedrock) và chọn dịch vụ phù hợp hơn với nhu cầu lẫn chi phí | ⬜ | ✅ | ⬜ |
| 2 | Khả năng tự học & nghiên cứu | Hoàn thành các bài lab Cloud Journey, tự tra tài liệu AWS khi kết quả thực tế khác hướng dẫn và so sánh các ứng dụng học từ để định hình Ownword | ✅ | ⬜ | ⬜ |
| 3 | Tính chủ động trong công việc | Chủ động phát hiện lỗi trống định nghĩa khi thêm từ thủ công, báo lỗi gợi ý chữ cái đầu sớm và đề xuất chỉnh giao diện, luồng luyện tập trên Ownword | ⬜ | ✅ | ⬜ |
| 4 | Kỷ luật & tuân thủ quy định | Tuân thủ quy định thực tập, giữ tiến độ đều đặn, cập nhật nhật ký hằng tuần và hoàn thành các mốc đúng hạn | ✅ | ⬜ | ⬜ |
| 5 | Kỹ năng giao tiếp | Trao đổi rõ ràng với mentor, các anh chị admin và nhóm khi trình bày ý tưởng, tiếp thu góp ý và báo rõ các thay đổi ảnh hưởng đến cách chạy ứng dụng | ✅ | ⬜ | ⬜ |
| 6 | Làm việc nhóm (Teamwork) | Phối hợp chặt chẽ cùng các bạn trong nhóm Gi Group, lắng nghe góp ý tối ưu chi phí và cùng nhau gỡ lỗi hạ tầng AWS | ✅ | ⬜ | ⬜ |
| 7 | Năng lực giải quyết vấn đề | Xử lý được các lỗi thực tế như thiếu quyền IAM, chính sách KMS cho cảnh báo SNS và liên kết đăng nhập Google trên Cognito, dù ban đầu khoanh vùng nguyên nhân còn chậm | ⬜ | ✅ | ⬜ |
| 8 | Đóng góp cho Workshop | Định hình luồng từ vựng và luyện tập trên Ownword, cấu hình đăng nhập Google qua Cognito, sao lưu S3, cảnh báo KMS/SNS và tổng hợp báo cáo workshop song ngữ | ✅ | ⬜ | ⬜ |

## Phần đóng góp của em trong dự án Ownword

Cả nhóm trao đổi với nhau về những gì người học thật sự cần ở Ownword. Từ đó, em xác định cách các tính năng từ vựng và luyện tập nên chạy, trực tiếp xây dựng và chỉnh sửa chúng, rồi cùng các bạn cấu hình và kiểm tra bản thử nghiệm trên AWS.

Ở mảng từ vựng và WordBoard, em thấy mấy từ thêm thủ công hay bị trống định nghĩa trên WordBoard lẫn thẻ ôn tập, nên đổi luồng sang lưu từ ngay rồi để ứng dụng tự bổ sung định nghĩa chạy nền. Em cũng góp ý hiện nghĩa tiếng Việt ngay ở danh sách gợi ý đầu tiên và thu nhỏ nút phát âm trên thẻ WordBoard cho gọn hơn.

Với phần luyện tập và thẻ ôn tập, em làm thao tác lật và chuyển thẻ bằng bàn phím, chạm để lật thẻ trên điện thoại, đồng thời phát hiện lỗi gợi ý chữ cái đầu tự bật trước khi người học bấm xem. Riêng bài đặt câu, người học nên được tự chọn chủ đề miễn là dùng từ đúng ngữ cảnh, nên nhóm bỏ chủ đề cố định khỏi dữ liệu gửi cho mô hình chấm câu.

Về phần AWS, em cấu hình Google làm nhà cung cấp danh tính trong Amazon Cognito, chạy script triển khai liên kết tài khoản trên AWS CloudShell và kiểm tra để chắc chắn đăng nhập bằng Google vẫn mở đúng WordBoard cũ. Em cũng chạy phần thiết lập sao lưu lên S3, áp dụng bản sửa quyền KMS cho kênh cảnh báo vận hành rồi xác nhận email cảnh báo thử đã gửi về hộp thư.

## Điều em muốn cải thiện

- Em từng bỏ sót vài cách cắt giảm chi phí AWS khá lớn. Phần nhiều do các bạn trong nhóm phát hiện và nhắc lại, nhờ vậy cả nhóm tránh được phương án tốn kém hơn. Sau này em cần tính và so sánh chi phí sớm hơn, lúc thiết kế còn dễ sửa.
- Hồi đầu kỳ thực tập, em khoanh vùng sự cố trên AWS khá chậm. Qua mấy lần gỡ lỗi như thiếu quyền IAM, tốc độ tìm nguyên nhân có đỡ hơn, nhưng em vẫn cần ghi chú rõ các bước đã thử để đỡ kiểm tra lặp lại cùng một chỗ.
- Mỗi khi học được dịch vụ AWS mới, em hay muốn đưa ngay vào Ownword. Vài lựa chọn ban đầu chưa thật sự hợp với bài toán nên phải đổi lại khi hiểu rõ hơn nhu cầu ứng dụng và các phương án khác. Lần tới, em sẽ so sánh kỹ hơn trước khi thêm dịch vụ mới.
- Dù cố giữ lịch sử Git gọn và viết mã dễ đọc, một vài thay đổi của em vẫn gây lỗi khiến các bạn phải mất công xử lý thêm. Trước khi bàn giao, em cần tự rà kỹ hơn và nói rõ những chỗ ảnh hưởng tới cách chạy hoặc kiểm thử của cả nhóm.
