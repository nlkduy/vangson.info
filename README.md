# Vàng Son — Thư viện giai thoại âm nhạc xưa và nay

Kho lưu trữ mã nguồn tĩnh cho website **[vangson.info](https://vangson.info/)** — nơi sưu tầm, tổng hợp và lưu giữ các giai thoại âm nhạc, hoàn cảnh sáng tác, tiểu sử nhạc sĩ, bài viết phê bình nghiên cứu và kho bản nhạc (sheet nhạc) Việt Nam cùng quốc tế.

## Giới thiệu

**Vàng Son** tập hợp hơn **1.350 bài viết** và gần **600 bản sheet nhạc**, được phân loại rõ ràng theo từng dòng nhạc và chủ đề nhằm giúp độc giả dễ dàng tra cứu, thưởng thức và tìm hiểu câu chuyện phía sau mỗi nhạc phẩm.

### Điểm nổi bật

- **Trang web tĩnh hiệu năng cao**: Chuyển đổi sang mô hình static site, tối ưu tốc độ tải trang (đạt điểm PageSpeed Insights 100/100 trên cả Desktop và Mobile).
- **Hỗ trợ giao diện Sáng / Tối**: Tự động nhận diện chế độ hiển thị của hệ thống và cho phép người đọc chuyển đổi linh hoạt.
- **Tìm kiếm nhanh tại trình duyệt**: Tra cứu bài viết trực tiếp thông qua chỉ mục tĩnh (`index.json`, `js/search-index.json`).
- **Tối ưu SEO & RSS**: Tích hợp đầy đủ thẻ Open Graph, `sitemap.xml` và nguồn cấp tin RSS (`index.xml`).
- **Công cụ quản trị tĩnh**: Kèm theo giao diện quản trị nội dung tại thư mục `admin/`.
- **Triển khai đơn giản**: Lưu trữ trực tiếp trên GitHub Pages với tên miền riêng cấu hình qua tệp `CNAME`.

## Các chuyên mục chính

Website bao gồm nhiều chuyên mục âm nhạc đa dạng như:

- **Dòng nhạc Việt Nam**: Nhạc Vàng, Nhạc Xanh, Nhạc Đỏ, Nhạc Trữ Tình, Nhạc Quê Hương, Nhạc Tiền Chiến, Nhạc Trịnh, Nhạc Xuân, Nhạc Thiếu Nhi, Nhạc Dân Ca, Nhạc Cải Lương, Nhạc Phật Giáo, Nhạc Thánh Ca, V-Pop, Nhạc Rap, Nhạc Rock.
- **Âm nhạc quốc tế & chủ đề**: Nhạc Ngoại Lời Việt, Nhạc Nước Ngoài, Nhạc Phim, Nhạc Giáng Sinh.
- **Tư liệu & chuyên sâu**: Thơ Phổ Nhạc, Tiểu Sử (nhạc sĩ & những sáng tác để đời), Phê Bình và Nghiên Cứu, Sheet nhạc.

## Cấu trúc thư mục

```text
vangson.info/
├── index.html          # Trang chủ
├── 404.html            # Trang báo lỗi 404
├── index.json          # Chỉ mục dữ liệu tìm kiếm & tải thêm bài viết
├── index.xml           # Nguồn cấp tin RSS
├── sitemap.xml         # Sơ đồ trang web cho công cụ tìm kiếm
├── CNAME               # Cấu hình tên miền vangson.info cho GitHub Pages
├── ads.txt             # Tệp xác minh Google AdSense
├── admin/              # Giao diện quản trị nội dung tĩnh (Admin CMS & Editor)
├── css/                # Tệp định kiểu giao diện (style.css, custom.css, ...)
├── js/                 # Mã nguồn JavaScript (menu, chỉ mục tìm kiếm)
├── img/ & wp-content/  # Hình ảnh và tài nguyên phương tiện
├── category/           # Các trang danh sách theo chuyên mục
├── tag/ & tags/        # Các trang phân loại theo thẻ
├── sheet/              # Thư viện bản nhạc (sheet nhạc)
├── nhac-vang/          # Bài viết thuộc các chuyên mục âm nhạc
├── nhac-xanh/
├── nhac-do/
├── tho-pho-nhac/
├── tieu-su/
└── ...                 # Các chuyên mục và trang thông tin khác (loi-ngo, lien-he, ...)
```

## Chạy thử tại máy cục bộ

Vì đây là website tĩnh, bạn có thể xem trước trực tiếp trên máy tính bằng bất kỳ máy chủ HTTP tĩnh nào.

Sử dụng Python 3:

```bash
python3 -m http.server 8000
```

Hoặc sử dụng Node.js (`serve`):

```bash
npx serve .
```

Sau đó mở trình duyệt và truy cập `http://localhost:8000` (hoặc cổng tương ứng hiển thị trên terminal).

## Triển khai

Trang web được triển khai tự động qua **GitHub Pages** từ nhánh `main` và trỏ về tên miền `vangson.info` thông qua tệp `CNAME`. Mọi thay đổi sau khi đẩy lên nhánh `main` sẽ tự động được cập nhật lên trang web.

## Bản quyền & Đóng góp

Tư liệu trên **Vàng Son** được sưu tầm và tổng hợp từ nhiều nguồn báo chí, đài phát thanh/truyền hình trong và ngoài nước với mong muốn lưu giữ giá trị âm nhạc và tôn trọng tác quyền của các tác giả.

Nếu có thông tin chưa đầy đủ, cần đính chính, bổ sung hoặc liên hệ về vấn đề bản quyền, vui lòng truy cập trang [Liên hệ](https://vangson.info/lien-he/) hoặc để lại góp ý trực tiếp tại [vangson.info](https://vangson.info/).
