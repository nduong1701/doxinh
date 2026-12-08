# Ở đây có đồ xinh: trang link sản phẩm

Hai file chính:
- `index.html`: giao diện, không cần sửa.
- `products.json`: toàn bộ nội dung (tên shop, bio, kênh, sản phẩm). Chỉ sửa file này.

## Đưa lên GitHub Pages (làm một lần)
1. Tạo repo mới trên GitHub, đặt tên bất kỳ (ví dụ `shop`), chế độ Public.
2. Upload `index.html` và `products.json` vào repo (Add file > Upload files).
3. Vào Settings > Pages > Branch: chọn `main`, thư mục `/ (root)` > Save.
4. Sau 1 đến 2 phút, link trang hiện ở đầu mục Pages: `https://<tên-github>.github.io/<tên-repo>/`.

## Thêm, sửa, xóa sản phẩm
Mở `products.json` trên GitHub (web hoặc app), bấm biểu tượng bút chì, sửa rồi Commit changes. Khoảng 1 phút sau trang cập nhật.

Thêm một sản phẩm: sao chép một khối `{ ... }` trong `products`, dán thêm bên dưới (nhớ dấu phẩy giữa các khối, khối cuối không có phẩy), rồi đổi nội dung.
Xóa: xóa cả khối `{ ... }` đó (và dấu phẩy thừa).

| Trường | Ý nghĩa |
|---|---|
| `name` | Tên sản phẩm |
| `cat` | Quầy (danh mục). Cùng tên thì gom chung một nút lọc |
| `price` | Giá bán, chỉ số, đơn vị đồng (189000) |
| `old` | Giá gốc để hiện giảm giá. Không giảm thì ghi `null` |
| `url` | Link mua, phải bắt đầu bằng `https://` |
| `store` | Chữ trên nút: "Xem trên ..." |
| `img` | (Tùy chọn) link ảnh bắt đầu bằng `https://`. Bỏ dòng này nếu không có ảnh |
| `new` | (Tùy chọn) ghi `true` để hiện nhãn "mới" |
| `hue`, `icon` | Màu nền (0 đến 360) và biểu tượng khi chưa có ảnh: `heart`, `star`, `bow`, `cup`, `bag`, `lamp`, `book`, `mirror`, `gift`, `drop` |

Phần `shop`: `name` là tên shop, `highlight` là cụm chữ trong tên được tô nghiêng màu đỏ, `note` là dòng chữ viết tay, `bio` là lời giới thiệu.
`ticker` là các câu chạy trên dải ruy băng.
Kênh đầu tiên trong `channels` là nút đỏ lớn, các kênh sau là nút nhỏ.
Các sản phẩm hiện tại có chữ "(mẫu)": xóa đi và thay bằng sản phẩm thật.

Lưu ý: nếu lỗi cú pháp JSON (thiếu dấu phẩy, thiếu ngoặc kép) trang sẽ báo không đọc được. GitHub sẽ gạch đỏ chỗ sai khi bạn sửa.
