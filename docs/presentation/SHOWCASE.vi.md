<p align="center"><img src="images/banner-vi.png" alt="HiTechCloud Máy chủ riêng cho HostBill"></p>

# Showcase: HiTechCloud Máy chủ riêng cho HostBill

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Bán và quản lý Máy chủ riêng của HiTechCloud ngay trong HostBill.

Tải về: [PowerPoint](hitechcloud-hostbill-dedicated-vi.pptx) · [PDF](hitechcloud-hostbill-dedicated-vi.pdf)

## Bán máy chủ vật lý như mọi gói dịch vụ khác

| Trước đây | Với dự án này |
| --- | --- |
| Đơn máy chủ vật lý phải gõ lại bằng tay ở cổng nhà cung cấp | Create tự đặt đơn và trả bằng số dư của bạn |
| Thanh toán lỗi dễ thành đặt trùng đơn | Chạy lại Create chỉ trả hoá đơn còn mở |
| Muốn tắt bật nguồn phải gửi ticket và chờ kỹ thuật | Nguồn, cài lại, cứu hộ và cổng PDU nằm ở trang dịch vụ |

## Module HostBill làm được gì

<img src="images/features-vi.png" alt="Đặt đơn tự động; Nguồn và cổng PDU; Cài lại và cứu hộ; Gia hạn; Tạm ngưng kèm tắt máy; Thao tác được bảo vệ">

## Từ hoá đơn đã trả đến máy chủ vật lý

<img src="images/flow-vi.png" alt="Kích hoạt tài khoản → Gửi đơn → Trả bằng số dư → Bàn giao máy chủ">

## Các tệp và plugin cần có

| Thành phần | Nhiệm vụ |
| --- | --- |
| class.hitechcloud_dedicated.php | Module Hosting: các hàm vòng đời và option sản phẩm |
| lib/DedicatedGroup.php | Thao tác và từ khoá nhận sản phẩm của nhóm này |
| user/ + templates/clientarea/ | Controller và giao diện của widget HiTechCloud ở trang dịch vụ |
| hitechcloud-hostbill-core | Plugin bắt buộc: thông tin đăng nhập, HTTP client, nhập sản phẩm, đồng bộ cron, nhật ký API |

## Cài lên HostBill

1. Cài và cấu hình hitechcloud-hostbill-core
2. Giải nén vào thư mục gốc HostBill, kích hoạt hitechcloud_dedicated
3. Thêm App connection rồi bấm Test connection
4. Nhập sản phẩm của nhóm này từ plugin lõi

```bash
unzip hitechcloud-hostbill-dedicated-<version>.zip \
  -d /path/to/hostbill

# Settings > Modules > Hosting Modules
#   activate hitechcloud_dedicated
# Settings > Apps > add connection
#   host: ote.hitechcloud.vn (test)
#   password: API token (empty = core token)
```

## Cần kiểm tra trước khi bán

- **Bắt buộc có plugin lõi.** Cài hitechcloud-hostbill-core trước: HostBill chạy PHP 8.1 đến 8.4
- **Terminate là yêu cầu huỷ.** Yêu cầu huỷ được gửi đi, cuối kỳ hoặc ngay, và được báo là đã gửi yêu cầu
- **Chưa có nút ở trang quản trị.** Thao tác nằm ở widget trang khách. Trang tài khoản phía quản trị mới chỉ hiện liên kết dịch vụ
- **Tắt máy là tuỳ chọn.** Nếu On suspend = local thì máy vẫn chạy và tính tiền; chọn poweroff để tắt máy

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-hostbill-dedicated-vi.pdf)
