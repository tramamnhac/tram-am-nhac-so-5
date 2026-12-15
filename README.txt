TRẠM ÂM NHẠC SỐ 5 – ĐÊM LAO XAO
==================================

BẢN NÂNG CẤP: SEO + BỘ ĐẾM NGƯỢC + HIỆU ỨNG TƯƠNG TÁC

CẤU TRÚC
- index.html                         Giao diện website
- data/site.json                     Dữ liệu do Pages CMS quản lý
- .pages.yml                         Các trường quản trị Pages CMS
- .github/workflows/sync-seo.yml     Tự đồng bộ SEO tĩnh sau mỗi lần CMS lưu site.json
- assets/                            Ảnh chương trình, nghệ sĩ, nhà tài trợ

CÁC MỤC MỚI TRONG PAGES CMS

1. BỘ ĐẾM NGƯỢC VÀ NÚT ĐIỀU HƯỚNG
- Bật/tắt bộ đếm.
- Ngày tổ chức: YYYY-MM-DD.
- Giờ tổ chức: HH:MM (giờ Việt Nam, UTC+7).
- Sửa tiêu đề, dòng thông báo và thông báo khi hết giờ.
- Bật/tắt nút; sửa chữ trên nút và liên kết đích.
- Mặc định: 20:10 ngày 20/12/2026.
- Bộ đếm hiển thị ngay sau ảnh Hero.

2. SEO & CHIA SẺ MẠNG XÃ HỘI
- Tiêu đề SEO và mô tả SEO.
- Ảnh thumbnail chia sẻ: khuyến nghị 1200 × 630 px.
- URL Canonical.
- Từ khóa.
- Tên website, tiêu đề và mô tả chia sẻ Facebook/Zalo.
- Thẻ Twitter Card.
- Khi Pages CMS lưu data/site.json, GitHub Actions tự tạo/cập nhật các thẻ SEO tĩnh trong index.html để crawler mạng xã hội có thể đọc được.

3. HIỆU ỨNG TƯƠNG TÁC
- Bật/tắt hiệu ứng hover trong CMS.
- Ảnh nghệ sĩ: nâng nhẹ, phóng to nhẹ, tăng sáng.
- Logo nhà tài trợ: nâng khung, sáng viền, phóng nhẹ.
- Dòng bài hát: sáng nền và dịch chuyển nhẹ.
- Thời gian chuyển động khoảng 0,3 giây; tự giảm hiệu ứng trên thiết bị không có chuột và khi người dùng bật chế độ giảm chuyển động.

CẤU HÌNH GITHUB ACTIONS – CHỈ LÀM MỘT LẦN
Để workflow tự cập nhật index.html sau khi Pages CMS lưu site.json:
1. Mở repository GitHub > Settings > Actions > General.
2. Tìm mục Workflow permissions.
3. Chọn “Read and write permissions”.
4. Nhấn Save.
Không cần cấp quyền này cho ứng dụng Pages CMS; đây là quyền chạy workflow trong chính repository.

UPLOAD LÊN GITHUB
1. Giải nén ZIP.
2. Mở thư mục tram-am-nhac-so-5-main.
3. Upload toàn bộ nội dung bên trong thư mục này vào thư mục gốc repository tram-am-nhac-so-5.
4. Cho phép ghi đè các tệp trùng tên: index.html, .pages.yml, README.txt, data/site.json.
5. Giữ nguyên thư mục assets và thêm thư mục .github/workflows.
6. Commit changes lên nhánh main.

LƯU Ý KHI UPLOAD
- Không tạo thêm một thư mục tram-am-nhac-so-5-main lồng bên trong repository.
- Phải giữ nguyên đường dẫn .github/workflows/sync-seo.yml.
- Ảnh hiện có được giữ trong gói; CMS tiếp tục quản lý ảnh trong assets/.
- Sau khi upload, mở Actions kiểm tra workflow “Sync SEO metadata from Pages CMS”.
- Sau mỗi lần đổi SEO thumbnail/tiêu đề/mô tả trong CMS, workflow sẽ tạo một commit cập nhật thẻ SEO tĩnh. Có thể mất một chút thời gian để hoàn tất.
- Facebook/Zalo có thể lưu cache ảnh xem trước cũ; khi kiểm tra nên dùng công cụ chia sẻ/debugger của nền tảng để yêu cầu đọc lại URL.

CHẠY THỬ
Trong thư mục gốc:
  python -m http.server 8000
Mở http://localhost:8000

THÔNG TIN SỰ KIỆN
- Trạm Âm nhạc số 5 – Đêm lao xao
- 20:10, Chủ nhật, ngày 20/12/2026

THUMBNAIL CHIA SE (Open Graph)
- Anh mac dinh: assets/thumbnail-social.jpg
- Kich thuoc: 1200 x 630 px; dung luong toi uu.
- Da duoc gan vao truong seo.thumbnail trong data/site.json.
- Co the thay anh nay bang Pages CMS tai muc SEO & Chia se mang xa hoi.
