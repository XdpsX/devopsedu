**Hệ điều hành (Operating System — OS)** là phần mềm trung gian giữa **người dùng** và **phần cứng máy tính**

Nó **quản lý tài nguyên phần cứng**, và **cung cấp môi trường** để các chương trình khác chạy được.

## Linux là gì ?

- **Linux** là một hệ điều hành mã nguồn mở (open source), giống như Windows hay macOS

## Ưu điểm

- Tối ưu hiệu suất và chi phí: có phiên bản không GUI
- Bảo mật và ổn định: open-source và quản lí truy cập mạnh
- Khả năng kiểm soát và linh hoạt: nhiều phiên bản Ubuntu,… Có thể cài trên máy tính cá nhân, điện thoại (Android dựa trên Linux), thiết bị IoT, máy chủ, v.v.
- Phát triển và cập nhật
- Tương thích đa nền tảng
- Cộng đồng phát triển lớn

## Reference

### Cấu trúc cơ bản của Linux

| Thành phần      | Mô tả                                                                          |
| --------------- | ------------------------------------------------------------------------------ |
| **Kernel**      | “Trái tim” của hệ điều hành – quản lý CPU, RAM, thiết bị, tiến trình...        |
| **Shell**       | Giao diện dòng lệnh (CLI) để người dùng gõ lệnh điều khiển hệ thống.           |
| **File System** | Cấu trúc thư mục, ví dụ `/home`, `/etc`, `/usr`, `/bin`, v.v.                  |
| **User Space**  | Các chương trình và dịch vụ chạy bên ngoài kernel (trình duyệt, editor, v.v.). |

- **Hầu hết các hệ điều hành hiện đại** (Windows, macOS, Linux, Android, iOS, v.v.) đều có **cấu trúc phân lớp** tương tự như Linux, chỉ là **cách tổ chức và tên gọi** có thể khác một chút

| Lớp                            | Vai trò                                                                 | Ví dụ                                            |
| ------------------------------ | ----------------------------------------------------------------------- | ------------------------------------------------ |
| **Hardware**                   | Phần cứng vật lý: CPU, RAM, ổ đĩa, bàn phím, GPU...                     | Chip Intel, AMD, ARM...                          |
| **Kernel**                     | Lõi hệ điều hành — giao tiếp giữa phần cứng và phần mềm                 | Windows NT Kernel, Linux Kernel, XNU (macOS)     |
| **System Libraries & Drivers** | Thư viện hệ thống và trình điều khiển giúp ứng dụng truy cập tài nguyên | DLL (Windows), `.so` (Linux), frameworks (macOS) |
| **User Space / Applications**  | Phần mà người dùng tương tác — ứng dụng, giao diện đồ họa, terminal...  | Explorer.exe, Finder, Gnome, v.v.                |

- So sánh giữa các hệ điều hành

| Thành phần               | **Linux**                           | **Windows**           | **macOS**                |
| ------------------------ | ----------------------------------- | --------------------- | ------------------------ |
| **Kernel**               | Linux Kernel                        | Windows NT Kernel     | XNU (kết hợp Mach + BSD) |
| **Shell**                | Bash, Zsh, Fish…                    | PowerShell, CMD       | Zsh, Bash                |
| **File system**          | ext4, xfs, btrfs...                 | NTFS                  | APFS                     |
| **Giao diện người dùng** | Gnome, KDE, XFCE…                   | Explorer (GUI)        | Finder (GUI)             |
| **Package manager**      | apt, yum, dnf, pacman…              | Windows Store, winget | Homebrew (cài thêm)      |
| **Cấu hình lưu ở**       | File văn bản (text-based, /etc/...) | Registry              | plist files              |

### Hệ thống tệp (File System)

- Linux dùng cấu trúc **cây thư mục** bắt đầu từ thư mục gốc `/`:

```
> /
> ├── bin/ (chứa lệnh cơ bản như ls, cp, mv)
> ├── etc/ (cấu hình hệ thống)
> ├── home/ (thư mục người dùng)
> │ ├── dung/ (thư mục cá nhân của bạn)
> ├── usr/ (ứng dụng và thư viện)
> ├── var/ (log, cache, dữ liệu thay đổi)
> └── tmp/ (file tạm)
```

### Distro

- Từ **“distro”** là viết tắt của **“distribution”**, tức là **bản phân phối** của Linux.
- **Linux Kernel** là “trái tim” của hệ điều hành (do Linus Torvalds và cộng đồng phát triển).
- Nhưng kernel **chỉ là phần lõi** — để tạo thành một hệ điều hành hoàn chỉnh, người ta cần thêm:
  - **Giao diện người dùng** (GUI)
  - **Trình quản lý gói** (package manager)
  - **Thư viện hệ thống**
  - **Ứng dụng mặc định**
  - **Cấu hình hệ thống**

➡️ Khi một tổ chức hoặc cộng đồng **kết hợp kernel với những thành phần đó**, ta có **một bản phân phối (distro)**.

Distro = Linux Kernel + Bộ phần mềm + Cấu hình riêng

### 1 số bản phân phối

| Tên Distro                           | Đặc điểm                                              | Phù hợp với ai                  |
| ------------------------------------ | ----------------------------------------------------- | ------------------------------- |
| **Ubuntu**                           | Dễ dùng, phổ biến, có GUI, cộng đồng lớn              | Người mới bắt đầu               |
| **Linux Mint**                       | Giao diện giống Windows, nhẹ                          | Người mới, máy yếu              |
| **Debian**                           | Ổn định, ít thay đổi, nền tảng của Ubuntu             | Server hoặc môi trường sản xuất |
| **Fedora**                           | Luôn cập nhật công nghệ mới, do Red Hat hỗ trợ        | Developer, tester               |
| **CentOS / AlmaLinux / Rocky Linux** | Phiên bản miễn phí tương thích với Red Hat Enterprise | Dùng cho server                 |
| **Arch Linux**                       | Siêu tùy biến, cài từ đầu, học sâu về Linux           | Người dùng nâng cao             |
| **Kali Linux**                       | Tích hợp công cụ bảo mật, hacking hợp pháp            | Dân bảo mật / pentester         |

- **Ubuntu** (hay Fedora, Arch...) sẽ:
  - Chọn **phiên bản kernel khác nhau**,
  - Tích hợp **shell khác nhau (bash, zsh, fish)**,
  - Chọn **giao diện khác (GNOME, KDE, XFCE)**,
  - Và **thiết lập cấu hình hệ thống riêng**.

Ví dụ:

- Ubuntu = Debian + thêm GUI, driver, công cụ dễ dùng.
- Fedora = Linux kernel + phần mềm mới nhất do Red Hat duy trì.
- Arch Linux = Linux kernel + hệ thống cực nhẹ, người dùng tự cấu hình mọi thứ.

- Distro còn khác nhau ở **trình quản lý gói (package manager)**

| Họ distro              | Package manager | Dạng file      |
| ---------------------- | --------------- | -------------- |
| Debian / Ubuntu / Mint | `apt`           | `.deb`         |
| Fedora / CentOS / RHEL | `dnf` / `yum`   | `.rpm`         |
| Arch Linux             | `pacman`        | `.pkg.tar.zst` |

Ví dụ:

Cài phần mềm trên Ubuntu:

```bash
sudo apt install git
```

Cài trên Fedora:

```bash
sudo dnf install git
```
