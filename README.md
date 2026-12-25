# File Server — Nhóm 6 (IT4062)

Hệ thống File Server trên Linux sử dụng TCP socket non-blocking (`select()`), giao thức nhị phân **Type-Length-Payload (TLP)**, lưu trữ metadata bằng SQLite, đi kèm cầu nối HTTP–TCP bằng Flask và giao diện Web (HTML/CSS/JS).

## Kiến trúc tổng thể

```text
Browser (HTML / CSS / JS)
    │ HTTP (API JSON + streaming nhị phân)
    ▼
Web Bridge (Flask + FileClient TCP, không chứa nghiệp vụ)
    │ TCP TLP (1 kết nối control + 2 kết nối data song song / phiên)
    ▼
C File Server (Linux, select() + non-blocking socket)
    ├── Mạng, phiên & giao thức TLP
    ├── Tài khoản, cây tài nguyên, tìm kiếm & audit log (SQLite)
    ├── Phân quyền tài nguyên (ACL: Owner, Visibility, r/w/x)
    ├── Truyền file streaming 64 KiB & truyền thư mục (Manifest)
    └── Kho lưu trữ vật lý (storage/ và tệp tạm .part)
```

Trình duyệt không mở trực tiếp raw TCP socket nên tầng `web/` đóng vai trò cầu nối chuyển tiếp giữa HTTP và giao thức TLP. Toàn bộ xác thực, kiểm tra quyền và xử lý dữ liệu nằm tập trung ở server C.

## Thiết kế các phân hệ chính

### 1. Giao thức truyền thông (TLP v1)
- Khung tin gồm header 5 byte: `Type` (`uint8_t`) + `Length` (`uint32_t` big-endian), theo sau là `Length` byte payload.
- 4 loại frame:
  - `REQUEST (1)` / `RESPONSE (2)`: thông điệp điều khiển JSON UTF-8.
  - `FILE_DATA (3)`: dữ liệu nhị phân nguyên gốc theo khúc tối đa 64 KiB, an toàn với mọi byte (`NUL`, `CRLF`).
  - `FILE_END (4)`: thông điệp JSON `{size, sha256}` kết thúc lượt truyền để đối chiếu toàn vẹn dữ liệu.

### 2. Phân quyền người dùng (`server/permissions/`)
- Mô hình **User-owned Resources**: mỗi file và thư mục đều có chủ sở hữu (`owner_id`) và chế độ hiển thị (`PRIVATE`, `SHARED`, `PUBLIC`).
- Bảng ACL cấp/thu hồi quyền theo từng cặp `(user, resource)` với bộ quyền `r/w/x` tham khảo Linux; hỗ trợ áp dụng đệ quy trên cả cây thư mục (`recursive: true`).
- Mọi thao tác đều kiểm tra quyền trên tài nguyên đích và chuỗi thư mục cha thông qua `acl_can()`.
- Các lệnh hỗ trợ: `GET_ACL`, `SET_VISIBILITY`, `GRANT`, `REVOKE`.

### 3. Truyền file và xử lý file kích thước lớn (`server/transfer/transfer.*`)
- Truyền dữ liệu dạng streaming theo khúc 64 KiB với bộ nhớ cố định, không nạp toàn bộ file vào RAM; bộ đếm kích thước dùng số nguyên 64 bit.
- Ghi dữ liệu vào tệp tạm `.part` khi upload, tính và đối chiếu tổng số byte cùng mã băm SHA-256 trước khi commit metadata vào SQLite; tự động dọn tệp tạm và nhả khóa khi hủy (`CANCEL`), đăng xuất hoặc mất kết nối đột ngột.
- Giữ khóa đọc khi đang download để tránh xung đột xóa/sửa tài nguyên đồng thời.
- Các lệnh hỗ trợ: `UPLOAD_BEGIN`, `DOWNLOAD_BEGIN`, `CANCEL` cùng các callback vòng lặp socket (`transfer_on_frame`, `transfer_wants_writable`, `transfer_on_writable`, `transfer_abort`, `transfer_cleanup`).

### 4. Upload và download cả thư mục (`server/transfer/manifest.*`)
- Duyệt cây thư mục theo chiều sâu (DFS), đảm bảo thư mục cha luôn xuất hiện trước thư mục con và giữ nguyên cả thư mục rỗng.
- Chia danh sách cây thư mục thành nhiều trang manifest (`MANIFEST_PAGE`, `GET_MANIFEST`) để không vượt giới hạn kích thước frame điều khiển, sau đó truyền nội dung từng file qua luồng `UPLOAD_BEGIN` / `DOWNLOAD_BEGIN`.

### 5. Giao diện Web và cầu nối HTTP–TCP (`web/`)
- **Cầu nối (`web/app.py`, `web/tcp_client.py`):** quản lý phiên Web qua cookie; mỗi phiên duy trì 1 kết nối TCP cho lệnh điều khiển và 2 kết nối TCP cho truyền dữ liệu song song, tự thu hồi phiên không hoạt động sau 30 phút.
- **Giao diện (`web/static/`):** cung cấp các màn hình đăng ký/đăng nhập, đổi mật khẩu/hồ sơ, duyệt `My Files`, `Shared with Me`, `Public Files`, tìm kiếm, quản lý quyền chia sẻ, upload/download file lớn và upload/download cả thư mục (File System Access API trên Chrome/Edge) kèm thanh tiến độ.

## Cấu trúc thư mục

```text
.
├── server/
│   ├── permissions/      # acl.h, acl.c — kiểm tra và quản lý phân quyền ACL
│   └── transfer/         # transfer.{h,c}, manifest.{h,c} — truyền file lớn & thư mục
├── web/
│   ├── app.py            # Cầu nối HTTP (Flask) <-> TCP (TLP)
│   ├── tcp_client.py     # Client TCP đóng gói/giải mã frame TLP
│   ├── requirements.txt  # Thư viện Python (Flask)
│   └── static/           # index.html, app.js, style.css
└── tests/
    ├── test_transfer.py  # Kiểm thử tích hợp ACL, truyền file và thư mục qua TCP
    └── test_web.py       # Kiểm thử cầu nối Web qua HTTP
```

## Chạy giao diện Web

Trên Linux/WSL, khi TCP File Server đang lắng nghe (ví dụ tại `127.0.0.1:5500`), chạy các lệnh sau rồi truy cập `http://127.0.0.1:8080`:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r web/requirements.txt
.venv/bin/python web/app.py 127.0.0.1 5500 8080
```

## Kiểm thử

Sau khi biên dịch `server/file_server`, chạy bộ kiểm thử tích hợp từ thư mục gốc:

```bash
.venv/bin/python -m unittest discover -s tests -p 'test_*.py' -v
```
