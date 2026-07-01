# Các lệnh Linux thông dụng

## 1. Xem thư mục hiện tại

```bash
pwd
```

## 2. Xem user hiện tại

```bash
whoami
```

## 3. Di chuyển giữa các thư mục

```bash
cd <đường_dẫn_thư_mục>
```

Quay về thư mục Home:

```bash
cd
```

---

## 4. Liệt kê file và thư mục

Liệt kê nội dung của thư mục hiện tại:

```bash
ls
```

Liệt kê nội dung của một thư mục cụ thể:

```bash
ls /path/to/folder
```

Một số tùy chọn thường dùng:

```bash
ls -l    # Hiển thị dạng danh sách (long format)
ls -a    # Hiển thị cả file/thư mục ẩn
ls -lt   # Sắp xếp theo thời gian chỉnh sửa mới nhất
```

---

## 5. Tạo thư mục

Tạo một thư mục:

```bash
mkdir <tên_thư_mục>
```

Tạo nhiều thư mục lồng nhau:

```bash
mkdir -p data/data1/data11
```

---

## 6. Tạo file

```bash
touch data/data.txt
```

---

## 7. Xóa file và thư mục

Xóa file:

```bash
rm data/data.txt
```

Xóa thư mục:

```bash
rm -r data/data1/data11
```

Xóa cưỡng bức (không hỏi xác nhận):

```bash
rm -rf data/data1
```

> ⚠️ Cẩn thận khi sử dụng `rm -rf` vì dữ liệu sẽ bị xóa vĩnh viễn.

---

## 8. Sao chép (Copy)

Sao chép file:

```bash
cp data.txt /tmp
```

Sao chép thư mục:

```bash
cp -r data/ /tmp/
```

---

## 9. Di chuyển hoặc đổi tên (Move/Rename)

Đổi tên file:

```bash
mv /tmp/data.txt data1.txt
```

Di chuyển file sang thư mục khác:

```bash
mv data.txt /tmp/
```

---

## 10. In nội dung ra màn hình

```bash
echo "devops for fresher"
```

---

## 11. Ghi nội dung vào file

Ghi đè nội dung:

```bash
echo "devops for fresher" > title.txt
```

Ghi nối thêm (append):

```bash
echo "devops for fresher 1" >> title.txt
```

---

## 12. Xem nội dung file

```bash
cat title.txt
```

---

## 13. Xem lịch sử lệnh

```bash
history
```

---

## 14. Xem cuối file (tail)

Xem dòng cuối:

```bash
tail -n 1 title.txt
```

Lưu kết quả vào file khác:

```bash
tail -n 1 title.txt > log.txt
```

Theo dõi log theo thời gian thực:

```bash
tail -f log.txt
```

> Nhấn **Ctrl + C** để thoát.

---

## 15. Chạy lệnh với quyền quản trị (sudo)

Cú pháp:

```bash
sudo <command>
```

Ví dụ:

```bash
cp data1.txt /var/
```

Kết quả:

```text
cp: cannot create regular file '/var/data1.txt': Permission denied
```

Chạy lại với quyền `root`:

```bash
sudo cp data1.txt /var/
```
