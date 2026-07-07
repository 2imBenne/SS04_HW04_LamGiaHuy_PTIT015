# Bài tập 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

## Phần 1: Đáp án lựa chọn
Khẳng định đáp án chính xác và tối ưu nhất là **Phương án B**.

## Phần 2: Giải thích lý do lựa chọn Phương án B
Phương án B thể hiện xuất sắc kỹ thuật Prompt lặp (Iterative Prompting) thông qua các khía cạnh sau:
- **Đánh giá & Phản hồi (Feedback):** Prompt đã chỉ thẳng ra điểm tắc nghẽn (bottleneck) của đoạn code cũ ("độ phức tạp $O(2^N)$, gây treo hệ thống khi n = 50"). Việc đưa ra con số cụ thể giúp AI hiểu rõ mức độ nghiêm trọng của vấn đề về hiệu suất.
- **Tinh chỉnh & Ràng buộc (Refine & Constraint):** Thay vì yêu cầu chung chung, prompt đưa ra định hướng kỹ thuật vô cùng rõ ràng: Dùng "Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization)" để ép độ phức tạp thời gian về $O(N)$.
- **Bảo toàn Ngữ cảnh (Context):** Câu chốt "Giữ nguyên kiểu trả về long" đảm bảo AI không tự ý đổi logic giao tiếp (interface) của hàm, tránh gây lỗi (regression bug) cho các module khác đang phụ thuộc và gọi hàm này.

## Phần 3: Phân tích nhược điểm của 2 phương án còn lại
- **Phương án A:** Đây là một prompt quá "lười biếng" và chung chung. Lệnh "tối ưu hơn" thiếu Ràng buộc (Constraint) về mặt thuật toán. Khi nhận được yêu cầu này, AI có thể sẽ thử một cách khác nhưng vẫn chưa đạt đến $O(N)$ (ví dụ: nó vẫn dùng đệ quy nhưng cố gắng cache sơ sài), vi phạm nguyên lý "Garbage In, Garbage Out".
- **Phương án C:** Phương án này mắc sai lầm nghiêm trọng về kiến thức lập trình (Misdirection/Hallucination). Bản chất của dãy Fibonacci là phần tử sau phụ thuộc trực tiếp vào kết quả của 2 phần tử trước nó (tính tuần tự tuyệt đối). Việc ép AI dùng `Java Stream API` và `parallel` là sai hoàn toàn ngữ cảnh. Cách tiếp cận này sẽ làm hệ thống chậm thêm vì chi phí tạo luồng (thread overhead) mà lại không giải quyết được vấn đề cốt lõi là sự chồng lặp các bài toán con (overlapping subproblems).
