# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem lịch sử | List hóa đơn | Hóa đơn, điểm, hạng | Chưa có hóa đơn nào. |
| Thêm hóa đơn | Số tiền (chuỗi nhập) | Hóa đơn mới, điểm mới | Số tiền không hợp lệ |
| Đếm hóa đơn | Ngưỡng (số nguyên dương) | Số lượng hóa đơn | Ngưỡng không hợp lệ |
| Tìm lớn nhất | List hóa đơn | Hóa đơn lớn nhất | Chưa có hóa đơn nào. |
| Thoát | Lựa chọn 5 | Lời chào | Không có |

## 2. Luồng chương trình

Khởi tạo lịch sử mẫu → Hiển thị menu → Nhập lựa chọn → Xử lý chức năng → Quay lại menu. Nếu chọn 5 thì in lời chào và kết thúc.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| total_points | List rỗng trả 0 | Cộng điểm hóa đơn đầu với điểm phần còn lại | List ngắn dần |
| count_big | List rỗng trả 0 | Kiểm tra hóa đơn đầu, đếm phần còn lại | List ngắn dần |
| largest | List rỗng trả None; một phần tử trả phần tử đó | So sánh hóa đơn đầu với lớn nhất phần còn lại | List ngắn dần |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):

```text
total_points([45000, 120000, 59000])
= 4 + total_points([120000, 59000])
= 4 + 12 + total_points([59000])
= 4 + 12 + 5 + total_points([])
= 4 + 12 + 5 + 0
= 21
```

## 4. Hội viên có 5.000 hóa đơn

Python thường giới hạn độ sâu đệ quy khoảng 1.000, nên có thể gặp RecursionError. Việc cắt list bằng bills[1:] nhiều lần còn làm tăng bộ nhớ sử dụng.
