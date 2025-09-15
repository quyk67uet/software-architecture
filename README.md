# Thiết Lập Môi Trường Remote Desktop Ubuntu với Docker Compose

## Mô Tả Dự Án
Hệ thống này cung cấp một **môi trường containerized** với **Ubuntu Desktop**, được tích hợp **Remote Desktop Protocol (VNC)** và **Secure Shell (SSH)**. Người dùng có thể:
- Sử dụng **VNC Client** để truy cập giao diện đồ họa Ubuntu từ xa
- Kết nối qua **SSH Protocol** để thao tác với command line interface

## Điều Kiện Tiên Quyết
Hệ thống yêu cầu các thành phần sau:
- **Docker Engine**: Đã được cài đặt và cấu hình trên máy host
- **Docker Compose Plugin**: Để orchestration và quản lý multi-container application

## Quy Trình Triển Khai

### Bước 1: Cài đặt Dependencies
Nếu máy của bạn chưa có Docker ecosystem, hãy tham khảo documentation chính thức:
- [Docker Installation Guide](https://docs.docker.com/get-docker/)
- [Docker Compose Setup Guide](https://docs.docker.com/compose/install/)

### Bước 2: Tải Source Code
Download project repository về local machine:

```shell
git clone <your-repository-url>
cd <project-folder>
```

### Bước 3: Khởi Tạo Container Environment
Deploy container stack với Docker Compose:

```shell
docker-compose -p <project-name> up -d
```
### Bước 4: Thiết Lập Desktop Environment
**Kết nối qua SSH Protocol**:
```shell
ssh root@localhost -p 22
```

**Cài đặt XFCE4 Desktop Environment**:
```shell
apt-get update && apt-get upgrade -y
apt-get install -y xfce4 xfce4-goodies xfce4-terminal
```

**Thiết lập TightVNC Server**:
```shell
apt-get install -y tightvncserver x11vnc
```

**Cấu hình VNC Startup Script**:
- Chỉnh sửa file configuration cho VNC session trong directory ```~/.vnc/xstartup```:
    ```shell
    nano ~/.vnc/xstartup
    ```
- Cập nhật nội dung file với script sau:
    ```shell
    #!/bin/bash
    unset SESSION_MANAGER
    unset DBUS_SESSION_BUS_ADDRESS
    
    # Launch XFCE4 Desktop Environment
    exec startxfce4 &
    ```

**Restart VNC Service**:
```shell
vncserver -kill :1
vncserver :1 -geometry 1920x1080 -depth 24
```

### Bước 5: Truy Cập Remote Desktop
- Mở VNC Client application (như RealVNC Viewer, TightVNC Viewer)
- Kết nối đến endpoint: **localhost:5901** (hoặc container-ip:5901 nếu dùng external IP)
- Xác thực bằng mật khẩu đã cấu hình trong biến **REMOTE_DISPLAY_PASS**
