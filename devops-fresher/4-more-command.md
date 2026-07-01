# Các lệnh quản trị hệ thống

## 1. Kiểm tra dung lượng RAM

Hiển thị thông tin sử dụng RAM và Swap.

```bash
free -m
```

Ví dụ:

```text
               total        used        free      shared  buff/cache   available
Mem:            2944         276        2026           1          642        2499
Swap:           2956           0        2956
```

Giải thích:

- **total**: Tổng dung lượng RAM.
- **used**: RAM đang được sử dụng.
- **free**: RAM chưa sử dụng.
- **buff/cache**: RAM Linux dùng để cache nhằm tăng tốc truy cập dữ liệu.
- **available**: Lượng RAM có thể sử dụng ngay mà không cần dùng Swap.
- **Swap**: Bộ nhớ ảo trên ổ đĩa, được sử dụng khi RAM không đủ.

> 💡 Không nên chỉ nhìn vào cột `free`. Linux luôn tận dụng RAM trống để làm cache, vì vậy hãy ưu tiên xem cột **available**.

---

## 2. Kiểm tra dung lượng ổ đĩa

```bash
df -h /
```

Ví dụ:

```text
Filesystem                         Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv   18G  5.9G   11G  35% /
```

Giải thích:

- **Filesystem**: Phân vùng hoặc thiết bị lưu trữ.
- **Size**: Tổng dung lượng.
- **Used**: Đã sử dụng.
- **Avail**: Dung lượng còn trống.
- **Use%**: Phần trăm dung lượng đã sử dụng.
- **Mounted on**: Điểm mount của phân vùng.

> 💡 `-h` (human-readable) giúp hiển thị theo đơn vị KB, MB, GB thay vì byte.

---

## 3. Theo dõi tài nguyên hệ thống

```bash
top
```

Lệnh này tương tự **Task Manager** trên Windows.

Hiển thị:

- CPU Usage
- RAM Usage
- Swap Usage
- Danh sách tiến trình
- PID của tiến trình
- %CPU và %MEM của từng tiến trình

Một số phím tắt:

| Phím | Chức năng                      |
| ---- | ------------------------------ |
| `q`  | Thoát                          |
| `P`  | Sắp xếp theo CPU               |
| `M`  | Sắp xếp theo RAM               |
| `k`  | Kết thúc (kill) một tiến trình |

---

## 4. Đổi tên Server (Hostname)

Xem hostname hiện tại:

```bash
hostname
```

Đổi hostname:

```bash
sudo hostnamectl set-hostname lab-server
```

Khởi động lại:

```bash
sudo reboot
```

> Hostname là tên của máy chủ, thường dùng để nhận diện server trong hệ thống hoặc khi SSH.

---

## 5. Chuyển sang tài khoản Root

```bash
sudo -i
```

Sau khi chạy, dấu nhắc lệnh thường chuyển thành:

```bash
root@server:~#
```

Để quay lại user bình thường:

```bash
exit
```

> Chỉ nên dùng tài khoản Root khi cần thực hiện các thao tác quản trị hệ thống.

---

## 6. Cài đặt phần mềm

```bash
sudo apt install net-tools
```

Trong đó:

- **apt**: Trình quản lý package của Ubuntu/Debian.
- **install**: Cài đặt package.

Ví dụ:

```bash
sudo apt install git
sudo apt install nginx
sudo apt install curl
```

---

## 7. Gỡ cài đặt phần mềm

```bash
sudo apt remove net-tools
```

Nếu muốn xóa luôn file cấu hình:

```bash
sudo apt purge net-tools
```

---

## 8. Kiểm tra các cổng đang mở

```bash
netstat -tlpun
```

Ý nghĩa:

- `-t`: TCP
- `-u`: UDP
- `-l`: Listening
- `-p`: Hiển thị Process
- `-n`: Hiển thị địa chỉ IP và Port dưới dạng số

Ví dụ:

```text
tcp        0      0 0.0.0.0:22      0.0.0.0:*     LISTEN      1234/sshd
```

Ý nghĩa:

- Server đang mở cổng **22**
- Tiến trình **sshd** đang lắng nghe kết nối SSH

> 💡 Lệnh này thường dùng để kiểm tra một service đã mở cổng hay chưa.

---

## 9. Xem tiến trình

```bash
ps -ef
```

Hiển thị toàn bộ tiến trình đang chạy.

Ví dụ:

```text
UID        PID   PPID CMD
root      1023      1 nginx
```

Trong đó:

- **PID**: Process ID.
- **PPID**: Process cha.
- **CMD**: Lệnh khởi chạy tiến trình.

> PID thường được dùng khi cần kill một tiến trình.

---

## 10. Kiểm tra kết nối Internet

```bash
ping 8.8.8.8
```

Nếu nhận được phản hồi:

```text
64 bytes from 8.8.8.8 ...
```

thì server có thể kết nối Internet.

Dừng bằng:

```text
Ctrl + C
```

> 💡 Ping tới IP giúp kiểm tra kết nối mạng. Ping tới tên miền (ví dụ `google.com`) còn giúp kiểm tra DNS có hoạt động hay không.

---

## 11. Kiểm tra kết nối tới một cổng

```bash
telnet 192.168.1.199 80
```

Nếu kết nối thành công sẽ hiển thị:

```text
Connected to 192.168.1.199
```

Nếu thất bại:

```text
Connection refused
```

hoặc

```text
Connection timed out
```

Lệnh này thường dùng để kiểm tra:

- Service có đang chạy không.
- Firewall có chặn cổng không.
- Cổng có mở để nhận kết nối hay không.

---

## 12. Kiểm tra đường đi của gói tin

Cài đặt:

```bash
sudo apt install traceroute
```

Sử dụng:

```bash
traceroute -T -p 80 192.168.1.199
```

Trong đó:

- `-T`: Sử dụng TCP thay vì ICMP.
- `-p`: Chỉ định cổng.

Lệnh sẽ hiển thị các router (hop) mà gói tin đi qua trước khi tới đích.

> 💡 Thường dùng để xác định mạng đang bị nghẽn hoặc mất kết nối ở chặng nào.
