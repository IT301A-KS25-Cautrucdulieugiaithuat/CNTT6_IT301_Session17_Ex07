# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại

Dữ liệu ban đầu (ghi dạng (giá, mã) cho gọn):
[(250, FT101), (290, FT108), (310, FT102), (250, FT103), (275, FT110), (290, FT105)]

**Cây chia (mid = len(a) // 2):**
```text
[(250, FT101), (290, FT108), (310, FT102), (250, FT103), (275, FT110), (290, FT105)]
├── [(250, FT101), (290, FT108), (310, FT102)]
│   ├── [(250, FT101)]
│   └── [(290, FT108), (310, FT102)]
│       ├── [(290, FT108)]
│       └── [(310, FT102)]
└── [(250, FT103), (275, FT110), (290, FT105)]
    ├── [(250, FT103)]
    └── [(275, FT110), (290, FT105)]
        ├── [(275, FT110)]
        └── [(290, FT105)]
```

**Các lần trộn và kết quả với mã hiện tại (dùng dấu <):**
1. Trộn [(290, FT108)] và [(310, FT102)]:
   - 290 < 310 đúng → lấy FT108, sau đó nối FT102.
   - Kết quả: [(290, FT108), (310, FT102)].
2. Trộn [(250, FT101)] và [(290, FT108), (310, FT102)]:
   - 250 < 290 đúng → lấy FT101, sau đó nối phần còn lại.
   - Kết quả: [(250, FT101), (290, FT108), (310, FT102)].
3. Trộn [(275, FT110)] và [(290, FT105)]:
   - 275 < 290 đúng → lấy FT110, sau đó nối FT105.
   - Kết quả: [(275, FT110), (290, FT105)].
4. Trộn [(250, FT103)] và [(275, FT110), (290, FT105)]:
   - 250 < 275 đúng → lấy FT103, sau đó nối phần còn lại.
   - Kết quả: [(250, FT103), (275, FT110), (290, FT105)].
5. Trộn cuối cùng giữa left = [(250, FT101), (290, FT108), (310, FT102)] và right = [(250, FT103), (275, FT110), (290, FT105)]:
   - 250 < 250 **sai** → lấy FT103 (bên phải) trước.
   - 250 < 275 đúng → lấy FT101.
   - 290 < 275 sai → lấy FT110.
   - 290 < 290 **sai** → lấy FT105 (bên phải) trước.
   - Nối phần còn lại của left: FT108, FT102.
   - **Kết quả cuối cùng của mã hiện tại:** [(250, FT103), (250, FT101), (275, FT110), (290, FT105), (290, FT108), (310, FT102)].

## 2. Lần trộn đưa FT103 lên trước

- Lỗi xảy ra ở **lần trộn cuối cùng** (lần trộn số 5) giữa hai nửa độ dài 3.
- Phép so sánh quyết định điều đó là key(left[i]) < key(right[j]) với i = 0, j = 0, tức 250 < 250. Vì kết quả là False, chương trình rơi vào nhánh else và đưa FT103 (ở right) vào result trước FT101 (ở left).

## 3. Tính ổn định và dấu so sánh

- **Phát biểu tính ổn định:** Một thuật toán sắp xếp là ổn định nếu hai phần tử có khóa so sánh bằng nhau luôn giữ nguyên thứ tự tương đối như trong danh sách ban đầu sau khi sắp xếp.
- **Vị trí cần đảm bảo trong vòng trộn:** Ở bước so sánh hai phần tử đầu của nửa trái và nửa phải (left[i] và right[j]), vì mọi phần tử trong left đều đứng trước right trong danh sách gốc, nên khi khóa bằng nhau thuật toán bắt buộc phải ưu tiên lấy phần tử ở left.
- **Vì sao dấu < làm mất tính ổn định:** Dấu < chỉ lấy left[i] khi nó *thực sự nhỏ hơn* right[j]. Khi key(left[i]) == key(right[j]), điều kiện sai và chương trình chuyển sang nhánh else, lấy right[j] trước, làm đảo thứ tự ban đầu.

## 4. Vì sao lỗi không lộ khi giá khác nhau

Khi mọi chuyến xe đều có giá khác nhau, trường hợp key(left[i]) == key(right[j]) không bao giờ xảy ra. Do đó, điều kiện < và <= luôn cho cùng một kết quả ở mọi lần so sánh, khiến lỗi mất tính ổn định bị che khuất.

## 5. Lát cắt với k âm và cách sửa

- Với k = -1, biểu thức ranked[:-1] trả về **mọi phần tử trừ phần tử cuối cùng** (trong dữ liệu mẫu có 6 chuyến nên trả về 5 chuyến đầu).
- Với k = 0, biểu thức ranked[:0] trả về list rỗng [].
- **Cách sửa:** Thêm kiểm tra điều kiện biên ngay đầu hàm cheapest(trips, k):
  python
  if k <= 0:
      return []
  

## 6. Dùng sorted thay thế

**Có**, kết quả vẫn giữ quy định cùng giá thì chuyến sớm đứng trước. Vì hàm sorted() tích hợp sẵn của Python sử dụng thuật toán **Timsort**, vốn là một thuật toán sắp xếp **ổn định** (stable).

## 7. Độ phức tạp và ý tưởng khi k nhỏ

- **Độ phức tạp của cheapest(trips, k) theo n = len(trips):**
  - Thời gian: $O(n \log n)$ (do luôn phải sắp xếp toàn bộ n chuyến bằng merge_sort_by).
  - Bộ nhớ phụ: $O(n)$ (do tạo các lát cắt, mảng trộn result và danh sách ranked).
- **Ý tưởng khi k rất nhỏ (ví dụ k = 3) và n lớn:**
  - Có thể dùng **heap (hàng đợi ưu tiên) kích thước k** (max-heap theo khóa (giá, chỉ số ban đầu)) để duy trì k chuyến tốt nhất khi duyệt qua danh sách một lần, giảm thời gian xuống $O(n \log k)$ và bộ nhớ phụ xuống $O(k)$.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| cheapest(TRIPS, 0) (k = 0) | [] | [] |
| cheapest(TRIPS, 10) (k lớn hơn số chuyến) | ['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102'] (6 chuyến) | ['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102'] (6 chuyến) |
| cheapest([], 3) (list rỗng) | [] | [] |
| cheapest([("06:00", 200, "A"), ("08:00", 200, "B"), ("10:00", 200, "C")], 3) (3 chuyến cùng giá) | ['A', 'B', 'C'] | ['A', 'B', 'C'] |