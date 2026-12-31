- **Mã đề:** 12
- **Họ tên:** Lê Thảo
- **Lớp:** CNTT1
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini, ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://chatgpt.com/c/6b360a68-70f0-83ee-bed8-19ca078892d8

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file banhxe/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Cột bên xếp dưới/trên nội dung dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

> Các lỗi minh họa cần đối chiếu với file ai_goi_y.css gốc.

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 500px; }` | Ở màn hình nhỏ hơn 500px, ảnh có thể vượt khỏi khung chứa và gây cuộn ngang. | Sử dụng `max-width: 100%; height: auto;` để ảnh co giãn theo khung chứa. |
| 2 | `.card { flex-basis: 50%; }` | Ở 768px–1023px, hai thẻ chiếm 100% chiều rộng, cộng thêm khoảng cách gap khiến thẻ thứ hai bị xuống hàng. | Sửa thành `flex-basis: calc((100% - 1rem) / 2);` để trừ khoảng cách giữa hai thẻ. |
| 3 | `.layout { flex-direction: row; }` | Ở màn hình dưới 1024px, sidebar nằm cùng hàng với nội dung chính khiến nội dung bị thu hẹp và có thể tràn ngang. | Đặt mặc định `flex-direction: column;` và chuyển sang `flex-direction: row;` trong `@media (min-width: 1024px)`. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

> Số liệu dự kiến tính theo CSS, cần kiểm chứng trực tiếp trên trang chủ.

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 358.80px | Dự kiến không |
| 768px | 2 | 345.28px | Dự kiến không |
| 1280px | 3 | 285.87px | Dự kiến không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Theo kết quả tính toán, số lượng thẻ trên mỗi hàng phù hợp với yêu cầu ở Mục 4.7. Chiều rộng thực tế của thẻ có thể chênh lệch do khoảng cách gap, kích thước container và chiều rộng của sidebar.