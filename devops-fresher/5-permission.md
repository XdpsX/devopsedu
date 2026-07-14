# Linux Permissions

## 1. Tạo user mới (`useradd` vs `adduser`)

> Cần sử dụng quyền `root` hoặc `sudo`.

```bash
sudo -i

useradd dnc1
adduser dnc2
```

### Khác nhau

- `useradd`
  - Là lệnh mức thấp (low-level).
  - Chỉ tạo user.
  - Không tạo password và không hỏi thêm thông tin (trừ khi dùng thêm option).
  - Thường dùng trong script hoặc automation.

- `adduser`
  - Là lệnh thân thiện hơn (interactive).
  - Tự tạo Home Directory.
  - Yêu cầu nhập password.
  - Có thể nhập thêm thông tin như Full Name, Phone,...
  - Phù hợp khi tạo user thủ công.

---

## 2. Chuyển sang user khác

```bash
su dnc1

# Thoát khỏi user hiện tại
exit

su dnc2
```

### Quan sát

- `dnc1` được tạo bằng `useradd` nên thường:
  - Chưa có password.
  - Có thể chưa có Home Directory.
  - Không thể đăng nhập SSH ngay.

- `dnc2` được tạo bằng `adduser` nên có thể đăng nhập bình thường.

Ví dụ SSH:

```bash
ssh dnc2@192.168.1.110
```

---

## 3. Xem thông tin user

```bash
cat /etc/passwd
```

Hoặc

```bash
vi /etc/passwd
```

Mỗi dòng tương ứng với một user trong hệ thống.

---

## 4. Xóa user

```bash
deluser dnc1
```

Nếu muốn xóa luôn Home Directory:

```bash
deluser --remove-home dnc1
```

---

# 5. Tạo group

```bash
groupadd devops1
groupadd devops2
```

---

# 6. Xóa group

```bash
delgroup devops1
```

---

# 7. Thêm user vào group

```bash
usermod -aG devops2 dnc2
```

Giải thích:

- `-G`: thêm Secondary Group.
- `-a`: append (giữ nguyên các group cũ).

> Nếu dùng:

```bash
usermod -G devops2 dnc2
```

thì toàn bộ Secondary Group cũ sẽ bị ghi đè.

---

# 8. Kiểm tra các group của user

```bash
groups dnc2
```

Hoặc

```bash
id dnc2
```

---

# 9. Xóa user khỏi group

```bash
deluser dnc2 devops2
```

---

# 10. Linux Permissions

Linux quản lý quyền theo hai khái niệm:

- **Ownership (Quyền sở hữu)**
- **Permissions (Quyền truy cập)**

---

# 10.1 Ownership (Quyền sở hữu)

Tạo thư mục và file:

```bash
mkdir datas

touch datas/data1.txt

ls -l
ls -l datas/
```

Ví dụ kết quả:

```text
drwxr-xr-x  root  root     datas
-rw-r--r-- root  root     data1.txt
```

Trong đó:

- Cột 3: User sở hữu (Owner)
- Cột 4: Group sở hữu (Owner Group)

## Thay đổi Owner

Đổi Owner của thư mục:

```bash
chown root:devops2 datas/
```

Kiểm tra:

```bash
ls -l
ls -l datas/
```

Chỉ thư mục `datas` được đổi Owner, các file bên trong vẫn giữ nguyên.

Đổi Owner đệ quy:

```bash
chown -R root:devops2 datas/
```

Kiểm tra:

```bash
ls -l
ls -l datas/
```

Lúc này toàn bộ thư mục và file con đều được đổi Owner.

---

# 10.2 Permissions (Quyền truy cập)

Linux có 3 loại quyền:

| Quyền   | Ký hiệu | Ý nghĩa                        |
| ------- | ------- | ------------------------------ |
| Read    | r       | Đọc                            |
| Write   | w       | Ghi                            |
| Execute | x       | Thực thi hoặc truy cập thư mục |

Kiểm tra quyền:

```bash
ls -l
```

Ví dụ:

```text
drwxr-x---
```

Giải thích:

```
d rwx r-x ---
│ │   │   │
│ │   │   └── Others
│ │   └────── Group
│ └────────── Owner
└──────────── Loại file
```

Ký tự đầu tiên:

- `d`: Directory
- `-`: File thường
- `l`: Symbolic Link

---

## Thay đổi quyền bằng ký hiệu

Định nghĩa:

- `u` = User (Owner)
- `g` = Group
- `o` = Others
- `a` = All

Ví dụ:

```bash
chmod g=rwx datas/
```

Đặt quyền của Group thành `rwx`.

Thay đổi nhiều quyền cùng lúc:

```bash
chmod u=rwx,g=rx,o= datas/
```

Ý nghĩa:

- User: `rwx`
- Group: `rx`
- Others: không có quyền

---

## Thay đổi quyền bằng số

Giá trị của từng quyền:

| Quyền   | Giá trị |
| ------- | ------: |
| Read    |       4 |
| Write   |       2 |
| Execute |       1 |

Ví dụ:

| Quyền | Giá trị |
| ----- | ------: |
| rwx   |       7 |
| rw-   |       6 |
| r-x   |       5 |
| r--   |       4 |
| -wx   |       3 |
| -w-   |       2 |
| --x   |       1 |
| ---   |       0 |

Ví dụ:

```bash
chmod 750 datas/
```

Tương đương:

```
Owner : rwx (7)
Group : r-x (5)
Others: --- (0)
```

Kiểm tra:

```bash
ls -l
```

---

## Lưu ý đối với thư mục

Đối với **Directory**:

- `r`: xem danh sách file.
- `w`: tạo, xóa, đổi tên file.
- `x`: được phép truy cập (cd) vào thư mục.

> Với thư mục, chỉ có quyền `r` mà **không có `x`** thì vẫn không thể truy cập vào thư mục đó.

Đối với **File**:

- `r`: đọc nội dung.
- `w`: sửa nội dung.
- `x`: thực thi file (script, chương trình...).

## Hiểu kết quả của `ls -l`

Ví dụ:

```bash
ls -l
```

Kết quả:

```text
drwxr-x--- 2 root devops 4096 Jul  1 10:30 datas
-rw-r--r-- 1 root devops   28 Jul  1 10:35 data.txt
```

| Cột | Ví dụ        | Ý nghĩa                                        |
| --- | ------------ | ---------------------------------------------- |
| 1   | `drwxr-x---` | Loại file và quyền truy cập (Permissions)      |
| 2   | `2`          | Số lượng **Hard Link**                         |
| 3   | `root`       | User sở hữu (Owner)                            |
| 4   | `devops`     | Group sở hữu (Owner Group)                     |
| 5   | `4096`       | Kích thước file (Byte)                         |
| 6   | `Jul`        | Tháng sửa đổi gần nhất                         |
| 7   | `1`          | Ngày sửa đổi gần nhất                          |
| 8   | `10:30`      | Giờ sửa đổi gần nhất (hoặc năm nếu file đã cũ) |
| 9   | `datas`      | Tên file hoặc thư mục                          |

---

### Cột 1 - Loại file và Permissions

Ví dụ:

```text
drwxr-x---
```

Ký tự đầu tiên biểu thị loại file:

| Ký tự | Ý nghĩa           |
| ----- | ----------------- |
| `-`   | File thường       |
| `d`   | Directory         |
| `l`   | Symbolic Link     |
| `c`   | Character Device  |
| `b`   | Block Device      |
| `s`   | Socket            |
| `p`   | Named Pipe (FIFO) |

9 ký tự còn lại là quyền truy cập:

```text
rwx r-x ---
│   │   │
│   │   └── Others
│   └────── Group
└────────── Owner
```

---

### Cột 2 - Hard Links

Ví dụ:

```text
2
```

Là số lượng **Hard Link** trỏ tới cùng một inode.

- Đối với file thông thường, giá trị thường là **1**.
- Đối với thư mục:
  - Mặc định sẽ có **2 Hard Link**
    - `.` (chính thư mục đó)
    - `..` (liên kết từ thư mục cha)
  - Mỗi thư mục con được tạo thêm sẽ làm số Hard Link của thư mục cha tăng thêm 1.

---

### Cột 3 - Owner

Ví dụ:

```text
root
```

Là user sở hữu file hoặc thư mục.

Đổi Owner:

```bash
chown newuser file.txt
```

---

### Cột 4 - Group

Ví dụ:

```text
devops
```

Là group sở hữu file hoặc thư mục.

Đổi Owner và Group:

```bash
chown root:devops file.txt
```

---

### Cột 5 - Size

Ví dụ:

```text
4096
```

Đơn vị mặc định là **Byte**.

Hiển thị dễ đọc hơn:

```bash
ls -lh
```

Ví dụ:

```text
4.0K
25M
1.2G
```

> **Lưu ý**
>
> - Đối với file: đây là kích thước thực của file.
> - Đối với thư mục: đây chỉ là kích thước metadata của thư mục (thường là `4096 Bytes` trên nhiều hệ thống Linux), **không phải tổng dung lượng của các file bên trong**.

---

### Cột 6-8 - Thời gian sửa đổi gần nhất (Modification Time - mtime)

Ví dụ:

```text
Jul 1 10:30
```

Là thời điểm nội dung file hoặc thư mục được chỉnh sửa gần nhất.

Nếu file đã cũ (thường trên khoảng 6 tháng), `ls` sẽ hiển thị năm thay vì giờ:

```text
Jul  1 2025
```

---

### Cột 9 - Tên file

Ví dụ:

```text
data.txt
```

Hoặc:

```text
datas
```

Nếu là Symbolic Link:

```text
lrwxrwxrwx 1 root root 7 Jul 1 10:00 logs -> /var/log
```

thì:

- `logs` là tên Symbolic Link.
- `/var/log` là đường dẫn mà Symbolic Link trỏ tới.

---

## Ví dụ tổng hợp

```text
-rwxr-xr-- 1 alice developers 2048 Jul 1 14:20 app.sh
│────────│ │ │     │          │    │      │
Permission│ │     │          │    │      └── Tên file
          │ │     │          │    └──────── Thời gian sửa đổi
          │ │     │          └───────────── Kích thước (Byte)
          │ │     └──────────────────────── Group
          │ └────────────────────────────── Owner
          └──────────────────────────────── Hard Links
```
