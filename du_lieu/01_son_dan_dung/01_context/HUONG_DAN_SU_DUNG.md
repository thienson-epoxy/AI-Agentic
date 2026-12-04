# 📖 HƯỚNG DẪN SỬ DỤNG VÀ QUẢN LÝ HỆ THỐNG BÁO GIÁ & THEO DÕI DỰ ÁN
**Công Ty Sơn Epoxy Thiền Sơn**

---

## 🚀 1. CẤU TRÚC THƯ MỤC HỆ THỐNG (ĐÃ TỐI ƯU GỌN GÀNG)

Toàn bộ thư mục dự án `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG\` đã được sắp xếp khoa học thành 4 phần chính:

| Thư mục / Tệp tin | Vai trò & Hướng dẫn sử dụng |
| :--- | :--- |
| 📄 `index.html` | **Trang Chủ Điều Hướng**: Mở trang này để có menu lựa chọn nhanh giữa Báo Giá và Danh Sách Liên Kết. |
| 📄 `bao-gia-1.html` | **Trình Lập Báo Giá Thi Công (Trực tuyến)**: Dùng để nhập dữ liệu khách hàng, tính toán đơn giá tự động theo m2/quận huyện, chọn màu sắc & lịch thi công đợt, sau đó **Chuyển File Theo Dõi** sang danh sách liên kết. |
| 📄 `danh-sach-1.html` | **Trình Theo Dõi & Danh Sách Liên Kết**: Nơi toàn bộ đội ngũ cấp quyền xem trực tuyến, lọc thời gian (tuần/tháng/khoảng ngày), theo dõi công nợ, tạm ứng, và **Sao chép tóm tắt Zalo** (chia đợt thi công). |
| 📦 `Web_ThienSon_Epoxy.zip` | **Tệp Nén Đóng Gói Deploy Netlify**: Dùng tệp zip này kéo thả lên Netlify để xuất bản hệ thống trực tuyến. |
| 📁 `MAU_BAO_GIA/` | Thư mục liên kết ứng dụng Báo Giá. |
| 📁 `MAU_LIEN_KET/` | Thư mục liên kết ứng dụng Danh Sách Liên Kết. |
| 📁 `TAILIEU_EXCEL_DOCS/` | Chứa tất cả các tệp dự toán tính toán Excel (`.xlsx`) và tài liệu hướng dẫn Word (`.docx`). |
| 📁 `PHIENBAN_LICHSU_BACKUP/` | Thư mục lưu trữ an toàn toàn bộ các file bản sao cũ (25.08, Mốc Gốc...), đảm bảo gốc không bị mất nhưng thư mục làm việc luôn gọn gàng. |

---

## 🎨 2. CÁCH NÂNG CẤP BỐ TRÍ MÀU SẮC & LỊCH THI CÔNG TRÊN BÁO GIÁ

- Phần chọn **Lựa chọn màu sắc**, **Thuế VAT (8%)**, **Lịch thi công (Thứ)** và **Lịch thi công (Ngày)** được thiết kế chuẩn dạng **2x2 Ô chọn sẵn (Dropdown)** gọn đẹp ngay trên thẻ **Khu vực thi công**.
- **Tính năng tự động kế thừa (Smart-Inheritance)**:
  1. Thay đổi thông tin màu/lịch tại **Khu vực 1** -> Hệ thống tự động gán xuống **Khu vực 2, 3...**
  2. Nếu khu vực 2 dùng màu hoặc lịch khác, bạn chỉ cần chọn lại dropdown tại Khu vực 2.

---

## ☁️ 3. ĐỒNG BỘ CLOUD FIREBASE & DEPLOY NETLIFY

1. **Đồng bộ thời gian thực (Real-time Cloud Sync)**: Tất cả thành viên được cấp quyền khi mở `danh-sach-1.html` đều nhìn thấy dữ liệu tức thì được cập nhật bởi bất kỳ ai từ `bao-gia-1.html`.
2. **Cập nhật trang web Netlify**:
   - Chỉ cần chọn tệp `Web_ThienSon_Epoxy.zip` ở thư mục gốc và kéo thả vào trang quản trị Netlify (`Deploys` tab).
