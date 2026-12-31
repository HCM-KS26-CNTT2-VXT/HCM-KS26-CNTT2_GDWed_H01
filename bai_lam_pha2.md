# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Võ Xuân Thịnh
- **Lớp:** HCM_KS26_CNTT2
- **Link repository:** https\://github.com/HCM-KS26-CNTT2-VXT/HCM-KS26-CNTT2\_GDWed\_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file khoanhkhac/css/style.css.

- [X]  Ảnh co giãn
- [X]  Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [X]  Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)


| Lỗi | Dòng mã gây lỗi                                                                    | Hậu quả (ở bề rộng nào, thấy gì)                                                                                       | Cách sửa                                                                                                                               |
| ---- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Dòng code gây lỗi: `width: 100%; height: 300px;`                                    | Hậu quả: Ảnh bị kéo giãn hoặc méo do chiều cao bị cố định 300px.                                                  | Cách sửa: Thay bằng `max-width: 100%; height: auto;` để ảnh giữ đúng tỷ lệ và không vượt quá khung chứa.                |
| 2    | Dòng code gây lỗi: `@media (min-width: 768)`                                        | Hậu quả: Thiếu đơn vị `px`, khiến điều kiện Media Query không hợp lệ và CSS bên trong không được áp dụng. | Cách sửa: Viết thành `@media (min-width: 768px)`.                                                                                    |
| 3    | Dòng code gây lỗi: `flex-direction: column;` trong Media Query từ 768px trở lên. | Hậu quả: Header vẫn xếp theo chiều dọc trên màn hình lớn, không đúng yêu cầu xếp ngang.                        | Cách sửa: Đặt `flex-direction: column` cho màn hình điện thoại và `flex-direction: row` trong Media Query từ 768px trở lên. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)


| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
| --------- | -------------------------- | ---------------------------------- | ---------------------------- |
| 390px     |                            |                                    |                              |
| 768px     |                            |                                    |                              |
| 1280px    |                            |                                    |                              |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
