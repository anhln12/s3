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

2. Cài đặt

Bước 1: Cài các package cần thiết
```
apt update

apt install -y \
    curl \
    wget \
    unzip \
    openssl \
    ca-certificates
```

Bước 2: Tạo thư mục lưu trữ
```
mkdir -p /backup/rustfs/data
mkdir -p /var/log/rustfs
chmod 750 /backup/rustfs
```

Bước 3: Tải RustFS binary
```
cd /tmp
wget https://dl.rustfs.com/artifacts/rustfs/release/rustfs-linux-x86_64-musl-latest.zip
```

Bước 4: Giải nén
```
unzip rustfs-linux-x86_64-musl-latest.zip
```

Bước 5: Cài đặt binary
```
install -m 755 rustfs /usr/local/bin/rustfs
```

Bước 6: Kiểm tra
```
/usr/local/bin/rustfs --help
```

Bước 7: Tạo user chạy RustFS

Không nên sử dụng tài khoản root để chạy dịch vụ lâu dài. Tạo tài khoản hệ thống riêng:

```
groupadd --system rustfs

useradd \
    --system \
    --no-create-home \
    --gid rustfs \
    --shell /usr/sbin/nologin \
    rustfs
```

Ghi chú: Tài khoản này chỉ dùng để chạy tiến trình RustFS, không phải tài khoản đăng nhập Web Console.

Bước 8: Phân quyền thư mục
```
chown -R rustfs:rustfs /backup/rustfs
chown -R rustfs:rustfs /var/log/rustfs
chmod 750 /backup/rustfs
chmod 750 /var/log/rustfs
```

3. Cấu hình RustFS

Bước 1: Tạo Access Key và Secret Key quản trị

Đây là cặp credential root của RustFS, dùng để đăng nhập Console và khởi tạo IAM.
```
# Access Key: 20 ký tự chữ hoa và số
openssl rand -hex 10 | tr '[:lower:]' '[:upper:]'

# Secret Key: 40 ký tự
openssl rand -hex 20

Ví dụ kết quả:
ACCESS_KEY=8F2A91BC73D04E5A6B12
SECRET_KEY=7d9a3f2c8b1e6a4d5f0c9b7e2a1d8f6c4b3a9e0d
```

Bước 2: Tạo file cấu hình /etc/default/rustfs

Nội dung
```

# ==========================================
# RUSTFS ROOT CREDENTIALS
# ==========================================

RUSTFS_ACCESS_KEY=ASIMRUSTFSROOT01
RUSTFS_SECRET_KEY=THAY_BANG_SECRET_KEY_DA_TAO

# ==========================================
# STORAGE CONFIGURATION
# ==========================================

RUSTFS_VOLUMES="/backup/rustfs/data"

# ==========================================
# NETWORK CONFIGURATION
# ==========================================

RUSTFS_ADDRESS=":9000"

RUSTFS_CONSOLE_ENABLE=true

RUSTFS_CONSOLE_ADDRESS=":9001"

# ==========================================
# LOG CONFIGURATION
# ==========================================

RUSTFS_OBS_LOGGER_LEVEL=error

RUSTFS_OBS_LOG_DIRECTORY="/var/log/rustfs/"
```

Ý nghĩa:
|Biến|Chức năng|
|---|---|
|RUSTFS_ACCESS_KEY|	Root Access Key|
|RUSTFS_SECRET_KEY|Root Secret Key|
|RUSTFS_VOLUMES|Đường dẫn lưu dữ liệu|
|RUSTFS_ADDRESS|S3 API|
|RUSTFS_CONSOLE_ADDRESS|Web Console|
|RUSTFS_CONSOLE_ENABLE|Bật giao diện quản trị|
|RUSTFS_OBS_LOG_DIRECTORY|Thư mục log|

Phân quyền:
```
chown root:rustfs /etc/default/rustfs
chmod 640 /etc/default/rustfs
```

Bước 3: Tạo systemd service /etc/systemd/system/rustfs.service

Nội dung
```

[Unit]
Description=RustFS Object Storage Server
Documentation=https://docs.rustfs.com/
After=network-online.target
Wants=network-online.target
RequiresMountsFor=/backup
ConditionPathIsMountPoint=/backup

[Service]
Type=notify
NotifyAccess=main

User=rustfs
Group=rustfs

WorkingDirectory=/usr/local

EnvironmentFile=-/etc/default/rustfs

ExecStart=/usr/local/bin/rustfs ${RUSTFS_VOLUMES}

LimitNOFILE=1048576
LimitNPROC=32768
TasksMax=infinity

Restart=always
RestartSec=10s

NoNewPrivileges=true
PrivateTmp=true
ProtectClock=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
RestrictSUIDSGID=true
RestrictRealtime=true

StandardOutput=append:/var/log/rustfs/rustfs.log
StandardError=append:/var/log/rustfs/rustfs-err.log

[Install]
WantedBy=multi-user.target
```

Giải thích một số cấu hình quan trọng:
- RequiresMountsFor=/backup: yêu cầu systemd đưa mount /backup vào dependency của service.
- ConditionPathIsMountPoint=/backup: không khởi chạy RustFS nếu /backup không phải mount point.
- User=rustfs: chạy service bằng tài khoản riêng.
- Restart=always: tự khởi động lại nếu tiến trình dừng bất thường.

Bước 4. Khởi động RustFS
```
systemctl daemon-reload
systemctl enable rustfs
systemctl start rustfs
```

Kiểm tra health
```
ss -lntp | grep -E ':9000|:9001'
curl -i http://127.0.0.1:9000/health
journalctl -u rustfs -n 100 --no-pager
```

4. Đăng hập giao diện Web Console

Truy cập trang quản trị: `http://10.0.1.154:9001/`

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/998b8c9b-c68a-4fbd-ab2d-01bb365a7f68" />

Sau khi đăng nhập thành công, bạn sẽ được chuyển đến màn hình quản lý:
- Buckets
- Objects
- Identity/IAM
- Users
- Policies
- Access Keys.

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/d64f2263-6989-4e23-9ceb-39bfcaa3a36f" />

5. Tạo Bucket trên RustFS

<img width="1920" height="945" alt="image" src="https://github.com/user-attachments/assets/1ff73691-f8e4-4672-a0d5-d0c2ed9c8a72" />

6. Tạo IAM Policy riêng cho từng Bucket

Tên policy: `policy-app01`

Nội dung JSON:
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListApp01Bucket",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetBucketLocation",
        "s3:ListBucketMultipartUploads"
      ],
      "Resource": [
        "arn:aws:s3:::bucket-app01"
      ]
    },
    {
      "Sid": "ManageApp01Objects",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:AbortMultipartUpload",
        "s3:ListMultipartUploadParts"
      ],
      "Resource": [
        "arn:aws:s3:::bucket-app01/*"
      ]
    }
  ]
}
```

Quyền được cấp:
- List Bucket.
- Upload Object.
- Download Object.
- Delete Object.
- Quản lý multipart upload.

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/11138734-95c3-4374-b146-e45f8da47c57" />

7. Tạo IAM User và Access Key/Secret Key tương ứng

Bạn cần phân biệt Tạo người dùng & tạo Khóa truy cập:
- Tạo Policy -> Tạo Người dùng (kèm Khóa truy cập nếu cần): Chọn cách này cho môi trường production hoặc khi có nhiều ứng dụng/dịch vụ (ví dụ app A, app B, backup job) cần cô lập quyền trên từng bucket.
- Tạo nhanh ở Khóa truy cập: Chọn cách này khi test nhanh, thao tác cá nhân hoặc dùng chung quyền với tài khoản đang đăng nhập mà chưa cần tạo thêm danh tính user riêng.

<img width="1920" height="945" alt="image" src="https://github.com/user-attachments/assets/bfe94cde-1146-4fe5-8117-abfb33f68ff7" />

8. Kiểm tra và upload file thử

Dùng AWS CLI
```
export AWS_ACCESS_KEY_ID="APP01ACCESSKEY"
export AWS_SECRET_ACCESS_KEY="APP01_SECRET_KEY"
export AWS_DEFAULT_REGION="us-east-1"
```

Upload file
```
echo "Test RustFS App01" > test-app01.txt

aws --endpoint-url http://SERVER_IP:9000 \
    s3 cp test-app01.txt s3://bucket-app01/

anhle4@anhle4-2:/mnt/c/Users/anhle4/Downloads$ aws --endpoint-url http://10.0.1.154:9000 \
    s3 cp test-app01.txt s3://bk-db-tclinic/
upload: ./test-app01.txt to s3://bk-db-tclinic/test-app01.txt
```

Download file:
```
aws --endpoint-url http://SERVER_IP:9000 \
    s3 cp s3://bucket-app01/test-app01.txt ./download-app01.txt
```

Thử truy cập Bucket App02:
```
aws --endpoint-url http://SERVER_IP:9000 \
    s3 ls s3://bucket-app02
```

Kết quả mong đợi: AccessDenied.
