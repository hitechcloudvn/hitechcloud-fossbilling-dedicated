<p align="center"><img src="images/banner-vi.png" alt="HiTechCloud Máy chủ riêng cho FOSSBilling"></p>

# Showcase: HiTechCloud Máy chủ riêng cho FOSSBilling

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Loại sản phẩm FOSSBilling giao Máy chủ riêng của HiTechCloud khi kích hoạt đơn.

Tải về: [PowerPoint](hitechcloud-fossbilling-dedicated-vi.pptx) · [PDF](hitechcloud-fossbilling-dedicated-vi.pdf)

## Bán máy chủ vật lý như mọi gói dịch vụ khác

| Trước đây | Với dự án này |
| --- | --- |
| Đơn máy chủ vật lý phải gõ lại bằng tay ở cổng nhà cung cấp | Bước kích hoạt tự đặt đơn và trả bằng số dư của bạn |
| Thanh toán lỗi dễ thành đặt trùng đơn | Chạy lại chỉ trả hoá đơn còn mở, không đặt lần hai |
| Muốn tắt bật nguồn phải gửi ticket và chờ kỹ thuật | Nút bật nguồn, tắt nguồn, khởi động lại ở trang khách |

## Module FOSSBilling làm được gì

<img src="images/features-vi.png" alt="Đặt đơn khi kích hoạt; Nguồn máy chủ; Gia hạn; Nhập sản phẩm; Tạm ngưng bằng nguồn; Huỷ và xoá">

## Từ hoá đơn đã trả đến máy chủ vật lý

<img src="images/flow-vi.png" alt="Kích hoạt đơn → Gửi đơn → Trả bằng số dư → Bàn giao máy chủ">

## Bên trong module FOSSBilling

| Thành phần | Nhiệm vụ |
| --- | --- |
| Service.php | Lớp loại sản phẩm, dựa trên BaseService của lõi |
| Api/Admin.php | Kiểm tra kết nối, nhập sản phẩm, thông tin, thao tác, đổi gói |
| Api/Client.php | Thông tin và thao tác; khách chỉ truy cập được đơn của mình |
| templates/ | Trang Twig cho cài đặt, cấu hình sản phẩm, trang quản trị và trang khách |
| manifest.json | Tên, phiên bản và yêu cầu của extension |

## Cài lên FOSSBilling

1. Giải nén zip phát hành vào modules/
2. Kích hoạt HiTechCloud Dedicated Server & Colocation trong Extensions
3. Đặt OTE sandbox, token, markup rồi bấm Test connection
4. Nhập sản phẩm, soát lại rồi bật những gì bạn bán

```bash
cd /path/to/fossbilling
unzip hitechcloud-fossbilling-dedicated-vX.Y.Z.zip \
  -d modules/

# Admin > Extensions > activate
#   HiTechCloud Dedicated Server & Colocation
# module settings: OTE sandbox, token, markup
# Test connection, then Import products
```

## Cần kiểm tra trước khi bán

- **Chưa cài thử vào FOSSBilling.** Lời gọi API đã chạy trên OTE. Module Cloud Server sinh từ cùng lõi đã thử trên FOSSBilling 0.8.9
- **Yêu cầu.** FOSSBilling 0.8.x, PHP 8.3+, tài khoản HiTechCloud có token cá nhân và đủ số dư
- **Đổi gói qua API.** FOSSBilling không có hook nâng cấp: gọi phương thức change_package trong admin API của module
- **Tắt nguồn không phải huỷ.** Máy tạm ngưng chỉ bị tắt nguồn, vẫn tính tiền vào tài khoản HiTechCloud cho đến khi bạn huỷ

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-fossbilling-dedicated-vi.pdf)
