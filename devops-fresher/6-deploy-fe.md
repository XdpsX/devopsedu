# Deploy Frontend

Tài liệu này ghi lại các bước deploy frontend cơ bản trên Linux/Ubuntu. Nội dung được chỉnh lại để dễ học hơn và tránh một vài lỗi cấu hình phổ biến.

---

## 1. Upload source lên server

Trên Windows:

```bash
scp todolist.zip dungnc@192.168.72.99:/home/dungnc
```

Trên Ubuntu:

```bash
sudo -i

apt update
apt install unzip -y

cd /home/dungnc

unzip todolist.zip
```

---

## 2. Tạo thư mục project

```bash
mkdir /projects

mv todolist /projects/

ls -l /

adduser todolist

chown -R todolist:todolist /projects/

chmod -R 750 /projects/todolist/
```

Giải thích quyền:

```
750
Owner : rwx
Group : r-x
Other : ---
```

Nếu nginx báo **403 Forbidden**, hãy kiểm tra quyền thư mục trước.

---

## 3. Cài Node.js

Không nên cài Node từ Ubuntu Repository vì thường khá cũ.

```bash
apt update

apt install curl -y

curl -fsSL https://deb.nodesource.com/setup_22.x | bash -

apt install nodejs -y
```

Kiểm tra phiên bản:

```bash
node -v

npm -v
```

---

## 4. Build frontend

Chuyển sang user chạy ứng dụng:

```bash
su todolist

cd /projects/todolist
```

Nếu cần chỉnh cấu hình:

```bash
vi package.json

vi vue.config.js
```

Nếu project có file `.env.production` hoặc `.env`, hãy kiểm tra lại trước khi build.

Ví dụ:

```
VUE_APP_API_URL

VITE_API_URL
```

Cài dependency:

```bash
npm install
```

Hoặc nếu project có `package-lock.json`:

```bash
npm ci
```

Nếu dependency bị lỗi:

```bash
rm -rf node_modules package-lock.json

npm install
```

Build:

```bash
npm run build
```

Nếu build lỗi, nguyên nhân phổ biến là:

- Node version quá cũ
- Dependency không tương thích
- Sai biến môi trường (.env)

Kiểm tra thư mục build:

```bash
ls dist

du -sh dist
```

---

## 5. Frontend Static hay Node Runtime?

### Frontend tĩnh

Nếu sau build sinh ra thư mục `dist/` hoặc `build/`:

```
React
Vue
Angular
```

→ Deploy bằng **Nginx**.

---

### Frontend chạy Node

Ví dụ:

```
Next.js
Nuxt SSR
Express
NestJS render frontend
```

→ Chạy bằng **systemd** hoặc **pm2**, sau đó dùng **Nginx Reverse Proxy**.

> `npm run serve` chỉ phù hợp cho môi trường development.

---

# Deploy bằng Nginx

## 1. Cài nginx

```bash
apt install nginx -y
```

Kiểm tra service:

```bash
systemctl start nginx

systemctl status nginx
```

Kiểm tra port:

```bash
ss -lntp

# hoặc
netstat -tlpun
```

---

## 2. Cấu hình nginx

```bash
cd /etc/nginx/

vi sites-available/default
```

Hoặc tạo file riêng:

```bash
vi conf.d/todolist.conf
```

Ví dụ:

```nginx
server {

    listen 8081;

    root /projects/todolist/dist/;

    index index.html;

    try_files $uri $uri/ /index.html;

}
```

`try_files` rất quan trọng đối với React Router hoặc Vue Router (History Mode). Nếu thiếu, refresh trang sẽ bị 404.

Kiểm tra cấu hình:

```bash
nginx -t
```

Reload cấu hình:

```bash
systemctl reload nginx
```

Hoặc:

```bash
nginx -s reload
```

Chỉ restart khi thật sự cần:

```bash
systemctl restart nginx
```

---

## 3. Quyền truy cập

Kiểm tra:

```bash
ls -l /projects/
```

Thêm nginx vào group:

```bash
usermod -aG todolist www-data
```

Khởi động lại nginx:

```bash
systemctl restart nginx
```

---

## 4. Mở firewall

Nếu dùng UFW:

```bash
ufw allow 8081/tcp

ufw status
```

---

## 5. Kiểm tra hoạt động

Test local:

```bash
curl http://localhost:8081
```

Hoặc:

```bash
curl -I http://localhost:8081
```

---

## 6. Log nginx

Access Log:

```bash
tail -f /var/log/nginx/access.log
```

Error Log:

```bash
tail -f /var/log/nginx/error.log
```

Đây là nơi cần xem đầu tiên nếu nginx trả về 403, 404 hoặc 500.

---

# Reverse Proxy (Node Runtime)

Ví dụ:

```nginx
server {

    listen 80;

    location / {

        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host $host;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

    }

}
```

---

# Chạy bằng systemd

Chỉ dùng nếu ứng dụng cần chạy bằng Node.

Tạo service:

```bash
vi /etc/systemd/system/todolist.service
```

Nội dung:

```ini
[Unit]
Description=Todolist Frontend

[Service]
Type=simple
User=todolist
WorkingDirectory=/projects/todolist
ExecStart=/usr/bin/npm run start -- --port=3000
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Reload systemd:

```bash
systemctl daemon-reload
```

Enable service:

```bash
systemctl enable todolist
```

Start:

```bash
systemctl start todolist
```

Kiểm tra:

```bash
systemctl status todolist
```

Kiểm tra service:

```bash
systemctl is-enabled todolist

systemctl is-active todolist
```

Xem log realtime:

```bash
journalctl -u todolist -f
```

---

# Cập nhật ứng dụng

Khi source code thay đổi:

```bash
git pull

npm install

npm run build
```

Nếu dùng frontend tĩnh:

```bash
systemctl reload nginx
```

Nếu chạy Node:

```bash
systemctl restart todolist
```

---

# Debug thường dùng

Kiểm tra process:

```bash
ps -ef | grep node
```

Kiểm tra port:

```bash
lsof -i:3000

lsof -i:8081
```

Kiểm tra nginx:

```bash
nginx -t
```

Kiểm tra service:

```bash
systemctl status nginx

systemctl status todolist
```

---

# TODO

- Deploy HTTPS bằng Let's Encrypt
- Certbot
- Auto Renew SSL
- Docker Compose
- CI/CD (GitHub Actions)
