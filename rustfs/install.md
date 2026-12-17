HƯỚNG DẪN TRIỂN KHAI RUSTFS NATIVE TRÊN UBUNTU – SỬ DỤNG PHÂN VÙNG /BACKUP, QUẢN LÝ BUCKET VÀ ACCESS KEY / SECRET KEY

Mục tiêu là xây dựng một hệ thống Object Storage tương thích S3, có thể sử dụng thay thế MinIO cho các ứng dụng nội bộ.

1. Mục tiêu triển khai

1.1. Kiến trúc

<img width="622" height="387" alt="image" src="https://github.com/user-attachments/assets/454d7cf5-73a4-4428-80d8-bc2c4bbf18b5" />

1.2. Thông số sử dụng
|Thành phần|Cấu hình|
|---|---|
|OS|	Ubuntu 22.04 / 24.04|
|Installation|Native Linux Binary|
|Service|systemd|
|S3 API|TCP 9000|
|Web Console|TCP 9001|
|Storage|/backup/rustfs/data|
|Log|/var/log/rustfs|
|Storage mode|Single Node Single Disk|

1.3. Cấu trúc thư mục
```
/
├── usr/
│   └── local/bin/
│       └── rustfs
│
├── etc/
│   ├── default/
│   │   └── rustfs
│   └── systemd/
│       └── system/
│           └── rustfs.service
│
├── backup/
│   └── rustfs/
│       └── data/
│           └── (RustFS managed data)
│
└── var/log/
    └── rustfs/
        ├── rustfs.log
        └── rustfs-err.log
```




