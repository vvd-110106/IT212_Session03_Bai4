# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp và tối ưu - Iterative Prompting)

### 1. Đáp án lựa chọn
**Phương án C.**

### 2. Phân tích sự tối ưu của phương án C
Phương án C thể hiện chính xác bản chất của **Iterative Prompting (Quy trình Prompt lặp)** thông qua 3 bước cốt lõi:
* **Đánh giá (Evaluation):** Người học đóng vai trò kiểm soát chất lượng, nhận ra mã nguồn hiện tại của AI chưa đạt yêu cầu về mặt hiệu năng (thuật toán $O(n)$ là quá chậm cho số lớn).
* **Nhận diện lỗi (Error Identification):** Việc phản hồi trong cùng phiên chat giúp AI tận dụng được toàn bộ **ngữ cảnh (Context Window)** đã xây dựng trước đó, thay vì phải giải thích lại toàn bộ yêu cầu từ đầu.
* **Tinh chỉnh (Refinement):** Người học đưa ra chỉ dẫn cụ thể về mặt kỹ thuật ("chạy đến căn bậc hai của n", "giảm độ phức tạp xuống $O(\sqrt{n})$"). Điều này định hướng chính xác để AI cải thiện kết quả, biến AI thành một "pair programmer" thực thụ thay vì một công cụ trả về kết quả một lần duy nhất.

### 3. Phân tích nhược điểm của các phương án còn lại
* **Phương án A (Bỏ cuộc):** Đây là hành vi từ bỏ việc sử dụng công cụ hỗ trợ thông minh. Thay vì tận dụng AI để học cách tối ưu thuật toán, người học lại chọn cách làm thủ công, lãng phí tiềm năng của công nghệ và mất đi cơ hội rèn luyện kỹ năng đặt câu hỏi/điều khiển AI.
* **Phương án B (Mở phiên chat mới):** Đây là hành vi thiếu hiệu quả ("đập đi xây lại"). Mở phiên chat mới sẽ làm mất toàn bộ ngữ cảnh đã trao đổi, buộc AI phải "học lại từ đầu". Việc thay đổi kiểu chữ (viết hoa) là mê tín kỹ thuật, không có tác động logic nào lên khả năng xử lý của mô hình ngôn ngữ lớn (LLM).