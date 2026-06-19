# Đáp án lựa chọn

Chọn phương án B.

---

# Giải thích

Phương án B là tối ưu nhất vì đây là một ví dụ đúng của kỹ thuật Iterative Prompting: không yêu cầu AI "viết lại từ đầu" một cách mơ hồ mà cung cấp phản hồi cụ thể dựa trên vấn đề của lời giải trước.

Phương án B chỉ rõ:

* Nguyên nhân:

```text
Thuật toán đệ quy hiện tại có độ phức tạp O(2^N)
```

* Hiện tượng thực tế:

```text
n = 50 làm hệ thống chạy rất chậm hoặc treo
```

* Giải pháp mong muốn:

```text
Dynamic Programming (Tabulation hoặc Memoization)
```

* Mục tiêu hiệu năng:

```text
Time Complexity: O(N)
Space Complexity: O(1) hoặc O(N)
```

* Ràng buộc kỹ thuật:

```text
Giữ nguyên kiểu trả về long
```

Nhờ đó AI được "điều hướng" rất rõ ràng và ít có khả năng sinh ra một thuật toán không phù hợp.

---

# Vì sao phương án B tốt nhất?

## 1. Mô tả rõ vấn đề

Không chỉ nói "code chậm", mà chỉ ra nguyên nhân:

```text
Đệ quy Fibonacci cổ điển có độ phức tạp O(2^N)
```

AI hiểu chính xác cần xử lý hiệu năng chứ không phải sửa lỗi cú pháp.

---

## 2. Chỉ định thuật toán cụ thể

Yêu cầu:

```text
Dynamic Programming
- Tabulation
hoặc
- Memoization
```

AI sẽ tập trung vào các giải pháp phù hợp thay vì thử nhiều cách khác nhau.

---

## 3. Đưa ra mục tiêu định lượng

Yêu cầu:

```text
Time Complexity = O(N)
```

và

```text
Space Complexity = O(1) hoặc O(N)
```

đây là những ràng buộc kỹ thuật rất quan trọng.

---

## 4. Bảo toàn giao diện hàm

```text
Giữ nguyên kiểu trả về long
```

Điều này tránh việc AI tự ý đổi sang BigInteger hoặc kiểu dữ liệu khác, gây ảnh hưởng đến các phần code đang sử dụng hàm fib().

---

# Loại trừ phương án A

### Prompt

```text
"Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."
```

## Nhược điểm

Quá mơ hồ.

"Thuật toán khác tối ưu hơn" có thể khiến AI:

* Viết lại bằng đệ quy + cache.
* Sử dụng Stream API.
* Sử dụng ForkJoinPool.
* Sử dụng BigInteger.
* Hoặc chỉ tối ưu nhỏ mà vẫn dùng đệ quy.

Không có:

* Độ phức tạp mục tiêu.
* Thuật toán mong muốn.
* Ràng buộc kiểu dữ liệu.

Do đó kết quả thiếu tính kiểm soát.

---

# Loại trừ phương án C

### Prompt

```text
"Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."
```

## Nhược điểm

Đây là hướng giải quyết sai bản chất.

Vấn đề nằm ở:

```text
Thuật toán O(2^N)
```

chứ không phải ở việc chạy tuần tự hay song song.

Parallel Stream không loại bỏ được số lượng lời gọi đệ quy khổng lồ.

Ví dụ:

```text
fib(50)
```

vẫn tạo ra hàng tỷ lời gọi hàm.

Thậm chí:

* Overhead của parallel stream.
* Context switching.
* Thread management.

có thể làm chương trình còn chậm hơn.

Ngoài ra Fibonacci không phải bài toán phù hợp với Stream API.

---

# Kết luận

| Phương án | Đánh giá                                                     |
| --------- | ------------------------------------------------------------ |
| A         | Mơ hồ, thiếu ràng buộc                                       |
| B         | ✓ Tối ưu nhất                                                |
| C         | Sai hướng tối ưu, giải quyết triệu chứng thay vì nguyên nhân |

Phương án B là lựa chọn tốt nhất vì nó áp dụng đúng tinh thần của Iterative Prompting:

1. Phân tích vấn đề của lời giải trước.
2. Chỉ rõ thuật toán mong muốn.
3. Đưa ra mục tiêu độ phức tạp cụ thể.
4. Đặt các ràng buộc kỹ thuật cần giữ nguyên.

Nhờ vậy AI có đủ thông tin để chuyển từ thuật toán Fibonacci đệ quy O(2^N) sang Dynamic Programming O(N), giúp tính được Fibonacci(50) một cách hiệu quả và ổn định.
