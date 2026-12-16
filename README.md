# BandNav 10

Ứng dụng dẫn đường thử nghiệm cho điện thoại Android và Xiaomi Smart Band 10. Hai thiết bị trao đổi chỉ dẫn và ảnh qua Mi Fitness. Không cần tài khoản GitHub để tải, không cần G Navigation hoặc gói Premium.

## Tải bản mới nhất

| Thiết bị | Tệp |
| --- | --- |
| Điện thoại Android | [Tải APK](https://github.com/pdt6153-lgtm/BandNav10/releases/latest/download/01_BandNav10.apk) |
| Mi Band 10 đã hỗ trợ cài Vela | [Tải RPK](https://github.com/pdt6153-lgtm/BandNav10/releases/latest/download/02_BandNav10-watch.rpk) |
| Kiểm tra tính toàn vẹn | [SHA-256](https://github.com/pdt6153-lgtm/BandNav10/releases/latest/download/03_SHA256SUMS.txt) |

## Điểm mới trong 5.2

Điện thoại giữ lại nét đường khi tuyến không đổi, nén ảnh ngoài luồng giao diện và ưu tiên chỉ dẫn chữ. Vòng xác nhận theo nhóm tối đa bốn mảnh. Nếu chưa nâng cấp RPK 5.1, điện thoại vẫn dùng cách xác nhận từng mảnh. Để dùng chế độ mới, cập nhật cả hai tệp.

## Cài đặt và thử kết nối

1. Tải APK trên điện thoại và mở tệp để cập nhật BandNav. Nếu Android báo chữ ký khác, dừng cài đặt và kiểm tra nguồn tệp.
2. Cập nhật RPK trên vòng bằng cách đã dùng để cài BandNav. Cần dùng APK và RPK cùng phiên bản. Khả năng cài RPK tùy thiết bị, firmware và Mi Fitness.
3. Mở Mi Fitness và kiểm tra vòng đang kết nối. Mở BandNav 5.2 trên vòng và giữ màn hình này.
4. Trên điện thoại vào **Vòng tay → Nối lại**. Chấp nhận quyền quản lý thiết bị của Mi Fitness nếu có yêu cầu. Khi vòng phản hồi, chọn **Gửi thử ảnh và chỉ dẫn** để bật chế độ Vela.
5. Khi chưa dẫn đường, vòng sẽ nhận chỉ dẫn rẽ phải sau 50 m và ảnh thử. Trạng thái **Vòng đã lưu ảnh** xác nhận ứng dụng trên vòng đã ghi xong JPEG. Kiểm tra trực tiếp xem màn hình có hiện ảnh hay không.
6. Để dùng bản đồ thực, mở **Bản đồ** trong BandNav, chọn điểm đến và bắt đầu dẫn đường. Giữ thẻ Bản đồ mở để có ảnh mới. Khi chỉ đọc thông báo từ Google Maps, vòng nhận chỉ dẫn bằng chữ.

## Cập nhật

Từ phiên bản 5.1, mở **Cài đặt → Kiểm tra bản cập nhật** để so sánh với bản phát hành trên GitHub. Tải APK và RPK cùng phiên bản. Có thể dùng **Kiểm tra APK đã tải** để so sánh mã gói, chữ ký và phiên bản trước khi mở APK trong thư mục Tải xuống. Android yêu cầu bạn xác nhận cài đặt.

## Giới hạn và quyền riêng tư

- Phiên bản 5.2 đã kiểm thử phần mềm và mô phỏng đường truyền. Chưa xác minh trên vòng thật. Nếu vòng không phản hồi, kiểm tra phiên bản trên hai thiết bị, mở lại Mi Fitness và thử **Nối lại**.
- Không cần nhập nhật ký ghép đôi hoặc đổi mặt đồng hồ để dùng Interconnect.
- Chức năng tìm đường dùng dịch vụ bản đồ trực tuyến. Mở Cài đặt sẽ gửi yêu cầu kiểm tra phiên bản đến GitHub. Chỉ cấp quyền đọc thông báo nếu cần dùng các tính năng liên quan.
- Hãy thiết lập lộ trình và kiểm tra màn hình khi đã dừng ở nơi an toàn.

[Danh sách bản phát hành](https://github.com/pdt6153-lgtm/BandNav10/releases)
