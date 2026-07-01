- Trong VMWare có 2 mạng chính:
  - Bridge: Thiết bị khác trong cùng mạng có thể kết nối trực tiếp đến máy ảo. Địa chỉ thường là: 192.168.0.1, 192.168.0.1
  - NAT: Chỉ có thể truy cập từ chính thiết bị đó. Trong VmWare, Edit → Virtual Network Editor, chọn vmnet type NAT → NAT Settings → Gateway IP: 192.168.198.2

### Cài đặt ubuntu server

- Trong linux, để lấy IP gateway

ip route

hostname -I

- SSH đến ubuntu server trên cmd

ssh <USERNAME>@<IP_ADDRESS>

ssh joshdv@192.168.198.128

### Config IP tĩnh (mạng NAT)

- User root

sudo -i

- Open config file

vi /etc/netplan/00-installer-config.yaml

how to Enter in Editing Mode in VI Editor - GeeksforGeeks

![](./images/1-install-ubuntu-1.png)

dhcp4: true → tự cấp ip

![](./images/1-install-ubuntu-2.png)

Tham khảo lệnh với vi

netplan apply (linux: apply thay đổi ip)
