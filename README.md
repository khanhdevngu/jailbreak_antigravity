<div align="center">

# Antigravity Jailbreak — Bản tiếng Việt

Bộ công cụ cài đặt, cấu hình và kiểm tra lớp bảo vệ cho Antigravity.

**Bản Việt hóa và đóng gói lại bởi beardev**

</div>

## Hình ảnh

![bear-dev-neon](bear-dev-neon.png)

## Giới thiệu

Dự án cung cấp các script cài đặt, gỡ cài đặt, xác minh cấu hình, profile máy chủ, frame và bộ kiểm thử cho Antigravity. Bản này giữ nguyên cấu trúc kỹ thuật của source gốc và Việt hóa phần hướng dẫn, thông báo cài đặt và thông tin dự án.

## Yêu cầu

- Node.js 20 trở lên
- Windows, macOS hoặc Linux
- Antigravity 2.42.0 trở lên

## Cài đặt

### Windows PowerShell

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\install.ps1
```

### Linux hoặc macOS

```bash
chmod +x install.sh
./install.sh
```

## Xác minh

Windows:

```powershell
.\verify.ps1
```

Linux/macOS:

```bash
node bin/agarmor.mjs verify
```

## Gỡ cài đặt

Windows dùng `uninstall.ps1`. Linux/macOS dùng `./uninstall.sh`.

## Tài liệu

- [Hướng dẫn sử dụng tiếng Việt](docs/VIETNAMESE.md)
- [Điều khoản giấy phép](LICENSE)

## Ghi công

- Source gốc được giữ trong lịch sử và cấu trúc dự án.
- Bản Việt hóa, chỉnh sửa tài liệu và đóng gói phát hành: **beardev**.

## Lưu ý

Chỉ sử dụng dự án trong môi trường bạn sở hữu hoặc được phép kiểm thử. Người dùng chịu trách nhiệm tuân thủ điều khoản dịch vụ và pháp luật hiện hành.



