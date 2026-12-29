# Kết quả bài N1

## 1. Bề rộng phần tử `html` của `lich-chup.html` ở màn hình 390 px

- Trước khi thêm thẻ viewport: khoảng **980 px** (chiều rộng layout viewport mặc định của trình duyệt di động).
- Sau khi thêm thẻ viewport: **390 px**.

Thẻ được thêm trong `head`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

## 2. Bề rộng mỗi ảnh trong danh sách `.photo-list`

Vùng nội dung có padding trái và phải 1rem (16 px); danh sách có gap 1rem (16 px). Ở màn hình từ 768 px, ba mục chia đều phần chiều rộng còn lại.

| Viewport | Phép tính | Bề rộng mỗi ảnh |
|---:|---|---:|
| 390 px | 390 - 32 px padding | **358 px** |
| 768 px | (768 - 32 px padding - 32 px gap) / 3 | **234,7 px** |
| 1280 px | (1280 - 32 px padding - 32 px gap) / 3 | **405,3 px** |

## 3. Kiểm tra hiển thị

- Hai trang sử dụng chung `css/style.css`.
- Cả hai trang có đúng một thẻ viewport.
- Các ảnh có thuộc tính `width`, `height`; CSS giới hạn ảnh trong hộp chứa và giữ tỷ lệ.
- Dưới 768 px, ba ảnh xếp thành một cột; từ 768 px, ba ảnh nằm trên cùng một hàng, có chiều rộng bằng nhau.
- Khoảng cách giữa các ảnh là 1rem.
