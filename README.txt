TRẠM ÂM NHẠC SỐ 5 – ĐÊM LAO XAO
==================================

Gói khởi tạo landing page, kế thừa cấu trúc và phong cách từ Trạm Âm nhạc số 4.

CẤU TRÚC
- index.html       Giao diện và chức năng hiển thị
- data/site.json   Dữ liệu nội dung website
- .pages.yml       Cấu hình Pages CMS
- assets/          Thư mục để CMS lưu ảnh tải lên

HERO
Trong Pages CMS > Cấu hình landing page > Section 1:
- Ảnh Hero Desktop: tải ảnh 1920 x 840 của anh.
- Ảnh Hero Mobile: tải ảnh 1080 x 1350 của anh.
Website dùng <picture>/<source> để tự chọn ảnh Mobile ở màn hình <= 767px.
Ảnh hiển thị theo tỷ lệ gốc, không crop, không bóp méo, không có ảnh nền/banner chồng lớp.

NHÀ TÀI TRỢ
Trong Section 3:
- Thêm/xóa/sắp xếp danh sách nhà tài trợ.
- Mỗi mục có Tên nhà tài trợ, Logo, mô tả logo, bật/tắt hiển thị.
- Desktop hiển thị 2 cột; Mobile hiển thị 1 cột.

CHẠY THỬ
Mở bằng Live Server hoặc chạy:
  python -m http.server 8000
Sau đó truy cập http://localhost:8000

LƯU Ý
- Chưa đưa ảnh vào gói. Tải ảnh qua Pages CMS để CMS quản lý trong assets/.
- Chưa cấu hình URL repository/domain cuối cùng; cần cập nhật metadata OG/canonical khi biết URL chính thức.
- Danh sách bài hát để trống để chủ động cập nhật trên CMS.
- Không có bộ đếm ngược và không hiển thị thời lượng chương trình.
