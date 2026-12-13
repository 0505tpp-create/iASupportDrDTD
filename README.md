# iASupportDrDTD

Ứng dụng web/PWA chạy trên iPhone, iPad và máy tính. Có thể triển khai miễn phí bằng GitHub Pages.

## Tính năng
- Tạo, chọn và xóa hồ sơ bệnh nhân.
- Lưu tên/mã, giới tính, tuổi hoặc năm sinh, cân nặng.
- Năm hiện tại được cấu hình một lần; tuổi tự tính từ năm sinh.
- Tự phân loại 5 nhóm hệ số K.
- Tự cập nhật 3 phép tính khi thay đổi dữ liệu:
  1. Tốc độ bù Na trong hạ natri máu.
  2. Tốc độ điều chỉnh Na trong tăng natri máu.
  3. Lượng NaHCO3 trong toan chuyển hóa nặng.
- Xuất/nhập bản sao dữ liệu JSON.
- Lưu cục bộ trên trình duyệt; PWA có thể cài lên màn hình chính và dùng ngoại tuyến sau lần tải đầu.

## Chạy thử trên máy tính
Mở `index.html` trong trình duyệt. Để thử PWA/offline, nên chạy qua máy chủ tĩnh (ví dụ VS Code Live Server) vì service worker cần HTTPS hoặc localhost.

## Đưa lên GitHub Pages
1. Tạo repository GitHub mới, ví dụ `iASupportDrDTD`.
2. Tải lên toàn bộ nội dung thư mục này (các file phải nằm ở thư mục gốc repository).
3. Vào **Settings → Pages**.
4. Trong **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn branch `main`, folder `/ (root)`, nhấn **Save**.
6. Chờ GitHub tạo địa chỉ Pages, thường có dạng `https://<username>.github.io/iASupportDrDTD/`.
7. Mở đường dẫn trên iPhone bằng Safari → nút Share → **Add to Home Screen**.

## Dữ liệu và quyền riêng tư
Dữ liệu hồ sơ được lưu trong `localStorage` của trình duyệt trên thiết bị hiện tại; không có máy chủ, đăng nhập, mã hóa hay đồng bộ giữa thiết bị. Xóa dữ liệu trang web/trình duyệt có thể làm mất hồ sơ. Dùng nút **Xuất dữ liệu** để sao lưu và giữ tệp JSON ở nơi an toàn. Không dùng dữ liệu định danh bệnh nhân thật trong môi trường chưa được phê duyệt.

## Phạm vi công thức
Các công thức và hệ số được triển khai theo hình ảnh/hướng dẫn do người dùng cung cấp trong cuộc hội thoại. Đây là công cụ hỗ trợ tính toán tham khảo, chưa được thẩm định lâm sàng/pháp quy. Cần kiểm tra lại công thức, đơn vị, chỉ định dịch, tốc độ điều chỉnh, xét nghiệm nối tiếp và phác đồ tại cơ sở trước khi dùng trên bệnh nhân.

### Quy ước hiện dùng
- Nhóm K: trẻ <16 tuổi 0,6; nữ 16–60 tuổi 0,5; nam 16–60 tuổi 0,6; nữ >60 tuổi 0,45; nam >60 tuổi 0,5.
- Hạ Na: danh mục dịch theo ảnh nguồn đầu tiên (NaCl 0,9%, NaCl 3%, Ringer Lactate).
- Tăng Na: danh mục 5 dịch theo hướng dẫn người dùng. Tốc độ hiệu chỉnh cho tình trạng cấp/mạn cần được bác sĩ xác nhận; giao diện hiển thị cảnh báo về khác biệt giữa mốc 24 giờ và 48 giờ trong tài liệu đầu vào.
- NaHCO3: chế phẩm 4,2%, 8,4%, 1,4%; mục tiêu HCO3 ≥12 mmol/L; tốc độ tối đa hiển thị là phép quy đổi theo tài liệu nguồn, không phải khuyến cáo áp dụng cho mọi bệnh nhân.
