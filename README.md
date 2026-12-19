# Report-nas

Repo này chứa các tệp metadata lịch tự động phục vụ cho website cá nhân.

## Cấu trúc dữ liệu
- `github.json`: Dữ liệu được cập nhật tự động bởi GitHub Actions (`.github/workflows/schedules.yml`) vào các phút 7, 27, 47 mỗi giờ.
- `nas.json`: Dữ liệu được đẩy lên từ NAS thông qua `systemd timer`.

## Lưu ý
- Repo này **không** chứa các thông tin nhạy cảm như secret, command hoặc log.
- Dữ liệu được cung cấp công khai tại: `https://raw.githubusercontent.com/hunghvt-cyber/Report-nas/main/`
