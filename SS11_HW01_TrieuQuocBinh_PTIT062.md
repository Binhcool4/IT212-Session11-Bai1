## Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn 

### 1. Đáp Án Chọn
**Phương án B**: Dùng prompt: "Đóng vai Senior Java Developer. Nhiệm vụ: Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng. Ngữ cảnh: Hệ thống E-commerce, cần validate trước khi gửi API thanh toán. Ràng buộc: Dùng Java 17, triển khai thuật toán Luhn, ném ra ngoại lệ IllegalArgumentException nếu thẻ rỗng hoặc chứa chữ cái. Định dạng: Chỉ trả về mã nguồn Java trong một code block, không giải thích."

### 2. Lý do chọn Phương án B (Áp dụng cấu trúc 5 thành phần)
Phương án này tuân thủ nghiêm ngặt cấu trúc thiết kế Prompt chuyên nghiệp, giúp AI hiểu đúng ngữ cảnh và tạo ra sản phẩm chất lượng cao, sẵn sàng đưa vào dự án thực tế:
* **Vai trò (Role):** "Senior Java Developer" giúp AI định hình phong cách viết code sạch (clean code), chuẩn mực và tối ưu hơn so với việc không định danh vai trò.
* **Mục tiêu (Goal):** Xác định chính xác yêu cầu là viết class `PaymentValidator` sử dụng thuật toán Luhn, tập trung đúng vào nghiệp vụ cần thiết.
* **Ngữ cảnh (Context):** Cung cấp thông tin dự án "E-commerce" giúp AI hiểu lý do cần validate (trước khi gọi API), từ đó đảm bảo tính thực tiễn của code.
* **Ràng buộc (Constraints):** Sử dụng "Java 17", "ném ngoại lệ IllegalArgumentException" và "không giải thích" giúp output đầu ra đồng nhất với chuẩn kỹ thuật của dự án, giảm thiểu việc phải chỉnh sửa lại code sau khi sinh.
* **Định dạng (Format):** Chỉ định rõ "chỉ trả về mã nguồn trong code block" giúp người dùng copy-paste trực tiếp vào IDE mà không cần lọc bỏ văn bản thừa.

### 3. Phân tích lỗ hổng và rủi ro của các phương án bị loại trừ

#### Phương án A: Prompt quá sơ sài
* **Thiếu tính chuyên nghiệp:** Prompt "ngắn gọn thôi nhé" là yêu cầu cảm tính, không định hướng kỹ thuật. AI có thể viết code dạng thủ tục cũ kỹ thay vì hướng đối tượng hiện đại.
* **Thiếu ràng buộc (Constraint failure):** Không quy định version Java hoặc cách xử lý ngoại lệ, dẫn đến rủi ro code sinh ra không tương thích với dự án hiện tại (ví dụ: dùng thư viện lỗi thời hoặc cách xử lý lỗi không đúng chuẩn).
* **Output không tối ưu:** AI có thể kèm theo những lời giải thích dài dòng hoặc không cần thiết, làm mất thời gian xử lý thủ công của lập trình viên.

#### Phương án C: Rủi ro "Lan man" (Context Overload)
* **Lạc đề (Task Fragmentation):** Việc trộn lẫn logic Java (thuật toán Luhn) với cấu trúc cơ sở dữ liệu (SQL) và hướng dẫn kết nối (JDBC) trong một prompt duy nhất khiến AI bị phân tâm.
* **Rủi ro bảo mật nghiêm trọng:** Yêu cầu "sinh database SQL để lưu thông tin thẻ" là một lỗ hổng bảo mật chết người. Theo chuẩn PCI-DSS, việc lưu trữ trực tiếp số thẻ tín dụng vào cơ sở dữ liệu là cực kỳ nguy hiểm. AI thực hiện yêu cầu này có thể vô tình khuyến khích hành vi không an toàn.
* **Ảo tưởng dữ liệu (Hallucination):** Việc yêu cầu quá nhiều tác vụ cùng lúc khiến AI dễ cung cấp các đoạn code kết nối JDBC mẫu không tối ưu, có thể chứa lỗ hổng SQL Injection nếu không được hướng dẫn kỹ về cách dùng PreparedStatement.