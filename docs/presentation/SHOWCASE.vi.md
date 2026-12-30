<p align="center"><img src="images/banner-vi.png" alt="HiTechCloud Chứng chỉ SSL cho HostBill"></p>

# Showcase: HiTechCloud Chứng chỉ SSL cho HostBill

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Bán và quản lý Chứng chỉ SSL của HiTechCloud ngay trong HostBill.

Tải về: [PowerPoint](hitechcloud-hostbill-ssl-vi.pptx) · [PDF](hitechcloud-hostbill-ssl-vi.pdf)

## Bán, gia hạn, tính tiền chứng chỉ ở một nơi

| Trước đây | Với dự án này |
| --- | --- |
| Chứng chỉ đặt bằng tay, đến hạn lại dễ quên gia hạn | Create tự đặt đơn và trả bằng số dư của bạn |
| Thanh toán lỗi dễ thành đặt trùng đơn | Chạy lại Create chỉ trả hoá đơn còn mở |
| Khách phải hỏi hỗ trợ xem chứng chỉ đã cấp chưa | Trạng thái xác thực và nút tải chứng chỉ ở trang dịch vụ |
| Bảng báo đã tạm ngưng nhưng dịch vụ vẫn chạy mà không ai biết | Ghi chú hoặc thông báo lỗi nêu rõ dịch vụ vẫn chạy và tính tiền |

## Module HostBill làm được gì

<img src="images/features-vi.png" alt="Đặt đơn chứng chỉ; Đặt kèm CSR; Xác thực và tải về; Gia hạn; Tạm ngưng rõ ràng; Thao tác được bảo vệ">

## Từ hoá đơn đã trả đến đơn chứng chỉ

<img src="images/flow-vi.png" alt="Kích hoạt tài khoản → Gửi đơn → Trả bằng số dư → Đã đặt chứng chỉ">

## Các tệp và plugin cần có

| Thành phần | Nhiệm vụ |
| --- | --- |
| class.hitechcloud_ssl.php | Module Hosting: các hàm vòng đời và option sản phẩm |
| lib/SslGroup.php | Thao tác và từ khoá nhận sản phẩm của nhóm này |
| user/ + templates/clientarea/ | Controller và giao diện của widget HiTechCloud ở trang dịch vụ |
| hitechcloud-hostbill-core | Plugin bắt buộc: thông tin đăng nhập, HTTP client, nhập sản phẩm, đồng bộ cron, nhật ký API |

## Cài lên HostBill

1. Cài và cấu hình hitechcloud-hostbill-core
2. Giải nén vào thư mục gốc HostBill, kích hoạt hitechcloud_ssl
3. Thêm App connection rồi bấm Test connection
4. Nhập sản phẩm của nhóm này từ plugin lõi

```bash
unzip hitechcloud-hostbill-ssl-<version>.zip \
  -d /path/to/hostbill

# Settings > Modules > Hosting Modules
#   activate hitechcloud_ssl
# Settings > Apps > add connection
#   host: ote.hitechcloud.vn (test)
#   password: API token (empty = core token)
```

## Kiểm những điều này trước khi bán

- **Bắt buộc có plugin lõi.** Cài hitechcloud-hostbill-core trước: HostBill chạy PHP 8.1 đến 8.4
- **Terminate là yêu cầu huỷ.** Yêu cầu huỷ được gửi đi, cuối kỳ hoặc ngay, và được báo là đã gửi yêu cầu
- **Chưa có nút ở trang quản trị.** Thao tác nằm ở widget trang khách. Trang tài khoản phía quản trị mới chỉ hiện liên kết dịch vụ
- **Bắt buộc có CSR.** Thêm trường form có biến csr, approver_email, server_software; thiếu CSR thì đơn bị từ chối

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-hostbill-ssl-vi.pdf)
