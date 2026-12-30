<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="HiTechCloud Chứng chỉ SSL cho HostBill: Bán và quản lý Chứng chỉ SSL của HiTechCloud ngay trong HostBill"></p>

# HiTechCloud Chứng chỉ SSL cho HostBill

[English](README.md) · **Tiếng Việt**

Module Hosting HostBill `hitechcloud_ssl` kèm widget ở trang khách, dành cho đại lý HiTechCloud. Phạm vi gồm chứng chỉ SSL/TLS, làm việc qua User API công khai của [my.hitechcloud.vn](https://my.hitechcloud.vn). Thông tin đăng nhập, HTTP client, nhập sản phẩm và đồng bộ cron nằm ở plugin lõi [hitechcloud-hostbill-core](https://github.com/hitechcloudvn/hitechcloud-hostbill-core), cần cài trước.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hitechcloud-hostbill-ssl-vi.pptx), [PDF](docs/presentation/hitechcloud-hostbill-ssl-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Module HostBill làm được gì: Đặt đơn chứng chỉ; Đặt kèm CSR; Xác thực và tải về; Gia hạn; Tạm ngưng rõ ràng; Thao tác được bảo vệ"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Kích hoạt tài khoản → Gửi đơn → Trả bằng số dư → Đã đặt chứng chỉ"></p>

## Ánh xạ hàm

| Hàm HostBill | Việc xảy ra ở upstream |
|---|---|
| Create | `POST /certificate/order` (CSR, email duyệt và phần mềm máy chủ lấy từ các trường form bên dưới, số năm theo chu kỳ), trả hoá đơn bằng số dư; mã dịch vụ upstream lưu ở chi tiết tài khoản "HiTechCloud service ID". Chạy lại sau khi thanh toán lỗi chỉ trả đúng hoá đơn cũ, không đặt đơn thứ hai |
| Suspend | User API không có tạm ngưng cho loại dịch vụ này: tạm ngưng chỉ ở HostBill và module ghi rõ điều đó vào ghi chú dịch vụ. |
| Unsuspend | Đảo lại việc tạm ngưng đã làm |
| Terminate | `POST /service/{id}/cancel`: gửi yêu cầu huỷ (cuối kỳ hoặc ngay, option "On terminate"), báo là đã gửi yêu cầu |
| Renewal | `POST /service/{id}/renew`, trả bằng số dư, khi HostBill gia hạn tài khoản |
| ChangePackage | Chỉ khi `GET /service/{id}/upgrade` có sản phẩm mới; nếu không thì báo lỗi rõ ràng |
| testConnection | `GET /details` bằng token của App connection |
| Trang khách | Widget "HiTechCloud" ở trang dịch vụ: thông tin upstream (không hiển thị bí mật) và các thao tác bên dưới, có kiểm security token của HostBill |

Muốn liên kết dịch vụ upstream có sẵn: gõ mã vào chi tiết tài khoản "HiTechCloud service ID".

Sản phẩm SSL cần các trường form HostBill có biến `csr` (bắt buộc, dạng PEM), `approver_email` và `server_software`; thiếu CSR thì đơn bị từ chối.

## Thao tác dịch vụ

Thao tác chỉ hiện khi `GET /service/{id}/methods` của dịch vụ đó có route tương ứng.

| Khoá | Thao tác | Ai dùng | Route upstream |
|---|---|---|---|
| `refresh_status` | Cập nhật trạng thái | khách | `GET /service/@id/webnic_ssl_v3/status` hoặc `GET /service/@id/webnic_ssl/status` hoặc `GET /service/@id/daousign_ssl_v2/status` hoặc `GET /service/@id/daousign_ssl/status` |
| `download` | Tải chứng chỉ | khách | `GET /service/@id/webnic_ssl_v3/certificate` hoặc `GET /service/@id/webnic_ssl/certificate` hoặc `GET /service/@id/daousign_ssl_v2/certificate` hoặc `GET /service/@id/daousign_ssl/certificate` hoặc `GET /certificate/@id/crt` |
| `change_dcv` | Đổi cách xác thực tên miền | khách | `POST /service/@id/webnic_ssl/change-dcv-method` |
| `resend_approver` | Gửi lại email duyệt | khách | `POST /service/@id/webnic_ssl/resend-approver-email` |

## Cài đặt

1. Cài và cấu hình [hitechcloud-hostbill-core](https://github.com/hitechcloudvn/hitechcloud-hostbill-core) trước.
2. Giải nén `hitechcloud-hostbill-ssl-<version>.zip` vào thư mục gốc HostBill (`includes/modules/Hosting/hitechcloud_ssl`).
3. Settings → Modules → Hosting Modules → kích hoạt **hitechcloud_ssl**.
4. Settings → Apps → thêm kết nối loại đó: hostname `api.hitechcloud.vn` hoặc
   `ote.hitechcloud.vn`, mật khẩu = token (để trống = token của plugin lõi). Bấm Test connection.
5. Extras → HiTechCloud Reseller → Import sản phẩm của nhóm này (nhận theo từ khoá: ssl, certificate, chứng chỉ),
   hoặc tự tạo sản phẩm với module `hitechcloud_ssl` và điền "Upstream product ID".

## Option sản phẩm

| Option | Ý nghĩa |
|---|---|
| Upstream product ID | Mã sản phẩm HiTechCloud |
| Upstream billing cycle | `auto` = theo chu kỳ tài khoản, hoặc cố định chu kỳ upstream |
| On suspend | `local` hoặc `poweroff` (chỉ khi dịch vụ hỗ trợ) |
| On terminate | `end` hoặc `immediate` |
| Pay upstream invoices from credit | Trả hoá đơn upstream bằng số dư |
| Client actions | Hiện thao tác cho khách |
| Configurable option map | `biến option=mã custom field upstream`, các cặp cách nhau bằng `;` |

## Phát triển

`git clone https://github.com/hitechcloudvn/hitechcloud-hostbill-core core && composer install --working-dir=core`,
rồi chạy `core/includes/modules/Other/hitechcloud_reseller/vendor/bin/phpunit`.

## Giấy phép

MIT, xem [LICENSE](LICENSE).

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.md)
