
# Phân tích và thiết kế: sổ tài xế

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `is_valid_code` | `code`: chuỗi đã chuẩn hóa (`str`) | `True` nếu mã có dạng TX và 4 hoặc 5 chữ số | `False` nếu mã rỗng, sai tiền tố, sai độ dài hoặc chứa ký tự không phải chữ số |
| `register` | `code`: `str`, `name`: `str` | Chuỗi thông báo đăng ký thành công; trạng thái ban đầu là Nghỉ | Mã sai: `Mã không hợp lệ`; mã trùng: `Mã đã tồn tại`; tên cũ được giữ nguyên |
| `set_status` | `code`: `str`, `status`: `str` | Chuỗi `MÃ: trạng thái` | Trạng thái sai: báo trạng thái không hợp lệ trước; mã không tồn tại: báo không có tài xế; lệnh bị từ chối không đổi bộ đếm |
| `lookup` | `code`: `str` | Chuỗi `mã | tên | trạng thái` | Không tìm thấy: `Không có tài xế MÃ` |
| `count_available` | Không có | Số nguyên là số tài xế đang Sẵn sàng | Không có bẫy; luôn trả về bộ đếm hiện tại trong O(1) |

Mã được chuẩn hóa bằng cách bỏ khoảng trắng hai đầu và chuyển thành chữ in hoa trước khi kiểm tra hoặc tra cứu.

## 2. Chạy tay set_status của kịch bản

Ban đầu:
- TX1001: Nghỉ
- TX1002: Nghỉ
- Bộ đếm: 0

| Lệnh | Trạng thái TX1001 | Trạng thái TX1002 | Bộ đếm |
|---|---|---|---:|
| TX1001 -> Sẵn sàng | Sẵn sàng | Nghỉ | 1 |
| TX1002 -> Sẵn sàng | Sẵn sàng | Sẵn sàng | 2 |
| TX1002 -> Đang chở khách | Sẵn sàng | Đang chở khách | 1 |
| TX1001 -> Sẵn sàng | Sẵn sàng | Đang chở khách | 1 |
| TX9999 -> Nghỉ | Sẵn sàng | Đang chở khách | 1 |
| TX1001 -> Bay | Sẵn sàng | Đang chở khách | 1 |

Giải thích:
- Lệnh 4 không tăng bộ đếm vì TX1001 đã Sẵn sàng.
- Lệnh 5 không tìm thấy TX9999 nên không thay đổi dữ liệu.
- Lệnh 6 từ chối trạng thái Bay trước khi tra cứu tài xế nên bộ đếm không đổi.

## 3. Giá trị lưu trong HashTable

Mỗi khóa là mã tài xế đã chuẩn hóa.

Mỗi giá trị là một list gồm:
`[tên tài xế, trạng thái]`

Ví dụ sau khi đăng ký TX1001 và TX1002:

| Khóa | Giá trị |
|---|---|
| TX1001 | ["Nguyễn Văn An", "Nghỉ"] |
| TX1002 | ["Trần Thị Bình", "Nghỉ"] |

Minh họa một ô của bảng:

```text
Bucket
  |
  +-- ["TX1001", ["Nguyễn Văn An", "Nghỉ"]]
  |
  +-- ["TX1002", ["Trần Thị Bình", "Nghỉ"]]
```

Khi đổi trạng thái, chương trình sửa `driver[1]` trực tiếp. Không cần gọi `put()` lại.

## 4. Vì sao count_available là O(1)

Sử dụng thuộc tính `_available_count` để lưu sẵn số tài xế đang Sẵn sàng.

Khi đổi trạng thái:
- Trạng thái cũ là Sẵn sàng và trạng thái mới khác: giảm 1.
- Trạng thái mới là Sẵn sàng và trạng thái cũ khác: tăng 1.
- Hai trạng thái giống nhau: không thay đổi bộ đếm.

`count_available()` chỉ trả về `_available_count`, không duyệt HashTable.

Nếu duyệt 100.000 tài xế trong mỗi lần gọi:
- 1 lần gọi cần tối đa khoảng 100.000 phép kiểm tra.
- 100.000 lần gọi cần khoảng 10.000.000.000 phép kiểm tra.

Dùng bộ đếm giúp mỗi lần gọi chỉ cần một thao tác đọc thuộc tính.

## 5. Kiểm tra mã đã tồn tại

Trong `register`, thực hiện:

1. Chuẩn hóa mã bằng `normalize(code)`.
2. Kiểm tra định dạng bằng `is_valid_code(code)`.
3. Dùng `self._table.get(code)` để kiểm tra mã đã tồn tại.
4. Nếu chưa có thì dùng `put()` để đăng ký.

HashTable dùng hàm băm và chaining nên tra cứu trung bình O(1), giả sử phân bố khóa tốt.

Phải chuẩn hóa trước khi kiểm tra vì:
- " tx1002 " thành "TX1002".
- "Tx1002" thành "TX1002".
- "TX1002" vẫn là "TX1002".

Như vậy, cùng một tài xế luôn có cùng khóa, tránh đăng ký trùng.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Đăng ký " tx1002 " rồi đăng ký "TX1002" | Lần đầu thành công; lần hai báo mã đã tồn tại; tên cũ giữ nguyên | Chưa chạy |
| Đăng ký "TX12A4", "TX123", "AB1234", chuỗi rỗng | Tất cả báo mã không hợp lệ | Chưa chạy |
| Đăng ký TX1001, đặt Sẵn sàng hai lần | Bộ đếm vẫn bằng 1 | Chưa chạy |
| Đặt TX1001 từ Sẵn sàng sang Nghỉ | Bộ đếm giảm 1 | Chưa chạy |
| Đặt TX9999 sang Nghỉ hoặc TX1001 sang Bay | Báo lỗi tương ứng; bộ đếm không đổi | Chưa chạy |
| Đăng ký 100.000 tài xế, đổi trạng thái một nửa, gọi count_available 100.000 lần | Bộ đếm bằng 50.000; thời gian mục tiêu dưới 3 giây | Chưa chạy |

Ghi chú: Cột kết quả chạy thật cần được cập nhật sau khi chạy chương trình và bộ kiểm thử trên máy.

## 7. Độ phức tạp

Gọi n là số tài xế, L là độ dài mã tài xế.

| Hàm | Thời gian trung bình | Bộ nhớ phụ | Giải thích |
|---|---|---|---|
| `normalize` | O(L) | O(L) | Tạo chuỗi mới đã chuẩn hóa |
| `is_valid_code` | O(L) | O(1) | Kiểm tra độ dài, tiền tố và từng chữ số |
| `register` | O(L) trung bình | O(1) | Chuẩn hóa, kiểm tra mã và thêm vào HashTable |
| `set_status` | O(L) trung bình | O(1) | Tra cứu tài xế rồi sửa trực tiếp trạng thái |
| `lookup` | O(L) trung bình | O(L) | Tra cứu và tạo chuỗi kết quả |
| `count_available` | O(1) | O(1) | Đọc trực tiếp bộ đếm |
| `HashTable.get` | O(1) trung bình, O(n) xấu nhất | O(1) | Tra cứu trong bucket |
| `HashTable.put` | O(1) trung bình, O(n) khi resize hoặc va chạm nhiều | O(n) khi resize | Thêm khóa và có thể mở rộng bảng |

Bộ nhớ lưu trữ chính của HashTable là O(n). Bộ đếm `_available_count` chỉ sử dụng O(1) bộ nhớ phụ.

Lưu ý: độ phức tạp O(1) của HashTable là trung bình, không đảm bảo trong trường hợp tất cả khóa va chạm.
