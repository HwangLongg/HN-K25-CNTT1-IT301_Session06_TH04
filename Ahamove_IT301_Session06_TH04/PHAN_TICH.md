# PHÂN TÍCH BÀI 4 - AHAMOVE: SẮP XẾP LỘ TRÌNH

## 1. Dữ liệu và mục tiêu

- Lộ trình là `list` tên các điểm dừng; vị trí hiển thị bắt đầu từ 1, chỉ số Python bắt đầu từ 0.
- Dữ liệu ban đầu gồm: Kho Quận 1, Chợ Bến Thành, Nhà thờ Đức Bà, Landmark 81, Thảo Điền.
- Chèn, xóa phải tự dịch phần tử bằng vòng lặp; đảo, xoay sửa trực tiếp trên list. Không dùng các hàm làm sẵn để thay cho thuật toán.
- Khi nhập sai, chương trình chỉ thông báo lỗi, không thay đổi lộ trình và tiếp tục hiện menu.

## 2. Input và output của từng chức năng

| Chức năng | Input | Output bình thường | Trường hợp lỗi / biên |
|---|---|---|---|
| 1. Xem | Không nhập thêm | `1. Kho Quận 1 -> 2. Chợ Bến Thành -> ...` | Nếu rỗng: `Lộ trình trống.` |
| 2. Chèn | Vị trí `pos` (1 đến n+1), tên điểm | `Đã chèn vào vị trí <i> (dịch <k> điểm).` | Số không hợp lệ: `Lỗi: Vị trí phải là số nguyên`; ngoài phạm vi: `Lỗi: Vị trí phải từ 1 đến <n+1>`; tên rỗng hoặc dài hơn 40 ký tự: `Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự` |
| 3. Xóa | Vị trí `pos` (1 đến n) | `Đã xóa <tên> (dịch <k> điểm).` | Số không hợp lệ: lỗi số nguyên; ngoài phạm vi (kể cả list rỗng): `Lỗi: Vị trí phải từ 1 đến <n>` |
| 4. Sắp lại | Menu phụ: 1 (đảo), 2 (xoay từ k) | `Đã đảo ngược (<k> lần đổi chỗ).` hoặc `Đã xoay (<k> lần đổi chỗ).` | Menu phụ sai: `Lựa chọn không hợp lệ.`; k sai kiểu hoặc ngoài 1..n: thông báo lỗi vị trí tương ứng |
| 5. Thoát | Chọn 5 | `Chúc tài xế giao hàng thuận lợi!` | Không có |
| Menu chính | Chọn 1..5 | Thực hiện chức năng | Sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

Lưu ý: chương trình cho phép xóa điểm cuối (dịch 0 điểm), chèn vào cuối (dịch 0 điểm); bắt đầu từ điểm 1 giữ nguyên lộ trình, xoay từ điểm cuối chuyển điểm cuối lên đầu.

## 3. Luồng chương trình (mã giả)

```text
route = make_route()
lặp vô hạn:
    in menu và đọc lựa chọn
    nếu 1: in từng vị trí và tên điểm
    nếu 2: đọc pos, tên
        kiểm tra pos, tên trước khi thay đổi route
        thêm ô trống cuối và dịch từ phải sang trái
        ghi tên mới vào vị trí pos
        in số điểm đã dịch
    nếu 3: đọc pos, kiểm tra hợp lệ
        lưu tên điểm bị xóa
        dịch phần phía sau sang trái, bỏ ô cuối
        in tên và số điểm đã dịch
    nếu 4: đọc menu phụ
        nếu đảo: đổi chỗ hai đầu, dần vào giữa
        nếu xoay: đảo đoạn trước k, đảo đoạn từ k đến cuối,
                    đảo cả lộ trình; cộng số lần đổi chỗ
    nếu 5: in lời tạm biệt rồi dừng
    nếu lựa chọn sai: in thông báo
    nếu nhập sai dữ liệu: bắt ValueError và in lỗi; tiếp tục vòng lặp
```

## 4. Số điểm phải dịch và độ phức tạp

Giả sử trước thao tác có **n** điểm và chọn vị trí theo số thứ tự bắt đầu từ 1.

| Vị trí | Chèn: số điểm dịch | Xóa: số điểm dịch |
|---|---:|---:|
| Đầu (pos = 1) | n | n - 1 |
| Giữa (pos = k) | n - k + 1 | n - k |
| Cuối | 0 nếu chèn tại n+1 | 0 nếu xóa tại n |

- `insert_stop`: thời gian **O(n)** trong tình huống xấu nhất, **O(1)** khi chèn cuối; bộ nhớ phụ O(1) ngoài ô mới được thêm vào list.
- `remove_stop`: thời gian **O(n)** trong tình huống xấu nhất, **O(1)** khi xóa cuối; bộ nhớ phụ O(1).
- `reverse_range` và `reverse_route`: thời gian **O(n)**, bộ nhớ phụ **O(1)**.
- `rotate_route`: ba lượt đảo đoạn, mỗi lượt đi qua một phần lộ trình nên tổng thời gian **O(n)**; bộ nhớ phụ **O(1)**.
- Xem lộ trình cần O(n) thời gian để in n điểm. `join` trong phần giao diện tạm tạo chuỗi kết quả, không ảnh hưởng yêu cầu xoay tại chỗ của hàm nghiệp vụ.

## 5. Chạy tay rotate_route với k = 3

Gọi ngắn năm điểm mẫu là A, B, C, D, E, trong đó:

- A = Kho Quận 1
- B = Chợ Bến Thành
- C = Nhà thờ Đức Bà
- D = Landmark 81
- E = Thảo Điền

| Bước | Danh sách | Số lần đổi chỗ |
|---|---|---:|
| Ban đầu | A, B, C, D, E | 0 |
| Đảo đoạn đầu (A, B) | B, A, C, D, E | 1 |
| Đảo đoạn sau (C, D, E) | B, A, E, D, C | 1 |
| Đảo toàn bộ | C, D, E, A, B | 2 |
| **Tổng** | **C, D, E, A, B** | **4** |

Giải thích: Viết lộ trình thành hai nhóm `X = A,B` và `Y = C,D,E`. Đảo mỗi nhóm được `X_ngược, Y_ngược`. Đảo ngược toàn bộ chuỗi này sẽ trở thành `Y, X`: nhóm từ k đến cuối đi trước, nhóm cũ đầu chuyển xuống cuối; trật tự trong từng nhóm vẫn đúng.

Với n điểm, bắt đầu từ k > 1, số lần đổi chỗ là:

`floor((k - 1) / 2) + floor((n - k + 1) / 2) + floor(n / 2)`.

Khi k = 1, chương trình không cần đổi chỗ nên trả 0. Ví dụ xoay 200.000 điểm với k = 100001: 50.000 + 50.000 + 100.000 = **200.000 lần**.

Cách cắt lát như `route[k-1:] + route[:k-1]` tạo thêm list chứa các điểm, cần **O(n)** bộ nhớ phụ. Cách ba lần đảo chỉ dùng vài biến chỉ số và biến tạm khi đổi chỗ, nên bộ nhớ phụ **O(1)**, phù hợp với lộ trình lớn.

## 6. Kiểm tra

Chạy lệnh `python3 kiem_tra.py` trong thư mục bài. Bộ kiểm tra gốc gồm 6 mục: chèn, xóa, đảo, xoay, xoay 200.000 phần tử trong 2 giây, và CLI với dữ liệu sai. Kết quả thử trong môi trường thực hiện bài: **6/6 mục đạt**.
