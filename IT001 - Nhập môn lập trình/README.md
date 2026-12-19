
# IT001 – THÔNG TIN THI THỰC HÀNH CUỐI KỲ

> **Môn học:** IT001 – Nhập môn Lập trình  
> **Hình thức:** Thi thực hành trên máy tính  
> **Thời gian thi:** 14–15/01/2027  
> **Thời lượng:** 90 phút  
> **Số câu:** 05 câu hỏi

---

## 1. Tổng quan kỳ thi

Môn IT001 tổ chức thi thực hành tập trung trong 02 ngày 14–15/01/2027, với tổng cộng 08 ca thi.

| Nội dung | Thông tin |
|---|---|
| Môn học | IT001 – Nhập môn Lập trình |
| Hình thức | Thi thực hành trên máy tính |
| Ngày thi | 14–15/01/2027 |
| Số ca thi | 08 |
| Số câu hỏi | 05 |
| Thời gian làm bài | 90 phút |
| Hệ thống chấm bài | WeCode (hosting riêng) |
| Kết nối Internet | Không có |

### Cơ cấu đề thi

| Mức độ | Số câu |
|---|---:|
| Dễ | 02 |
| Trung bình | 02 |
| Khó | 01 |
| **Tổng cộng** | **05** |

- Thứ tự câu hỏi được xáo trộn ngẫu nhiên.
- Điểm số của các câu hỏi bằng nhau.
- Nên ưu tiên giải quyết các câu dễ trước.

---

## 2. Quy định phòng thi

### 2.1. Vật dụng được phép mang vào

Sinh viên chỉ được mang:
- Thẻ sinh viên.
- Bút.

Không được mang các thiết bị điện tử vào phòng thi, bao gồm:
- Chuột máy tính cá nhân.
- Bàn phím cơ.
- USB.
- Máy tính bỏ túi.
- Các thiết bị điện tử khác.

### 2.2. Hệ thống thi

- Phòng thi không có Internet.
- Sinh viên chỉ được truy cập website thi.
- Website thi sử dụng hệ thống WeCode nhưng được triển khai trên hosting khác.
- Thông tin đăng nhập và hướng dẫn sử dụng sẽ được cán bộ coi thi cung cấp trước khi bắt đầu tính giờ.

### 2.3. Phần mềm và công cụ được cung cấp

Website thi có sẵn các công cụ:

| Công cụ | Chức năng |
|---|---|
| Code::Blocks | Môi trường lập trình C++ |
| MSYS2 | GCC Build Chain – biên dịch chương trình |
| cppreference Offline | Tra cứu tài liệu tham khảo C++ ngoại tuyến |
| Python 3 Windows Installer | Bộ cài đặt Python 3 |

**Lưu ý:** Cán bộ coi thi không hướng dẫn sinh viên sử dụng phần mềm và công cụ lập trình trong thời gian thi.

---

## 3. Cơ chế chấm điểm

Hệ thống sử dụng cơ chế chấm bài tự động (Automatic Judging).

| Trạng thái | Kết quả |
|---|---|
| ACCEPT toàn bộ test case | Được tính điểm |
| Không ACCEPT toàn bộ test case | Không được tính điểm |

### Các quy định cần lưu ý

1. Sinh viên được nộp bài với số lần không giới hạn.
2. Mỗi câu hỏi chỉ được tính điểm khi chương trình vượt qua toàn bộ test case.
3. Không có điểm thành phần nếu còn test case chưa được ACCEPT.
4. Không bị trừ điểm nếu thuật toán chưa tối ưu nhưng vẫn cho kết quả đúng trên toàn bộ test case.
5. Bài làm sẽ được tổ phụ trách môn hậu kiểm nhằm chống gian lận và xử lý các sự cố kỹ thuật khách quan trước khi công bố kết quả cuối cùng.

**Nguyên tắc quan trọng:**

> Không chỉ cần chương trình chạy được, mà phải đảm bảo kết quả chính xác với toàn bộ test case của đề bài.

---

## 4. Nội dung và kiến thức cần ôn tập

Dựa trên nội dung môn học và cấu trúc đề thi, các nhóm kiến thức cần ưu tiên:

| Nhóm kiến thức | Nội dung |
|---|---|
| Cơ bản | Biến, kiểu dữ liệu, nhập xuất, toán tử |
| Rẽ nhánh | `if`, `else`, `switch` |
| Vòng lặp | `for`, `while`, `do-while` |
| Hàm | Khai báo hàm, tham số, giá trị trả về |
| Mảng | Mảng một chiều, xử lý phần tử |
| Chuỗi | `string`, xử lý ký tự |
| Con trỏ | Pointer, địa chỉ, tham chiếu |
| Đệ quy | Điều kiện dừng, lời gọi đệ quy |
| Thuật toán | Số nguyên tố, UCLN, BCNN, tìm kiếm, sắp xếp |

### Các dạng bài cần đặc biệt chú ý

- Bài toán yêu cầu sử dụng đệ quy.
- Bài toán không được sử dụng vòng lặp.
- Bài toán có sử dụng template.
- Bài toán có giới hạn từ khóa.
- Bài toán có giới hạn cụ thể về giá trị đầu vào.

**Lưu ý:** Đề thi sẽ nêu rõ giới hạn của input.

---

## 5. Đề thi tham khảo

Các đề thi và bài tập tham khảo do khoa cung cấp:

| STT | Đề tham khảo | Liên kết |
|---|---|---|
| 01 | Bài tập 102 | [Xem đề](https://khmt.uit.edu.vn/wecode25/it00x/practice/show/102) |
| 02 | Bài tập 4436 | [Xem đề](https://khmt.uit.edu.vn/wecode25/it00x/practice/show/4436) |
| 03 | Bài tập 4434 | [Xem đề](https://khmt.uit.edu.vn/wecode25/it00x/practice/show/4434) |
| 04 | Bài tập 4437 | [Xem đề](https://khmt.uit.edu.vn/wecode25/it00x/practice/show/4437) |
| 05 | Assignment 2356/1985 | [Xem bài tập](https://khmt.uit.edu.vn/wecode25/it00x/assignment/2356/1985) |

---

## 6. Giải đáp các câu hỏi thường gặp (FAQ)

### Q1. Đề thi có sử dụng template và cấm đoán từ khóa không?

**Trả lời:** Có thể có. Đa số trường hợp cấm từ khóa là các bài toán về đệ quy và không được sử dụng vòng lặp.

### Q2. Đề thi có nêu rõ giới hạn input không?

**Trả lời:** Có. Đề thi sẽ nêu rõ giới hạn của input.

### Q3. Nếu giải được bài nhưng thuật toán không tối ưu thì có bị trừ điểm không?

**Trả lời:** Không. Nếu chương trình vượt qua toàn bộ test case thì được tính điểm. Không có điểm trừ vì thuật toán chưa tối ưu.

### Q4. Nếu còn một số test case khó chưa ACCEPT thì có được tính điểm một phần không?

**Trả lời:** Không. Câu hỏi phải vượt qua toàn bộ test case mới được tính điểm.

Đối với câu dễ, không có test case khó. Đối với câu khó, sinh viên phải giải quyết toàn bộ test case. Nếu còn test case chưa ACCEPT và không thể sửa lại thì được xem như chưa giải được câu đó.

### Q5. Nếu đề bài có nhiều cách hiểu hoặc cách giải khác nhau thì có được chấp nhận không?

**Trả lời:** Nếu hệ thống thông báo chương trình không đúng với test case, sinh viên phải sửa lại và nộp bài theo cách khác.

Việc hiểu sai yêu cầu đề bài, đã được hệ thống thông báo sai nhưng không sửa lại sẽ không được tính điểm.

---

## 7. Chiến thuật làm bài đề xuất

### 7.1. Phân bổ thời gian

Thời gian làm bài: **90 phút**.

| Thời gian | Nhiệm vụ |
|---|---|
| 00–05 phút | Đọc nhanh toàn bộ 05 câu hỏi |
| 05–20 phút | Giải câu dễ thứ nhất |
| 20–35 phút | Giải câu dễ thứ hai |
| 35–55 phút | Giải câu trung bình thứ nhất |
| 55–75 phút | Giải câu trung bình thứ hai |
| 75–90 phút | Xử lý câu khó và kiểm tra bài |

Đây là kế hoạch tham khảo, có thể điều chỉnh tùy độ khó thực tế.

### 7.2. Nguyên tắc làm bài

1. Đọc kỹ yêu cầu đề bài trước khi lập trình.
2. Xác định input, output và giới hạn dữ liệu.
3. Ưu tiên câu dễ trước.
4. Kiểm tra kết quả sau mỗi lần nộp.
5. Nếu chưa ACCEPT, phân tích nguyên nhân và sửa lại.
6. Không dành quá nhiều thời gian cho một câu hỏi.
7. Tận dụng số lần nộp bài không giới hạn.

---

## 8. Checklist kiểm thử chương trình

Trước khi nộp bài, cần kiểm tra:

- [ ] Input nhỏ nhất.
- [ ] Input lớn nhất theo giới hạn đề bài.
- [ ] Trường hợp giá trị bằng 0.
- [ ] Trường hợp số âm nếu đề cho phép.
- [ ] Các trường hợp đặc biệt (Edge Cases).
- [ ] Kiểu dữ liệu có đủ khả năng lưu kết quả.
- [ ] Không xảy ra chia cho 0.
- [ ] Không truy cập ngoài phạm vi mảng.
- [ ] Output đúng định dạng yêu cầu.
- [ ] Không sử dụng từ khóa bị cấm.
- [ ] Chương trình vượt qua toàn bộ test case.

---

## 9. Kế hoạch ôn tập đề xuất

Thời gian chuẩn bị: **19/12/2026 – 13/01/2027**.

### Giai đoạn 1: Củng cố nền tảng (19–24/12)

- Kiểu dữ liệu và biến.
- Toán tử.
- Câu lệnh điều kiện.
- Vòng lặp.
- Hàm.

### Giai đoạn 2: Cấu trúc dữ liệu và thuật toán (25–31/12)

- Mảng một chiều.
- Chuỗi.
- Con trỏ.
- Đệ quy.
- Các thuật toán cơ bản.

### Giai đoạn 3: Luyện đề (01–08/01)

- Giải đề tham khảo.
- Luyện đọc hiểu yêu cầu.
- Xử lý các trường hợp biên.
- Thực hành nộp bài trên WeCode.
- Rèn luyện khả năng sửa lỗi và đạt ACCEPT.

### Giai đoạn 4: Mô phỏng thi (09–13/01)

- Mỗi lần thi thử 90 phút.
- Mỗi đề gồm 05 câu hỏi.
- Không sử dụng Internet.
- Làm quen với Code::Blocks.
- Tự đánh giá tốc độ và độ chính xác.

---

## 10. Nhận định và kinh nghiệm cần ghi nhớ

Kỳ thi IT001 không chỉ đánh giá khả năng viết chương trình mà còn kiểm tra:

1. Khả năng đọc hiểu và phân tích đề bài.
2. Khả năng thiết kế thuật toán.
3. Khả năng triển khai chương trình bằng C++.
4. Khả năng kiểm thử và xử lý lỗi.
5. Khả năng quản lý thời gian khi giải quyết nhiều bài toán.

### Nguyên tắc cốt lõi

> Viết đúng yêu cầu quan trọng hơn viết code phức tạp.  
> Hoàn thành câu dễ quan trọng hơn cố chấp với câu khó.  
> ACCEPT toàn bộ test case là mục tiêu cuối cùng.

---

## 11. Nguồn thông tin

- **Nguồn:** Thông báo của giảng viên môn IT001 trên hệ thống Courses.
- **Môn học:** IT001 – Nhập môn Lập trình.
- **Ngày cập nhật thông báo:** 18/12/2026.
- **Đơn vị tổ chức:** Khoa phụ trách môn học – UIT.

**Lưu ý:** Nội dung về chiến thuật làm bài, phân bổ thời gian, checklist và kế hoạch ôn tập là phần tổng hợp, đề xuất phục vụ học tập; không phải quy định chính thức của khoa.
