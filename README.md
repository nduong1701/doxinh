# Ở đây có đồ xinh: trang link sản phẩm

Hai file chính:
- `index.html`: giao diện, thường không cần sửa.
- `products.json`: toàn bộ nội dung (tên shop, bio, nút kênh, sản phẩm).

## Đưa lên GitHub Pages (làm một lần)
1. Tạo repo Public trên GitHub.
2. Upload `index.html` và `products.json`.
3. Settings > Pages > Branch `main`, thư mục `/ (root)` > Save. Sau 1 đến 2 phút có link dạng `https://<tên-github>.github.io/<tên-repo>/`.

## Thêm, sửa, xóa sản phẩm
Mở `products.json` trên GitHub, bấm bút chì, sửa rồi Commit changes. Khoảng 1 phút sau trang cập nhật.

Mỗi sản phẩm là một khối:
```json
{ "name": "Kẹp tóc nơ satin", "cat": "Phụ kiện", "url": "https://s.shopee.vn/abc", "store": "Shopee", "img": "https://...jpg" },
```
- Thêm: chép một khối, dán xuống dưới, đổi nội dung. Xóa: xóa cả khối `{ ... }`.
- Giữa các khối phải có dấu phẩy, khối cuối cùng thì không.
- Trang không hiện giá.

| Trường | Ý nghĩa |
|---|---|
| `name` | Tên sản phẩm |
| `cat` | Nhóm sản phẩm. Cùng tên thì được gom vào một nhóm, và tự có nút nhảy tới nhóm đó |
| `url` | Link mua, phải bắt đầu bằng `https://` |
| `store` | Chữ trên dòng "Xem trên ..." (Shopee, TikTok Shop...) |
| `img` | Link ảnh bắt đầu bằng `https://`. Bỏ dòng này nếu chưa có ảnh |
| `new` | Ghi `true` để hiện nhãn "mới" (tùy chọn) |
| `hue`, `icon` | Khi chưa có ảnh: màu nền (0 đến 360) và biểu tượng `heart`, `star`, `bow`, `cup`, `bag`, `lamp`, `book`, `mirror`, `gift`, `drop` |

Thứ tự nhóm trên trang là thứ tự xuất hiện lần đầu trong file. Muốn đẩy một nhóm lên đầu, đặt sản phẩm của nhóm đó lên trên cùng.

Phần `shop`: `name` là tên shop, `highlight` là cụm chữ được tô màu trong tên, `note` là dòng chữ viết tay, `bio` là lời giới thiệu.
Phần `channels`: nút đầu tiên là nút đỏ lớn (Shopee), nút sau là nút nhỏ (TikTok).
Các sản phẩm có chữ "(mẫu)": hãy xóa và thay bằng sản phẩm thật.
