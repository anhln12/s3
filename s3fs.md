# Hướng dẫn mount S3 bucket trên CentOS và Ubuntu sử dụng S3FS

<img width="498" height="210" alt="image" src="https://github.com/user-attachments/assets/f7476e8f-7126-40c4-bfbc-75f1583e1009" />

S3FS là một  FUSE (File System in User Space) sẽ mount S3 như một hệ thống file cục bộ trên máy tính.

Các tính năng chính của S3FS:
- Có khả năng tương thích với các dịch vụ lưu trữ object cloud dựa trên S3 protocol như Swift Openstack, Google Cloud Storage, Amazon S3
- Hỗ trợ các file lớn thông qua upload multi-part
- Đổi tên thông qua bản sao phía server
- Toàn vẹn dữ liệu với MD5
- Caching metadata trên memory
- Caching dữ liệu trên local disk
- Xác thực qua signature version 2 và 4

Install S3FS

On Ubuntu
```
apt-get install s3fs
```

On Centos/RHEL
```
yum install epel-release
yum install s3fs-fuse
```

Cài từ source tar
```
sudo yum groupinstall -y "Development Tools"

sudo yum install -y gcc gcc-c++ automake autoconf libtool \
    fuse-devel libcurl-devel libxml2-devel openssl-devel \
    git wget tar make

wget https://github.com/s3fs-fuse/s3fs-fuse/archive/refs/tags/v1.94.tar.gz -O s3fs-fuse-1.94.tar.gz
tar -xzf s3fs-fuse-1.94.tar.gz
cd s3fs-fuse-1.94
./autogen.sh
./configure
make
sudo make install
s3fs --version
```

Cấu hình credential

Tạo file /etc/passwd-s3fs
```
echo "AWS_ACCESS_KEY_ID:AWS_SECRET_ACCESS_KEY" | sudo tee /etc/passwd-s3fs
sudo chmod 600 /etc/passwd-s3fs
```

Mount S3

Tạo thư mục mount
```
mkdir /mnt/s3
```

Mount bucket
```
s3fs mybucket /mnt/s3 -o passwd_file=/etc/passwd-s3fs -o url=https://s3.amazonaws.com -o use_path_request_style
```

Tự động mount khi reboot (optional)
```
s3fs#mybucket /mnt/s3 fuse _netdev,allow_other,use_path_request_style,url=https://s3.amazonaws.com,passwd_file=/etc/passwd-s3fs 0 0
```


Script install
install_s3fs.sh
```
#!/bin/bash
#
# Script: install_s3fs.sh
# Mục tiêu: Tự động build & cài s3fs-fuse từ source trên CentOS
#

set -e

S3FS_VERSION="1.94"
S3FS_TAR="s3fs-fuse-${S3FS_VERSION}.tar.gz"
S3FS_URL="https://github.com/s3fs-fuse/s3fs-fuse/archive/refs/tags/v${S3FS_VERSION}.tar.gz"

echo "=== Cài dependencies ==="
sudo yum groupinstall -y "Development Tools"
sudo yum install -y gcc gcc-c++ automake autoconf libtool \
    fuse-devel libcurl-devel libxml2-devel openssl-devel wget tar make

echo "=== Tải source s3fs-fuse v${S3FS_VERSION} ==="
wget -O ${S3FS_TAR} ${S3FS_URL}
tar -xzf ${S3FS_TAR}
cd s3fs-fuse-${S3FS_VERSION}

echo "=== Build s3fs-fuse ==="
./autogen.sh
./configure
make -j$(nproc)
sudo make install

echo "=== Kiểm tra phiên bản ==="
s3fs --version

echo "=== Cấu hình credential file /etc/passwd-s3fs ==="
if [ ! -f /etc/passwd-s3fs ]; then
    echo "AWS_ACCESS_KEY_ID:AWS_SECRET_ACCESS_KEY" | sudo tee /etc/passwd-s3fs > /dev/null
    sudo chmod 600 /etc/passwd-s3fs
    echo "⚠️  Vui lòng sửa file /etc/passwd-s3fs để thay bằng key thật!"
else
    echo "File /etc/passwd-s3fs đã tồn tại, bỏ qua."
fi

echo "=== Hoàn tất cài đặt s3fs-fuse v${S3FS_VERSION} ==="
echo "Bạn có thể mount thử bằng:"
echo "  sudo mkdir -p /mnt/s3"
echo "  s3fs mybucket /mnt/s3 -o passwd_file=/etc/passwd-s3fs -o url=https://s3.amazonaws.com -o use_path_request_style"
```
