# IT001 – ĐỀ THI THỰC HÀNH THAM KHẢO

> **Môn học:** IT001 – Nhập môn Lập trình
> **Trường:** University of Information Technology (UIT)
> **Nền tảng:** WeCode Judge
> **Ngôn ngữ lập trình:** C++
> **Mục đích:** Tổng hợp đề thi tham khảo phục vụ ôn tập thực hành cuối kỳ.

---

## 1. Danh sách đề tham khảo

Tổng hợp 04 bài tập tham khảo được cung cấp từ hệ thống WeCode.

| STT | Mã đề | Tên bài toán                       | Nội dung chính                | Đường dẫn                                                           |
| --- | ----- | ---------------------------------- | ----------------------------- | ------------------------------------------------------------------- |
| 01  | 102   | Tìm số Fibonacci thứ n             | Điều kiện, vòng lặp, toán học | [WeCode](https://khmt.uit.edu.vn/wecode25/it00x/practice/show/102)  |
| 02  | 4436  | Đại hội Đảng                       | Rẽ nhánh, xử lý nhiều input   | [WeCode](https://khmt.uit.edu.vn/wecode25/it00x/practice/show/4436) |
| 03  | 4434  | Avatar – Mô phỏng lực hút Trái Đất | Mảng hai chiều, mô phỏng      | [WeCode](https://khmt.uit.edu.vn/wecode25/it00x/practice/show/4434) |
| 04  | 4437  | Vận chuyển                         | Tham lam, sắp xếp, tối ưu hóa | [WeCode](https://khmt.uit.edu.vn/wecode25/it00x/practice/show/4437) |

**Lưu ý:** Bài tập số 5 trong danh sách tham khảo ban đầu đã đóng, không còn được đưa vào bộ đề này.

---

# 2. Nội dung chi tiết các đề

## Problem 01 – Tìm số Fibonacci thứ n (Template)

- **Mã đề:** 102
- **Đường dẫn:** [Problem 5.09 – WeCode](https://khmt.uit.edu.vn/wecode25/it00x/practice/show/102)
- **Mức độ:** Cơ bản
- **Kiến thức:** Điều kiện, vòng lặp, dãy Fibonacci, kiểm tra giới hạn.

### Đề bài

Viết chương trình nhập vào số nguyên `x` sao cho `1 ≤ x ≤ 30`.

- Nếu `x` không thỏa điều kiện, chương trình xuất ra màn hình thông báo:

  `So <x> khong nam trong khoang [1,30].`

- Nếu `x` nằm trong khoảng `[1,30]`, chương trình xuất ra màn hình số Fibonacci thứ `x`.

**Định nghĩa số Fibonacci:** [Wikipedia – Dãy Fibonacci](https://vi.wikipedia.org/wiki/D%C3%A3y_Fibonacci).

### Input

Một số nguyên `x`.

### Output

- Thông báo lỗi nếu `x` không hợp lệ.
- Ngược lại, xuất ra số Fibonacci thứ `x`.

### Ví dụ

**Input:**

```text
-6
```

**Output:**

```text
So -6 khong nam trong khoang [1,30].
```

**Input:**

```text
6
```

**Output:**

```text
8
```

### Gợi ý kiến thức cần vận dụng

- Kiểm tra điều kiện đầu vào.
- Sử dụng `if-else`.
- Tính toán dãy Fibonacci.
- Xử lý trường hợp đầu vào không hợp lệ.

---

## Problem 02 – Đại hội Đảng

- **Mã đề:** 4436
- **Đường dẫn:** [WeCode – Đại hội Đảng](https://khmt.uit.edu.vn/wecode25/it00x/practice/show/4436)
- **Mức độ:** Cơ bản – Trung bình
- **Kiến thức:** Rẽ nhánh, xử lý nhiều dữ liệu đầu vào, vòng lặp.

### Đề bài

Đại hội đại biểu toàn quốc của Đảng Cộng sản Việt Nam là sự kiện chính trị quan trọng, trải qua nhiều kỳ Đại hội với những dấu ấn lịch sử khác nhau.

Yêu cầu viết chương trình nhập một dãy số nguyên dương, mỗi số tương ứng với một năm.

Với mỗi năm, xuất ra thông tin về kỳ Đại hội tương ứng và địa điểm tổ chức.

Các trường hợp đặc biệt:

- Nếu năm nhỏ hơn 1930, xuất:

  `Lúc này ta chưa có Đảng`

- Nếu năm từ 1930 đến trước năm tổ chức Đại hội khóa I, xuất:

  `Lúc này Đảng ta chưa đại hội`

- Nếu năm lớn hơn 2026, xuất:

  `Em đi xây tương lai chứ em không đoán đại`

### Input

Một dãy số nguyên dương. Input kết thúc bằng số `0`.

### Output

Với mỗi năm đầu vào, xuất một chuỗi tương ứng trên một dòng.

### Ví dụ 1

**Input:**

```text
1916 1989 1979 2017 1913 1957 2007 1986 1987 1990 0
```

**Output:**

```text
Lúc này ta chưa có Đảng
VI - Thủ đô Hà Nội
IV - Thủ đô Hà Nội
XII - Thủ đô Hà Nội
Lúc này ta chưa có Đảng
II - Xã Vĩnh Quang, huyện Chiêm Hóa, tỉnh Tuyên Quang
X - Thủ đô Hà Nội
VI - Thủ đô Hà Nội
VI - Thủ đô Hà Nội
VI - Thủ đô Hà Nội
```

### Ví dụ 2

**Input:**

```text
1973 1946 1910 1985 1958 1945 1929 2010 1976 1956 0
```

**Output:**

```text
III - Thủ đô Hà Nội
I - Ma cao (Trung Quốc)
Lúc này ta chưa có Đảng
V - Thủ đô Hà Nội
II - Xã Vĩnh Quang, huyện Chiêm Hóa, tỉnh Tuyên Quang
I - Ma cao (Trung Quốc)
Lúc này ta chưa có Đảng
X - Thủ đô Hà Nội
IV - Thủ đô Hà Nội
II - Xã Vĩnh Quang, huyện Chiêm Hóa, tỉnh Tuyên Quang
```

### Lưu ý từ đề bài

Năm Đại hội khóa XIV trong infographic được sử dụng làm nguồn tham khảo bị sai.

### Gợi ý kiến thức cần vận dụng

- Vòng lặp đọc dữ liệu đến khi gặp `0`.
- Cấu trúc `if-else if-else`.
- Phân chia các khoảng giá trị.
- Xử lý nhiều kết quả đầu ra liên tiếp.

---

## Problem 03 – Avatar: Mô phỏng lực hút Trái Đất

- **Mã đề:** 4434
- **Đường dẫn:** [WeCode – Avatar](https://khmt.uit.edu.vn/wecode25/it00x/practice/show/4434)
- **Mức độ:** Trung bình
- **Kiến thức:** Mảng hai chiều, duyệt ma trận, mô phỏng trạng thái.

### Đề bài

Trong thế giới Avatar, đất đá chứa nhiều unobtainium – một vật chất siêu dẫn. Các hòn đảo có thể lơ lửng trên không trung nhờ từ trường mạnh.

Giả sử thế giới được biểu diễn bằng một mảng hai chiều kích thước `N × M`, với `M, N < 200`.

Quy ước:

| Giá trị | Ý nghĩa   |
| ------- | --------- |
| `0`     | Không khí |
| `1`     | Đất đá    |

Tuy nhiên, dưới tác động của lực hấp dẫn Trái Đất, các hòn đảo không còn lơ lửng mà sẽ rơi xuống mặt đất.

**Quy tắc mô phỏng:**

- Mặt đất chính là hàng cuối cùng của ma trận.
- Đất đá rơi xuống theo phương thẳng đứng.
- Đất đá có thể dừng lại khi chạm mặt đất.

### Yêu cầu

Viết chương trình C++ mô phỏng lực hút Trái Đất và in ra trạng thái cuối cùng của ma trận.

### Input

- Dòng đầu chứa hai số nguyên `N M`.
- `N` dòng tiếp theo, mỗi dòng gồm `M` số `0` hoặc `1`, mô tả trạng thái ban đầu của ma trận.

### Output

In ra `N` dòng, mỗi dòng gồm `M` số mô tả trạng thái cuối cùng của ma trận.

### Ví dụ

**Input:**

```text
4 4
0 1 0 0
1 0 1 0
0 0 0 1
0 0 0 0
```

**Output:**

```text
0 0 0 0
0 0 0 0
0 0 0 0
1 1 1 1
```

### Gợi ý kiến thức cần vận dụng

- Khai báo và sử dụng mảng hai chiều.
- Duyệt ma trận theo hàng và cột.
- Phân tích quy luật dịch chuyển của các phần tử.
- Mô phỏng trạng thái trước và sau khi chịu tác động.
- Xử lý giới hạn kích thước ma trận.

---

## Problem 04 – Vận chuyển (Van Chuyen)

- **Mã đề:** 4437
- **Đường dẫn:** [WeCode – Vận chuyển](https://khmt.uit.edu.vn/wecode25/it00x/practice/show/4437)
- **Mức độ:** Trung bình – Khó
- **Kiến thức:** Mảng một chiều, sắp xếp, thuật toán tham lam, tối ưu hóa.

### Đề bài

Một công ty logistics cần vận chuyển `n` đơn hàng từ kho trung tâm đến các điểm phân phối.

Mỗi đơn hàng thứ `i` có khối lượng `order[i]` (tấn).

Công ty hiện có `m` xe tải. Mỗi xe thứ `i` có tải trọng tối đa `truck[i]` (tấn).

Các quy tắc vận chuyển:

- Mỗi đơn hàng có thể chia nhỏ tùy ý và phân bổ lên nhiều xe.
- Mỗi xe có thể chở nhiều đơn hàng khác nhau.
- Tổng khối lượng hàng trên mỗi xe không được vượt quá tải trọng tối đa.
- Tất cả đơn hàng phải được vận chuyển đầy đủ.

Công ty muốn giảm thiểu số lượng xe tải được huy động.

**Yêu cầu:** Xác định số lượng xe tải ít nhất cần sử dụng để vận chuyển toàn bộ hàng hóa.

### Input

- Dòng đầu chứa hai số nguyên `n` và `m`.
- Dòng thứ hai chứa `n` số nguyên `order[1], order[2], ..., order[n]`.
- Dòng thứ ba chứa `m` số nguyên `truck[1], truck[2], ..., truck[m]`.

### Output

- Dòng đầu tiên in ra số nguyên `k` – số lượng xe tải được sử dụng.
- Dòng thứ hai in ra `k` số nguyên là chỉ số của các xe tải được chọn.
- Nếu có nhiều đáp án hợp lệ, có thể xuất bất kỳ đáp án nào.
- Nếu không thể vận chuyển toàn bộ đơn hàng, in ra `-1`.

### Ràng buộc

```text
1 ≤ n, m ≤ 5 × 10^3

1 ≤ order[i] ≤ 10^5

1 ≤ truck[i] ≤ 10^5
```

### Ví dụ 1

**Input:**

```text
4 7
2 4 1 9
4 3 1 2 5 7 6
```

**Output:**

```text
3
1 5 6
```

**Giải thích:**

Có 4 đơn hàng với khối lượng:

```text
[2, 4, 1, 9]
```

Chọn 3 xe tải:

| Xe tải | Tải trọng |
| ------ | --------: |
| Xe 1   |         4 |
| Xe 5   |         5 |
| Xe 6   |         7 |

Phân bổ hàng hóa:

- Đơn hàng 1 và 3 được phân bổ vào xe 5.
- Đơn hàng 2 được phân bổ vào xe 1.
- Đơn hàng 4 có khối lượng 9, được chia thành 7 và 2:
  - 7 tấn vào xe 6.
  - 2 tấn vào xe 5.

### Ví dụ 2

**Input:**

```text
4 5
2 4 2 9
1 5 4 2 3
```

**Output:**

```text
-1
```

**Giải thích:**

Không tồn tại cách lựa chọn xe tải để vận chuyển toàn bộ khối lượng hàng hóa.

### Gợi ý kiến thức cần vận dụng

- Tính tổng khối lượng đơn hàng.
- Sắp xếp tải trọng xe tải.
- Tìm số lượng xe tối thiểu.
- Xây dựng thuật toán tham lam (Greedy).
- Lưu lại chỉ số xe tải ban đầu sau khi sắp xếp.
- Phân tích độ phức tạp thuật toán.

---

# 3. Tổng hợp kiến thức theo đề

| Kiến thức            | Problem 01 | Problem 02 | Problem 03 | Problem 04 |
| -------------------- | :--------: | :--------: | :--------: | :--------: |
| Biến và kiểu dữ liệu |      ✓     |      ✓     |      ✓     |      ✓     |
| Câu lệnh điều kiện   |      ✓     |      ✓     |      ✓     |      ✓     |
| Vòng lặp             |      ✓     |      ✓     |      ✓     |      ✓     |
| Mảng một chiều       |            |            |            |      ✓     |
| Mảng hai chiều       |            |            |      ✓     |            |
| Xử lý nhiều input    |            |      ✓     |            |            |
| Toán học             |      ✓     |      ✓     |            |      ✓     |
| Mô phỏng             |            |            |      ✓     |            |
| Sắp xếp              |            |            |            |      ✓     |
| Tham lam             |            |            |            |      ✓     |

---

# 4. Tài liệu và công cụ luyện tập

| Tài nguyên           | Liên kết                                                       |
| -------------------- | -------------------------------------------------------------- |
| WeCode – Trang chủ   | [Truy cập](https://khmt.uit.edu.vn/wecode25/it00x/home)        |
| WeCode – Practice    | [Truy cập](https://khmt.uit.edu.vn/wecode25/it00x/practice)    |
| WeCode – Assignments | [Truy cập](https://khmt.uit.edu.vn/wecode25/it00x/assignments) |
| cppreference         | [Tài liệu C++](https://en.cppreference.com/w/)                 |
| GCC                  | [GNU Compiler Collection](https://gcc.gnu.org/)                |

---

# 5. Ghi chú ôn tập

- [ ] Hoàn thành Problem 01.
- [ ] Hoàn thành Problem 02.
- [ ] Hoàn thành Problem 03.
- [ ] Hoàn thành Problem 04.
- [ ] Kiểm tra các trường hợp biên (Edge Cases).
- [ ] Phân tích độ phức tạp thuật toán.
- [ ] Tự giải lại các bài mà không xem lời giải.
- [ ] Luyện thi thử trong 90 phút.

> **Mục tiêu:** Hiểu bản chất thuật toán, tự triển khai bằng C++ và đạt ACCEPT toàn bộ test case trên WeCode.

---

*Last updated: 19/12/2026*
*Source: IT001 – WeCode Judge, University of Information Technology (UIT).*
