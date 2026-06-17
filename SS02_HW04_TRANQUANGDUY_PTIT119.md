# BÀI 4: Phân tích & Lựa chọn (Liêm chính học thuật và Kiểm chứng đầu ra)

## Đáp án lựa chọn

**Phương án B**

## Phân tích

Phương án B thể hiện đúng trách nhiệm học thuật và vai trò của người học khi sử dụng AI. AI chỉ là công cụ hỗ trợ sinh mã nguồn, còn người học phải có trách nhiệm kiểm chứng tính đúng đắn của kết quả trước khi sử dụng hoặc nộp bài.

Trong bài toán tài chính, việc sử dụng kiểu dữ liệu `double` có thể dẫn đến sai số làm tròn do cách biểu diễn số thực trong hệ nhị phân. Vì vậy, người học cần nhận diện được rủi ro này, tra cứu tài liệu Java chính thức và áp dụng giải pháp phù hợp là sử dụng lớp `BigDecimal` kết hợp với `RoundingMode` để đảm bảo độ chính xác của các phép tính tiền tệ.

Ngoài ra, việc tự thiết kế các trường hợp kiểm thử với số tiền lớn, lãi suất nhỏ hoặc thời gian gửi dài giúp xác minh tính chính xác của chương trình thay vì chỉ tin tưởng hoàn toàn vào kết quả do AI tạo ra. Đây chính là năng lực "kiểm duyệt viên" (Verifier) được nhấn mạnh trong Lesson 5.

## Nhược điểm của phương án A

Phương án A thể hiện sự phụ thuộc hoàn toàn vào AI và bỏ qua trách nhiệm kiểm chứng kết quả. Mặc dù chương trình có thể vượt qua một số bộ kiểm thử đơn giản, nhưng vẫn tồn tại rủi ro sai số khi áp dụng vào các bài toán tài chính thực tế.

Hành động sao chép nguyên văn mã nguồn do AI sinh ra mà không đánh giá tính đúng đắn về mặt kỹ thuật là không phù hợp với tinh thần liêm chính học thuật và không thể hiện năng lực phân tích của người học.

## Nhược điểm của phương án C

Phương án C không giải quyết được vấn đề cốt lõi. Kiểu dữ liệu `float` cũng là số thực dấu phẩy động và còn có độ chính xác thấp hơn `double`, do đó nguy cơ sai số tài chính thậm chí còn lớn hơn.

Ngoài ra, việc thay đổi kiểu dữ liệu chỉ để tiết kiệm bộ nhớ mà không nghiên cứu yêu cầu nghiệp vụ, không tham khảo tài liệu kỹ thuật và không thực hiện kiểm thử là một cách tiếp cận thiếu trách nhiệm đối với chất lượng phần mềm.