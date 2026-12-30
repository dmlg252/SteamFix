# SteamFix

Công cụ nhỏ chạy ở khay hệ thống, giúp Steam đăng nhập và mở được cửa hàng / cộng đồng khi nhà mạng chặn. Không phải VPN, không đụng vào file game hay dữ liệu trận đấu.

## Tải và chạy
1. Vào mục **Releases**, tải `SteamFix.exe`.
2. Để file trong một thư mục riêng mà bạn ghi được (ví dụ `D:\SteamFix`), không để trong `Program Files`.
3. Mở file, bấm **Yes** ở hộp xin quyền quản trị (nếu hiện). Steam có thể tự khởi động lại.

Cần Windows 10/11 (đã thử trên Windows 11).

## Menu (chuột phải icon hình khiên)
- **Mở Apex**
- **Sửa DNS** / **Trả DNS về như cũ**
- **Mở cùng Windows**
- **Thoát**

## Công cụ thay đổi gì trên máy
- DNS của card mạng thành `1.1.1.1`, `8.8.8.8` và bản IPv6 của hai máy chủ đó (chỉ khi DNS hiện tại không tìm được máy chủ Steam). **Thoát không tự trả lại DNS**, hãy chọn "Trả DNS về như cũ".
- Cấu hình proxy tự động của Windows, chỉ cho tên miền Steam. Trả lại khi Thoát.
- "Mở cùng Windows": một dòng trong `HKCU\...\Run`.
- Vài file `.txt` / `.log` cạnh file exe để lưu cài đặt cũ.

## Gỡ
Chọn "Trả DNS về như cũ", bỏ tick "Mở cùng Windows", **Thoát**, rồi xoá thư mục.

## Lưu ý
- File chưa ký số nên Windows SmartScreen hoặc phần mềm diệt virus có thể cảnh báo.
- Nhà mạng đổi cách chặn thì công cụ có thể không còn tác dụng.
- Không liên quan đến Valve, Steam hay EA. Bạn tự chịu trách nhiệm khi sử dụng.
