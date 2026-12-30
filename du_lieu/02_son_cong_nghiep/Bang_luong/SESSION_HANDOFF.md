# SESSION HANDOFF — CHẤM CÔNG & BẢNG LƯƠNG SƠN CÔNG NGHIỆP (THIÊN SƠN EPOXY)

> **Cập nhật lúc**: 22/12/2026  
> **File chính**: `D:\AI agent antigravity GG\AI AGENTIC\du_lieu\02_son_cong_nghiep\Bang_luong\cham-cong-cong-nghiep.html`  
> **Firebase RTDB**: Project `thiensonepoxy-4045b` · Node gốc `son_cong_nghiep/cham_cong_v1`  
> **Cache trình duyệt**: `LOCAL_CACHE_KEY = 'TS_CN_CHAM_CONG_CACHE_V3'`  
> **Trạng thái dữ liệu**: Đã xóa sạch toàn bộ dữ liệu chạy thử (phiếu trắng sẵn sàng vận hành thực tế); bản sao dự phòng lưu tại scratch `backup_firebase_test_2026-12-19.json`.  
> **Trạng thái kiểm thử**: Đã kiểm tra chạy thực tế bằng Edge Headless — **PASS: 0 lỗi JS syntax/runtime**.

---

## 1. DANH SÁCH NHÂN SỰ HIỆN TẠI (9 NHÂN SỰ — ĐỒNG BỘ HTML & FIREBASE)
- **I. Bộ phận Văn phòng (4)**:
  - Bùi Thị Hà (`bui_thi_ha`, Kế toán, 11.000.000đ/th, BHXH 682.500đ, ăn trưa 30k/ng, PIN `5555`)
  - Triệu Thị Diệu Thúy (`trieu_thi_dieu_thuy`, NVKD, 12.000.000đ/th, BHXH 840.000đ, ăn trưa 840k/th, PIN `6666`)
  - Hoàng Phi Khanh (`hoang_phi_khanh`, NVKD, 11.000.000đ/th, BHXH 557.550đ, PIN `7777`)
  - Trần Đại Vương (`tran_dai_vuong`, KTVP, 15.000.000đ/th, BHXH 557.550đ, PIN `8888`)
- **II. Bộ phận Kỹ thuật công trình (5)**:
  - Mạch Văn Khanh (`mach_van_khanh`, KTV, 650.000đ/ng, BHXH 557.550đ, PIN `1111`)
  - Lê Ngọc Hường (`le_ngoc_huong`, KTV, 600.000đ/ng, BHXH 557.550đ, PIN `2222`)
  - Ngân Văn Tuấn (`ngan_van_tuan`, KTV, 500.000đ/ng, BHXH 557.550đ, PIN `3333`)
  - Mạch Văn Khải (`mach_van_khai`, KTV, 650.000đ/ng, BHXH 557.550đ, PIN `4444`)
  - **Lục Văn Ánh** (`luc_van_anh`, KTV, 550.000đ/ng, BHXH `0đ`, PIN `1122`)
- **Cổng quản trị**: Kế toán (`ACCOUNTANT`, PIN mặc định `9999`) · Giám đốc (`CEO`, PIN mặc định `8888`).

---

## 2. CÁC TÍNH NĂNG & CẢI TIẾN ĐÃ HOÀN THÀNH

### A. Giao diện & Trải nghiệm Mobile cho Kỹ thuật
- **Thanh chuyển Tab ghim trên đầu (`.tech-top-tabs` & `.admin-top-nav`)**: Chuyển nút `📝 Báo công & Chi phí` / `📅 Lịch sử tháng` lên dạng thanh viên thuốc ghim cố định ngay dưới Header (và bật cuộn ngang cho `.admin-top-nav` trên mobile), loại bỏ hoàn toàn thanh điều hướng sát đáy để **không bị logo `Powered by Netlify` góc dưới phải** hay thanh vuốt điện thoại che khuất nút.
- **Màn hình chọn nhân sự (`#viewLogin`)**: Nâng cấp sang dạng **thẻ ngang gọn hiện đại (2 cột)** — Avatar bo góc mềm phân màu bộ phận (Xanh dương KT / Xanh ngọc VP) + Tên rõ nét & chức vụ, tiêu đề bộ phận có vạch màu và bộ đếm (`5 người`, `4 người`), gom **2 Cổng Quản trị (Kế toán & Giám đốc)** nằm cạnh nhau trên cùng 1 hàng (`.portal-grid`), rút ngắn >40% chiều dọc (hiển thị trọn vẹn trong 1 màn hình điện thoại & desktop không cần cuộn).
- **Header & Thương hiệu**: Tiêu đề `THIÊN SƠN EPOXY - CÔNG NGHIỆP`, nhúng đúng logo gốc từ `du_lieu/00_dung_chung/logo-thien-son1.pdf` (`160×160` base64 PNG), xử lý `line-height` chống che mũ chữ tiếng Việt (`Ê`, `Ô`, `Ệ`).
- **Thông báo gộp đầu trang (`.banner-combined`)**: 2 dòng gọn trên cùng 1 khung:
  - `ℹ️ Báo công hôm nay muộn nhất vào 12:00 ngày mai`
  - `⚠️ LƯU Ý: Không chấm công = Không lương.`
- **Tách riêng 2 khu vực chấm công**:
  - **Khu 1**: Tiêu đề icon chuyên nghiệp `Chấm công Thứ ..., DD/MM` (chống bị badge `Chờ duyệt` che mất ngày trên mobile) + 4 nút trạng thái gọn hiện đại (`.work-opt`) + **Khóa thời điểm chấm công theo giờ máy chủ Firebase** (chặn ngày mai, khóa sau 12:00 hôm sau, `Đủ công` mở từ **17:00**, `Nửa công` mở từ **12:00**, `Chờ việc/Nghỉ phép` mở từ **07:00**, giờ kết thúc tăng ca không lớn hơn giờ hiện tại, chặn gửi khi mất mạng) + **Báo giờ tăng ca** nằm trên **1 dòng 3 cột** (`Bắt đầu` | `Kết thúc` | `Tăng ca`), tính **số thực chính xác**.
  - **Khu 2 (`Thông tin công trình`)**: Tinh gọn bỏ mục Ảnh tại công trình không bắt buộc; chỉ giữ Tên công trình (bắt buộc khi đi làm) + Ghi chú công việc (bắt buộc nếu tăng ca > 4h) + nút Gửi chấm công có **Hộp thoại Xác nhận nhanh 1 chạm (`#modalConfirmAttendance`)** chống chấm nhầm ngày/trạng thái.
  - **Chi phí mua ngoài (`#modalExpense`)**: **BẮT BUỘC đính kèm ảnh chứng từ** (phiếu thu, phiếu mua hàng, hóa đơn hoặc dụng cụ/thiết bị thực tế mua) với 2 nút `📷 Chụp ảnh` và `🖼️ Bộ sưu tập`.
- **Sửa triệt để lỗi tự reset form (~30–60s)**: Tách bộ đếm ngược vào `updateTechDeadlineBanner()`, thêm cơ chế `techDailyDirty` + `preserveForm` chống ghi đè khi người dùng đang nhập dở.
- **Lịch sử tháng & Bảng công cá nhân**: Hiển thị `💰 THỰC LĨNH` trên 1 dòng, rút gọn nhãn `Lương cơ bản`, cập nhật realtime theo công thức `computeMonthlyPayroll()`.

### B. Quản trị Kế toán & Giám đốc (Desktop)
- **Bảng chấm công tháng**: Đầy đủ cả **I. Văn phòng** (`renderOfficeMatrix`) và **II. Kỹ thuật** (`renderFieldMatrix`), đồng bộ hoàn toàn với bộ lọc Bộ phận (`#adminDeptFilter`) & Nhân sự (`#adminStaffFilter`) qua `onAdminFilterChange()`.
- **Bảng lương tổng hợp 1 màn hình (`#payrollTable`)**: Giữ 1 dòng cho 11 tiêu đề ngắn, chỉ tách 2 dòng cho 4 cột hẹp (`Công/chuẩn`, `Công/thực tế`, `Chờ việc/(100.000đ)`, `Chi phí/duyệt`), xuất Excel 4 sheet. Chế độ hỗ trợ nghỉ chờ việc đồng bộ toàn hệ thống = **100.000đ/ngày** (`STANDBY_ALLOWANCE = 100000`).
- **Phân quyền 3 cấp (`STAFF` / `ACCOUNTANT` / `CEO`)**: Khóa sổ tháng, Audit Log, Tạm ứng 3 bước (`pending` ➔ `approved` bởi CEO ➔ `disbursed` bởi KT/CEO; bảng lương chỉ trừ `disbursed`).
- **Ẩn nhân sự ngừng làm việc theo Tháng/Năm (chỉ Cổng Giám đốc)**:
  - Trường `inactiveFromMonth` (`YYYY-MM`) + bộ hàm `staffHasMonthActivity()`, `isStaffVisibleInMonth()`, `isStaffVisibleForLogin()`, `getSortedStaffForMonth()`.
  - Quy tắc: Tháng chọn **không có phát sinh** công/chi phí/tạm ứng/thưởng-phạt ➔ **ẩn ngay** khỏi bảng chấm công, bảng lương, xuất Excel & bộ lọc; **có phát sinh** ➔ **vẫn giữ trong tháng đó** để quyết toán và **tự động ẩn từ tháng tiếp theo**; các tháng trước giữ nguyên lịch sử.
  - Thao tác nhanh bằng nút `🚫 Ẩn / Nghỉ` (`#modalHideStaff` có xem trước phát sinh) và `✅ Mở lại` tại Tab **Cài đặt & Nhân sự** (ghi Audit Log, không xóa dữ liệu).

---

## 3. LƯU Ý KỸ THUẬT MÔI TRƯỜNG
- Máy Windows hiện **không có `node`** trên PATH; kiểm tra lỗi JS bằng **Edge Headless**:
  `msedge.exe --headless --disable-gpu --enable-logging=stderr --v=0 --virtual-time-budget=3000 --dump-dom "file:///..."`
- Python có sẵn `fitz` (PyMuPDF), `PIL`, `openpyxl`.

---

## 4. LỆNH GỢI Ý MỞ PHIÊN CHAT MỚI (TIẾT KIỆM TOKEN)
```text
Đọc file "D:\AI agent antigravity GG\AI AGENTIC\du_lieu\02_son_cong_nghiep\Bang_luong\SESSION_HANDOFF.md" để nắm bối cảnh, sau đó thực hiện: [nhập yêu cầu mới của Sếp]
```
