# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Lê Quốc Minh Quân
- **Lớp:** KS26_CNTT2
- **Link repository:** https://github.com/qle738526-star/HCM-KS26_CNTT2_GDWed_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://chatgpt.com/share/6b360815-58f0-83ee-accb-aa3b3fd5f1e3

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file khoanhkhac/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |	Dòng 3–4: width: 100%; height: 300px; |height: 300px;	Ở mọi kích thước, ảnh có thể bị kéo giãn, mất tỉ lệ gốc. |Đổi thành max-width: 100%; height: auto; |
| 2 |	Dòng 8 và 14: flex-direction: row; và flex-direction: column; |Dưới 768px header xếp ngang. Từ 768px header sẽ xếp dọc nếu sửa lỗi media query, ngược yêu cầu. |Đặt column mặc định và row từ 768px. |
| 3 |	Dòng 12: @media (min-width: 768) |Thiếu đơn vị px khiến trình duyệt bỏ qua truy vấn. Từ 768px đến dưới 1024px vẫn hiện 1 thẻ mỗi hàng. |Sửa thành @media (min-width: 768px) |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |	1 |	390px |	Không |
| 768px |	2 |	368.64px |Không |
| 1280px |	3 |396.8px |	Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Kết quả kiểm tra tại 390px, 768px và 1280px đều đúng yêu cầu Mục 4.7, số thẻ mỗi hàng lần lượt là 1, 2, 3 và trang không xuất hiện cuộn ngang.
