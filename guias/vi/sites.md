# WordPress và mã cho trang web

## WordPress

1. Tải plugin tại [liveou.net/wordpress](https://liveou.net/wordpress) (tệp `liveou-player.zip`, đừng giải nén).
2. Trong bảng điều khiển: **Plugin → Cài mới → Tải plugin lên**, chọn tệp rồi nhấp **Cài đặt ngay** và **Kích hoạt**.
3. Trong một trang hoặc bài viết, thêm khối **Shortcode** với:

```
[liveou channel="TenKenh"]
```

Các tùy chọn hay dùng nhất:

| Tùy chọn | Ví dụ | Chức năng |
| --- | --- | --- |
| `width` | `width="100%"` | chiều rộng theo pixel hoặc % |
| `height` | `height="360"` | chiều cao theo pixel |
| `ratio` | `ratio="9:16"` | định dạng video |
| `sticky` | `sticky="0"` | tắt cửa sổ nhỏ ở góc khi cuộn |
| `corner` | `corner="bottom-left"` | góc của cửa sổ nhỏ |
| `muted` | `muted="1"` | bắt đầu không có tiếng |
| `server` | `server="maychu.vn:8000"` | một máy chủ Liveou khác |

Khi khách cuộn trang và video ra khỏi màn hình, video tiếp tục chạy nhỏ ở một góc, có dấu × để đóng.

Trang plugin liệt kê mọi tùy chọn và cách xử lý các sự cố thường gặp nhất.

## Mọi trang web (HTML)

Dán đoạn này vào trang và đổi tên kênh:

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="TenKenh" controls></liveou-player>
```

Khách xem trực tiếp trong trình duyệt và chia sẻ video với nhau: trang web của bạn không tốn băng thông cho video.

**Trang web có https (ổ khóa):** máy chủ của kênh cũng phải có https. Trình duyệt chặn máy chủ chỉ có IP và cổng bên trong trang https.

**Không quảng cáo trên trang của bạn:** Premium cho trang web gỡ quảng cáo khỏi trình phát với mọi khách truy cập. Ghi mã vào thuộc tính `site-code` (HTML) hoặc `code` (WordPress).
