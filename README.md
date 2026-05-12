# btvn3_moblie
# Môn: Phát triển ứng dụng với mã nguồn mở-TEE0421

Lớp: 58KTPM

**Bài tập 03:**  

# SỬ DỤNG WORDPRESS ĐỂ TẠO WEB SITE
## deadline : 23h59 ngày 12 tháng 5 năm 2026.
1. SỬ DỤNG DOCKER TRÊN UBUNTU ĐỂ TẠO docker ccompose chứa: 
- Mariadb: sử dụng **image: mariadb:latest** để làm hệ quản trị csdl cho wordpress
- Phpmyadmin: sư dụng **image: phpmyadmin:latest** để đăng nhập vào mariadb rồi tạo csdl trống (chỉ để xem, ko cần tạo bảng từ đây, wordpress sẽ làm hết)
- WordPress: Sử dụng **image: wordpress:latest**, truyền các tham số môi trường cho wordpress là các thông tin truy cập csdl mariadb, tạo bởi Phpmyadmin

2. Yêu cầu: sau khi có 3 service này trong file docker-compose.yml :
- Cấu hình để hệ thống chạy
- Sử dụng cloudflare tunnel để public web này lên 1 sub-domain
- Tạo 1 bài viết trong wordpress giới thiệu về bản thân sinh viên: thông tin cá nhân, sở thích, ... bài viết có thể chứa hình ảnh, âm thanh, video, ...
- Tạo 1 bài viết trong wordpress giới thiệu về ngành học mà em yêu thích trong trường TNUT. bài viết phải chứa hình ảnh, video, ...
- Nhận xét việc sử dụng mã nguồn mở wordpress để tạo website (tốn công sức thế nào, dễ/khó dùng ra sao, tốn kém tài nguyên(ssh/ram) của máy chủ ra sao,....)

1. Cấu hình Docker Compose (3 service: MariaDB + phpMyAdmin + WordPress)
2. Chạy hệ thống Docker

   <img width="725" height="397" alt="image" src="https://github.com/user-attachments/assets/0929c810-350f-47de-bb7e-b0ff17da3cbb" />

3. Truy cập hệ thống
<img width="1897" height="1008" alt="image" src="https://github.com/user-attachments/assets/0c5b05c3-c349-42d7-8925-42f77d1a8f08" />

<img width="1895" height="971" alt="image" src="https://github.com/user-attachments/assets/e539255a-4093-452c-b864-96002a230275" />

4. Cài Cloudflare Tunnel để public web
Bước 1: cài cloudflared

<img width="1093" height="534" alt="image" src="https://github.com/user-attachments/assets/f9fe1cec-3668-4b27-91d2-1ce3a20d6db0" />

Bước 2: login Cloudflare

https://dash.cloudflare.com/argotunnel?aud=&callback=https%3A%2F%2Flogin.cloudflareaccess.org%2FkQHb6mdtiO8YpwtnM2i4PEu2-fepz5s6yYav3DYG_G4%3D

Bước 3: tạo tunnel
Cloudflare đã trả về:

Tunnel name: wordpress-tunnel
Tunnel ID:
f0220216-e177-4237-9d80-5b99339116d0
File credentials:
/home/nguye/.cloudflared/f0220216-e177-4237-9d80-5b99339116d0.json

<img width="1360" height="582" alt="image" src="https://github.com/user-attachments/assets/7191878c-9eb6-48ee-9435-f11e2ed752bf" />

Bước 4: config tunnel
<img width="1877" height="828" alt="image" src="https://github.com/user-attachments/assets/946b57b9-1744-454e-a3ff-6c86f4be7497" />

Bước 5: chạy tunnel
<img width="1828" height="947" alt="image" src="https://github.com/user-attachments/assets/8cd33d1c-9f49-49c6-b188-a5e795f61ac7" />

5. Tạo subdomain
blog.nguyetlinh.id.vn
Added CNAME blog.nguyetlinh.id.vn which will route to this tunnel

6. Tạo bài viết WordPress
http://localhost:8080/wp-admin

<img width="1019" height="835" alt="image" src="https://github.com/user-attachments/assets/65a36231-c6af-4a32-b2de-54fdcc1e41e9" />
Bài 1: Giới thiệu bản thân

Nội dung nên có:

Họ tên, tuổi
Trường TNUT
Sở thích (game, coding, nghe nhạc)
Mục tiêu nghề nghiệp
Yêu cầu:
1 ảnh cá nhân
1 video (YouTube embed)
1 audio (có thể nhúng mp3 hoặc soundcloud)
<img width="1809" height="834" alt="image" src="https://github.com/user-attachments/assets/483e4960-0a00-4dc8-92fa-0ae3ae3c45e0" />

Bài 2: Giới thiệu ngành học

Ví dụ: Công nghệ thông tin / Điện lạnh / Hệ thống thông tin

Nội dung:

Giới thiệu ngành
Cơ hội việc làm
Lý do chọn ngành
Yêu cầu:
2–3 hình ảnh
1 video (YouTube)
Có thể thêm sơ đồ hoặc infographic
7. Nhận xét (phần quan trọng để nộp bài)

Bạn có thể viết như sau:

Ưu điểm WordPress + Docker:
Cài nhanh, không cần code backend
Dễ quản trị nội dung
Có plugin + theme phong phú
Tách service bằng Docker giúp dễ triển khai
Nhược điểm:
Tốn RAM (3 container chạy đồng thời)
MariaDB + WordPress khá nặng nếu VPS yếu (1GB RAM dễ lag)
Cần cấu hình nhiều bước nếu public internet
Tài nguyên:
RAM tối thiểu: ~1.5GB – 2GB
CPU: 1 core là chạy được nhưng hơi chậm
Disk: ~2–5GB
Kết luận:

WordPress phù hợp làm website nhanh, demo, blog cá nhân, nhưng không tối ưu nếu hệ thống lớn hoặc traffic cao.
