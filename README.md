
# Mảng hai chiều MxN – Nhập và xuất các phần tử bằng vòng lặp Do-While

## Thông tin bài tập
- **Trường:** UIT – Đại học Công nghệ Thông tin.
- **Học kỳ:** HK1.
- **Môn học:** Nhập môn lập trình.
- **Ngày thực hành:** 09/12/2026.
- **Ngôn ngữ:** C.

## Yêu cầu bài toán
- Nhập số dòng m và số cột n.
- Nhập giá trị các phần tử trong mảng hai chiều MxN.
- Xuất toàn bộ các phần tử dưới dạng ma trận.
- Sử dụng vòng lặp `do...while` để nhập mảng.
- Sử dụng vòng lặp `while` để xuất mảng.

## Kiến thức áp dụng
- Mảng hai chiều (Two-dimensional Array).
- Vòng lặp `do...while` lồng nhau (Nested Loop).
- Vòng lặp `while` lồng nhau.
- Hàm nhập dữ liệu `scanf()`.
- Hàm xuất dữ liệu `printf()`.
- Truy cập phần tử thông qua chỉ số `a[i][j]`.
- Phép tăng biến đếm `i++`, `j++`.
- Định dạng xuất dữ liệu bằng `%5d`.

## Thuật toán
1. Nhập số dòng m và số cột n.
2. Khởi tạo biến đếm i = 0.
3. Sử dụng hai vòng lặp `do...while` lồng nhau để nhập mảng.
4. Khởi tạo lại biến đếm i = 0.
5. Sử dụng hai vòng lặp `while` lồng nhau để xuất mảng.
6. Xuống dòng sau khi xuất hết các phần tử trên mỗi dòng.
7. Kết thúc chương trình.

## Độ phức tạp thuật toán
- Thời gian nhập mảng: O(m × n).
- Thời gian xuất mảng: O(m × n).
- Tổng độ phức tạp thời gian: O(m × n).

## Lưu ý và cải tiến

Cần khởi tạo lại biến `j = 0` bên trong vòng lặp
`do...while` ngoài để đảm bảo duyệt đầy đủ các cột
trên mỗi dòng.

```c
i = 0;
do
{
    j = 0; // Khoi tao lai chi so cot

    do
    {
        printf("a[%d][%d]: ", i, j);
        scanf("%d", &a[i][j]);
        j++;
    }
    while (j < n);

    i++;
}
while (i < m);
```

Vòng lặp `do...while` thực hiện thân vòng lặp ít nhất
một lần trước khi kiểm tra điều kiện.

Do đó, cần kiểm tra kích thước mảng trước khi thực hiện
vòng lặp để đảm bảo dữ liệu đầu vào hợp lệ.

Do mảng được khai báo với kích thước `a[10][20]`,
cần đảm bảo:

- 1 <= m <= 10.
- 1 <= n <= 20.

Cần sử dụng `i++` và `j++` để cập nhật biến đếm,
tránh xảy ra vòng lặp vô hạn (Infinite Loop).

Sử dụng `%5d` để căn chỉnh các phần tử trong ma trận
đều nhau và dễ quan sát hơn.
