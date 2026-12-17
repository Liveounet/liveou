# Các cách phát: có và không có máy chủ

Liveou phát theo năm cách. Tất cả dùng cùng một ứng dụng (Liveou Broadcast), và người xem dùng cùng liên kết hoặc mã QR. Điều khác nhau là **đường đi của video** đến người xem.

| Cách | Ai có thể xem | Cần internet? | Qua liveou.net? |
| --- | --- | --- | --- |
| 1. Mạng nội bộ | người ở cùng Wi-Fi | không | không |
| 2. Internet, mở tự động | bất kỳ ai | có | không |
| 3. Internet, cổng được chuyển tiếp trên router | bất kỳ ai | có | không |
| 4. Đường hầm miễn phí | bất kỳ ai, trong 60 phút | có | không |
| 5. Máy chủ liveou.net | bất kỳ ai | có | có |

Ở cách 1 đến 4, thiết bị đang phát chính là máy chủ (**máy chủ tích hợp**). Ở cách 5, liveou.net là điểm gặp (**máy chủ bên ngoài**).

Trong mọi trường hợp, người xem cũng chia sẻ các stream video với người xem khác. Vì vậy thiết bị đang phát không phải gửi toàn bộ video cho từng người.

## 1. Mạng nội bộ (không cần internet)

Phù hợp cho: nhà thờ, chùa, trường học, sự kiện, gia đình, cửa hàng. Vẫn chạy khi không có internet, miễn là mọi người ở cùng Wi-Fi.

1. Trong Liveou Broadcast, chọn **Máy chủ tích hợp (trên thiết bị này)**.
2. Để **Mở ra internet** không đánh dấu.
3. Chạm **Bắt đầu phát**.
4. Đưa **mã QR** ra hoặc gửi địa chỉ dưới mục "Địa chỉ cho người xem (cùng Wi-Fi)", ví dụ `http://192.168.0.15:8090/MyChannel`.

Người ở cùng Wi-Fi mở địa chỉ đó trong trình duyệt hoặc trong Liveou Player.

## 2. Internet không cần máy chủ: mở tự động

Thiết bị đang phát có thể truy cập được từ internet mà không đi qua liveou.net.

1. Chọn **Máy chủ tích hợp**.
2. Đánh dấu **Mở ra internet**. Cổng ở chế độ **tự động**.
3. Chạm **Bắt đầu phát**.

Ứng dụng yêu cầu router mở một cổng (hoạt động với phần lớn router gia đình). Nếu thành công, hai địa chỉ xuất hiện: một cho internet và một cho cùng Wi-Fi. Dòng **Phạm vi** cho biết việc mở có thành công hay không.

Nếu Phạm vi báo không mở được, hãy dùng cách 3 hoặc 4.

## 3. Internet không cần máy chủ: chuyển tiếp cổng trên router

Khi mở tự động không hoạt động, hoặc bạn muốn một cổng cố định.

1. Chọn **Máy chủ tích hợp** và đánh dấu **Mở ra internet**.
2. Chạm biểu tượng cài đặt bên cạnh và đổi **tự động** thành **cổng**. Nhập một cổng, ví dụ `8090`.
3. Trong trang quản trị router, tìm "Chuyển tiếp cổng", "Port forwarding" hoặc "Máy chủ ảo" và tạo một quy tắc:
   - cổng bên ngoài: `8090-8091`
   - cổng bên trong: `8090-8091`
   - địa chỉ bên trong: IP của thiết bị đang phát (thấy trong địa chỉ cùng Wi-Fi, ví dụ `192.168.0.15`)
   - giao thức: TCP và UDP
4. Chạm **Bắt đầu phát**.

Mẹo: trên router, giữ cố định IP của thiết bị đang phát ("DHCP tĩnh" hoặc "đặt trước IP") để quy tắc vẫn đúng sau khi khởi động lại.

Một số nhà mạng không cấp địa chỉ công khai cho gia đình (CGNAT). Khi đó không cổng nào mở được, và giải pháp là cách 4 hoặc 5.

## 4. Đường hầm miễn phí (60 phút)

Cho các mạng không cho phép mở cổng: mạng công ty, 4G, CGNAT.

1. Chọn **Máy chủ tích hợp**.
2. Đánh dấu **Không truy cập được từ bên ngoài? Tạo đường hầm miễn phí (60 phút)**.
3. Chạm **Bắt đầu phát**.

Địa chỉ internet có hiệu lực 60 phút. Sau đó, người ở ngoài Wi-Fi không còn nhận được video.

## 5. Máy chủ liveou.net

Cách dễ nhất để đến được với mọi người, không cần đụng tới router.

1. Chọn **Máy chủ bên ngoài** và giữ `liveou.net`.
2. Chạm **Bắt đầu phát**.
3. Kênh ở địa chỉ `https://liveou.net/MyChannel`.

Tùy chọn:

- **Không gửi video lên máy chủ:** liveou.net chỉ giới thiệu các thiết bị với nhau, và video chỉ đi giữa chúng. Người không kết nối trực tiếp được với ai có thể không nhận được gì.
- **Quay lại thời gian:** khi video được gửi lên máy chủ, người xem có thể tua lại và **thẻ bắt đầu** hoạt động.
- Kênh trên liveou.net có thể hiển thị quảng cáo. Premium gỡ quảng cáo.

Bạn cũng có thể dùng máy chủ Liveou của riêng mình thay cho liveou.net: nhập địa chỉ của nó vào ô máy chủ bên ngoài.

## Một kênh trên nhiều thiết bị

Để phát cùng một kênh, lúc từ điện thoại, lúc từ máy tính:

1. Trên thiết bị đang phát, mở **Dùng kênh này trên nhiều thiết bị** và chạm **Tạo mã cho thiết bị khác**.
2. Trên thiết bị mới, nhập mã và chạm **Cấp quyền**.

Mã có hiệu lực vài phút và chỉ dùng một lần. Mỗi lúc chỉ một thiết bị phát; để chuyển, dùng **Tiếp quản buổi phát trên thiết bị này**.

## Mật khẩu

Video của kênh có mật khẩu được mã hóa, và chỉ người biết mật khẩu mới xem được. Mật khẩu ở trên các thiết bị và không gửi lên máy chủ. Mật khẩu không bao giờ nằm trong mã QR hay liên kết: người xem tự nhập.
