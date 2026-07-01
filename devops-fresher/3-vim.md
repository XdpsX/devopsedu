## 1. Cài đặt Vim

```bash
sudo apt install vim -y
```

### Mở hoặc tạo file

```bash
vi data.txt
```

- Nếu file chưa tồn tại, Vim sẽ tự tạo khi lưu.
- Khi mở file, Vim sẽ ở **Normal mode** (Command mode).

### Chuyển đổi chế độ

- Vào **Insert mode**: nhấn `i`
- Quay về **Normal mode**: nhấn `Esc`

### Một số lệnh thường dùng trong Normal mode

| Thao tác          | Phím       |
| ----------------- | ---------- |
| Xóa một dòng      | `dd`       |
| Hoàn tác (Undo)   | `u`        |
| Sao chép một dòng | `yy`       |
| Dán               | `p`        |
| Tìm kiếm          | `/keyword` |

### Lưu và thoát

| Thao tác        | Lệnh            |
| --------------- | --------------- |
| Lưu và thoát    | `:x` hoặc `:wq` |
| Thoát không lưu | `:q!`           |
| Chỉ lưu         | `:w`            |
