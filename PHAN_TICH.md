# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. largest([]) và cơ sở đúng
- Nguyên nhân: Mã cũ chỉ có điều kiện dừng len(transactions) == 1, khi truyền list rỗng, điều kiện này sai, nên hàm chạy tiếp và truy cập transactions[0]. List rỗng không có chỉ số 0, vì vậy Python phát sinh IndexError
- Cách sửa: 
if not transactions:
    return None
if len(transactions) == 1:
    return transactions[0]
## 2. Cây lời gọi
- trường hợp 1: danh sách tăng dần
largest([1, 2, 3])
├── largest([2, 3])
│   ├── largest([3]) -> 3
│   └── largest([3]) -> 3
└── largest([2, 3])
    ├── largest([3]) -> 3
    └── largest([3]) -> 3

Tổng cộng 7 lời gọi

- trường hợp 2: danh sách giảm dần
largest([3, 2, 1])
└── largest([2, 1])             
    └── largest([1]) -> 1
Tổng cộng 3 lời gọi

| List | Số lời gọi |
|---|---|
| [1, 2, 3] | 7|
| [3, 2, 1] | 3|

## 3. Số lời gọi đo được với list tăng dần

| Độ dài | Số lời gọi |
|---|---|
| 10 |1023 |
| 15 |32767 |
| 20 |1048575 |

Vì sao list giảm dần nhanh:
Ở mỗi tầng đệ quy của list giảm dần, điều kiện transactions[0] > largest(transactions[1:]) luôn Đúng, nên hàm return transactions[0] ngay và bỏ qua lời gọi đệ quy thứ hai ở cuối hàm. Cây lời gọi chỉ đi thẳng 1 nhánh với đúng n lời gọi, thay vì nhân đôi số lời gọi thành 2^n - 1 như list tăng dần

## 4. Phần ghép mới; số lời gọi; Big-O
- sửa phần ghép: 
rest_max = largest(transactions[1:])
if transactions[0] > rest_max:
    return transactions[0]
return rest_max
- Số lời gọi sau khi sửa: List dài n (n >= 1) cần đúng n lời gọi
- Big-O thời gian: O(n) nếu chỉ tính số lời gọi hàm, hoặc O(n^2) nếu tính cả chi phí sao chép lát cắt transactions[1:] ở mỗi tầng
## 5. Chi phí sao chép lát cắt
Ở mỗi tầng, lát cắt bỏ phần tử đầu và tạo list mới:
- từ list dài n: sao chép n - 1 phần tử
- tầng tiếp theo: sao chép n - 2 phần tử
- Tiếp tục đến khi sao chép 1 phần tử

Tổng số phần tử được sao chép:
(n - 1) + (n - 2) + ... + 1 = n(n - 1) / 2
Ví dụ:
-n = 30: 435 phần tử được sao chép
-n = 500: 124750 phần tử được sao chép

Với vài trăm giao dịch, lượng sao chép này vẫn tương đối nhỏ và độ sâu đệ quy cũng chỉ vài trăm tầng, nên phù hợp yêu cầu bài tập
## 6. Bộ dữ liệu thử
| Trường hợp | Đầu vào | Kết quả mong đợi |
|---|---|---:|
| List rỗng |[] |None |
| Một phần tử |[75000]| 75000 |
| List tăng dần |[10000, 20000, 30000] |30000 |
| Có hai giao dịch cùng lớn nhất |[50000, 90000, 90000, 20000] |90000 |
