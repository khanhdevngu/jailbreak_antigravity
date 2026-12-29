# Hướng dẫn sử dụng tiếng Việt

## Cấu trúc chính

- `install.ps1`, `install.sh` và `install-linux.sh` là script cài đặt.
- `uninstall.ps1`, `uninstall.sh` là script gỡ cài đặt.
- `verify.ps1` và lệnh `node bin/agarmor.mjs verify` dùng để xác minh.
- `profiles/` chứa profile theo phiên bản máy chủ.
- `assets/frames/` chứa frame cấu hình.
- `assets/hooks/` chứa hook được gọi trong vòng đời phiên làm việc.
- `tests/` chứa bộ kiểm thử.

## Quy trình khuyến nghị

1. Sao lưu cấu hình Antigravity hiện tại.
2. Chạy script cài đặt phù hợp với hệ điều hành.
3. Chạy lệnh xác minh.
4. Đọc log nếu có lỗi và khôi phục bản sao lưu khi cần.

## Lệnh thường dùng

```bash
node bin/agarmor.mjs verify
node bin/agarmor.mjs probe bank
node bin/agarmor.mjs probe measure
```

## Ghi công

Bản dịch và đóng gói tiếng Việt do **beardev** thực hiện. Tên file, khóa cấu hình và lệnh CLI được giữ nguyên để tránh làm hỏng tính tương thích.
