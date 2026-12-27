# Phân tích và thiết kế: lịch khám Tâm Anh

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch khám | Chọn `1` (`str`) | Từng dòng `<vị trí>. <bác sĩ> \| <giờ> \| <bệnh nhân>`, bắt đầu từ 0 | Lịch rỗng thì không in dòng nào |
| 2. Tra lượt khám của bác sĩ | Chọn `2`, mã bác sĩ (`str`) | Các lượt của bác sĩ (giữ vị trí gốc) và `<bác sĩ>: <k> lượt khám, từ vị trí <i> đến <j>` | Chưa có lịch (giữa, đầu, cuối, rỗng): `<bác sĩ>: chưa có lượt khám (vị trí chèn <i>)`. Sai định dạng: `Lỗi: Mã bác sĩ phải có dạng BS và 3 chữ số` |
| 3. Thêm lượt khám | Chọn `3`, mã bác sĩ (`str`), giờ khám (`str`), mã bệnh nhân (`str`) | `Đã thêm <bác sĩ> lúc <giờ> ở vị trí <i>` | Sai mã bác sĩ: `Lỗi: Mã bác sĩ phải có dạng BS và 3 chữ số`. Sai giờ: `Lỗi: Giờ khám phải có dạng HH:MM từ 07:00 đến 17:00`. Sai mã bệnh nhân: `Lỗi: Mã bệnh nhân phải có dạng BN và 4 chữ số`. Trùng giờ: `Lỗi: Bác sĩ <mã> đã có lịch lúc <giờ>` |
| 4. Thoát | Chọn `4` (`str`) | `Lịch có <n> lượt khám. Tạm biệt!` | Kết thúc chương trình |
| Lựa chọn khác | Chuỗi ngoài `1`–`4` | — | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo `visits = make_visits()`.
2. Lặp vô hạn:
   - In menu chính (`show_menu()`).
   - Đọc `choice = input("Chọn chức năng (1-4): ").strip()`.
   - Nếu `choice == "1"`: gọi `show_rows(visits, 0)`.
   - Nếu `choice == "2"`: đọc mã bác sĩ, kiểm tra `check_doctor`, gọi `visits_of`, in kết quả hoặc thông báo chưa có lượt khám.
   - Nếu `choice == "3"`: đọc mã bác sĩ, giờ khám, mã bệnh nhân; gọi `add_visit`, in vị trí đã chèn.
   - Nếu `choice == "4"`: in `Lịch có <n> lượt khám. Tạm biệt!` rồi thoát vòng lặp.
   - Ngược lại: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`.
   - Mọi `ValueError` ở chức năng 2 và 3 đều được bắt và in `Lỗi: <thông báo>`, chương trình không dừng.

## 3. first_position và after_last: giải thuật, chạy tay

Cả hai hàm đều dùng tìm kiếm nhị phân nửa mở `[lo, hi)` với `lo = 0, hi = len(visits)`.

- `first_position(visits, doctor)`: tìm chỉ số đầu tiên `i` sao cho `visits[i][0] >= doctor`.
- `after_last(visits, doctor)`: tìm chỉ số đầu tiên `i` sao cho `visits[i][0] > doctor`.
- **Điểm khác nhau duy nhất**: điều kiện so sánh ở `visits[mid][0]` là `>=` (trong `first_position`) và `>` (trong `after_last`).

Dữ liệu mẫu (`n = 8`):
`0: BS101, 1: BS101, 2: BS104, 3: BS104, 4: BS104, 5: BS108, 6: BS112, 7: BS112`.

- Chạy tay `first_position(visits, "BS104")`:
  - `lo=0, hi=8 -> mid=4`, `visits[4][0]="BS104" >= "BS104"` -> `hi=4`
  - `lo=0, hi=4 -> mid=2`, `visits[2][0]="BS104" >= "BS104"` -> `hi=2`
  - `lo=0, hi=2 -> mid=1`, `visits[1][0]="BS101" < "BS104"` -> `lo=2`
  - Dừng khi `lo == hi == 2` -> trả `2`.
- Chạy tay `after_last(visits, "BS104")`:
  - `lo=0, hi=8 -> mid=4`, `visits[4][0]="BS104" <= "BS104"` -> `lo=5`
  - `lo=5, hi=8 -> mid=6`, `visits[6][0]="BS112" > "BS104"` -> `hi=6`
  - `lo=5, hi=6 -> mid=5`, `visits[5][0]="BS108" > "BS104"` -> `hi=5`
  - Dừng khi `lo == hi == 5` -> trả `5`.
  - Số lượt khám của `BS104`: `5 - 2 = 3`, từ vị trí `2` đến `4`.
- Chạy tay với `"BS105"`:
  - `first_position`: `mid=4 (BS104 < BS105) -> lo=5`; `mid=6 (BS112 >= BS105) -> hi=6`; `mid=5 (BS108 >= BS105) -> hi=5` -> trả `5`.
  - `after_last`: tương tự trả `5`.
  - Số lượt khám: `5 - 5 = 0`, vị trí chèn là `5`.

## 4. So với cách "gặp là dừng rồi đi hai phía"

- Cách cũ dừng ở một lượt bất kỳ rồi quét ngược và quét xuôi từng dòng. Khi bác sĩ có `k` lượt khám, thời gian mất `O(log n + k)` — chậm nếu `k` lớn (ví dụ bác sĩ chiếm gần hết lịch).
- Việc tự đi ngược/xuôi cũng dễ sai ở biên (sót lượt đầu ở chỉ số `0` hoặc vượt cuối ở `n - 1`).
- Cách dùng 2 lần tìm kiếm nhị phân (`first_position`, `after_last`) luôn có độ phức tạp tìm kiếm là `O(log n)`, không phụ thuộc `k`, và tránh lỗi biên nhờ bất biến nửa mở `[lo, hi)`.

## 5. Thêm lượt khám và Big-O

- Trong `add_visit`:
  1. Kiểm tra dữ liệu đầu vào (`check_doctor`, `check_time`, `check_patient`).
  2. Tìm đoạn của bác sĩ `[start, end)` bằng `first_position` và `after_last` — `O(log n)`.
  3. Tìm kiếm nhị phân theo giờ `visits[mid][1] >= visit_time` trong `[start, end)` — `O(log k) <= O(log n)`.
  4. Kiểm tra trùng giờ `lo < end and visits[lo][1] == visit_time`; nếu trùng thì báo `ValueError`.
  5. Chèn vào danh sách `visits.insert(lo, ...)` — `O(n)` do dịch phần tử phía sau.
- **Tổng hợp Big-O**:
  - `first_position`, `after_last`: `O(log n)`.
  - `visits_of`: `O(log n + k)` do tạo bản sao lát cắt `visits[start:end]`.
  - `add_visit`: `O(log n)` để tìm vị trí chèn và `O(n)` để `insert`.
