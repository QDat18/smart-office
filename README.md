# Smart Office

Bản mô phỏng văn phòng thông minh, bài cuối kỳ môn Kiến trúc phần mềm. Điện thoại đóng vai cảm biến và bộ điều khiển, máy tính hiện bảng theo dõi. Hai bên trao đổi sự kiện theo thời gian thực qua Ably.

Bản chạy thử: [smart-office-gilt.vercel.app](https://smart-office-gilt.vercel.app)

## Cách thử

1. Mở `index.html` trên máy tính để xem bảng điều khiển.
2. Mở `smart-office-mobile.html` trên điện thoại.
3. Gửi nhiệt độ từ điện thoại. Vượt 29°C thì bảng điều khiển hiện cảnh báo.
4. Bật tắt đèn hoặc điều hòa trên điện thoại và xem trạng thái đổi trên máy tính.

Nhiệt độ có thể nhập tay hoặc lấy theo vị trí từ Open-Meteo.

## Các sự kiện

| Sự kiện | Ý nghĩa |
|---|---|
| `temperature` | Điện thoại gửi nhiệt độ |
| `device-control` | Điện thoại bật hoặc tắt thiết bị |
| `device-state` | Bảng điều khiển báo trạng thái thiết bị |
| `alert` | Nhiệt độ vượt ngưỡng |

Kafka và Firebase xuất hiện trên giao diện để minh họa kiến trúc. Bản này không chạy chúng, và các thiết bị đều là mô phỏng.

Dự án chỉ có HTML, CSS và JavaScript, không cần cài đặt.
