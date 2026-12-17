# SESSION HANDOFF — CHẤM CÔNG & BẢNG LƯƠNG SƠN CÔNG NGHIỆP (THIÊN SƠN EPOXY)

> **Cập nhật lúc**: 16/12/2026  
> **File chính**: `D:\AI agent antigravity GG\AI AGENTIC\du_lieu\02_son_cong_nghiep\Bang_luong\cham-cong-cong-nghiep.html`  
> **Firebase RTDB**: Project `thiensonepoxy-4045b` · Node gốc `son_cong_nghiep/cham_cong_v1`  
> **Trạng thái kiểm thử**: Đã kiểm tra chạy thực tế bằng Edge Headless — **0 lỗi JS syntax/runtime**.

---

## 1. CÁC HẠNG MỤC ĐÃ HOÀN THÀNH TRONG `cham-cong-cong-nghiep.html`

### A. Bảng chấm công tháng (Văn phòng + Kỹ thuật) & Bảng lương 1 màn hình
- **Chấm công Văn phòng**: Tách rõ `—` (`value=""` — Chưa chấm, xóa bản ghi khỏi Firebase, Chấm nhanh chỉ điền vào ô `—`) vs `0` (`value="unpaid"` — Nghỉ không lương, nền đỏ `.m-val-unpaid`, không bị ghi đè khi chấm nhanh); cột `Nghỉ KL (0)` & huy hiệu `⚠️ Còn X ô chưa chấm (—) đến hôm nay`.
- **Bảng chấm công Kỹ thuật theo tháng** (`#fieldMatrixCard` / `renderFieldMatrix()`): Hiển thị ma trận đủ ngày trong tháng cho Bộ phận Kỹ thuật công trình (công ngày `1`/`0,5`, tăng ca `+Xh`, chờ việc `CV`, nghỉ không lương `0`, phiếu chờ duyệt `⏳`), kèm 5 cột tổng hợp (`Đi làm`, `Giờ TC`, `Chờ việc`, `Nghỉ KL`, `Chờ duyệt`). Bấm vào từng ô để **Sửa** hoặc **Chấm hộ** trực tiếp; đồng bộ hoàn chỉnh với bộ lọc **Bộ phận** và **Nhân sự** phía trên.
- **Bảng lương tổng hợp 1 màn hình** (`#payrollTable`): Giữ 1 dòng cho tiêu đề ngắn, chỉ tách 2 dòng cho 4 cột hẹp (`Công/chuẩn`, `Công/thực tế`, `Chờ việc/(120.000đ)`, `Chi phí/duyệt`), làm mờ số `0`, nổi bật cột `Thực lĩnh` và tự ẩn thanh cuộn ngang khi vừa 1 màn hình.

### B. Phân quyền 3 cấp (`STAFF` / `ACCOUNTANT` / `CEO`) & Bảo mật Nhân sự/Cài đặt
- **Màn hình đăng nhập**: Tách 2 nút quản trị:
  - **📊 Cổng Kế toán (`ACCOUNTANT`)**: Giữ nguyên PIN Kế toán hiện tại (mặc định `9999`, tương thích ngược role `ADMIN`).
  - **👑 Cổng Quản trị Giám đốc (`CEO`)**: PIN riêng (mặc định **`8888`**, đổi được tại `⚙️ Nhân sự & Cài đặt`).
- **Tab `🛡️ Giám sát (CEO)`** *(chỉ CEO)*:
  - 3 thẻ KPI bấm nhảy nhanh: **💸 Tạm ứng chờ GĐ duyệt**, **⏳ Phiếu chờ Kế toán duyệt + ô VP chưa chấm (`—`)**, **💰 Tổng thực lĩnh tháng & trạng thái khóa sổ**.
  - **Nhật ký thao tác (Audit Log)** lưu tại `auditLogs/` trên Firebase cho mọi thao tác duyệt/sửa/tạm ứng/nhân sự/khóa sổ.
- **🔒 Khóa sổ tháng / 🔓 Mở khóa** *(chỉ CEO)*: Lưu tại `settings/lockedMonths/{YYYY-MM}`; tháng đã khóa sẽ chặn Kế toán & Nhân viên chỉnh sửa.
- **Tab `⚙️ Nhân sự & Cài đặt`**:
  - **CEO**: Toàn quyền thêm/sửa nhân sự, lương CB, BHXH, ăn trưa, quy định ảnh hóa đơn, đổi PIN KT & PIN CEO.
  - **Kế toán**: **Chỉ xem (Read-only)** — ẩn mã PIN (`••••`), ẩn nút Thêm/Sửa và khóa checkbox cài đặt.

### C. Tăng ca nhập tay kiểu hẹn giờ (`13h30`) & Cảnh báo chấm công nổi bật
- Nhãn **`Bắt đầu`** và **`Kết thúc`** ở cả Cổng Nhân viên (`inputOtStartH/M`, `inputOtEndH/M`) và Popup Sửa/Chấm hộ (`editAttOtStartH/M`, `editAttOtEndH/M`).
- **Cải thiện thao tác & giao diện hiện đại**: Chạm bất kỳ đâu trong ô đều focus đúng vị trí, bôi đen tự động khi chạm (chống mất chọn khi nhả chuột/chạm), bỏ khóa `maxlength="2"` để gõ đè số mới hoặc dán `1730` mượt mà; nút **`✕` xóa nhanh** từng ô và nút **`✕ Xóa tăng ca`**; bấm Backspace xuyên suốt giữa các ô (từ Kết thúc lùi về Bắt đầu); phân biệt rõ chữ gợi ý mờ vs số đã nhập.
- Làm tròn nấc `0,5 giờ` theo đúng quy tắc: **`< 15 phút` làm tròn xuống, `≥ 15 phút` làm tròn lên** (`Math.floor((diffMin + 15) / 30) * 0.5`), hỗ trợ tăng ca qua đêm (tối đa 16h). Đã bỏ hoàn toàn phần hiển thị/lưu giờ tăng ca cũ.
- **Khung cảnh báo nổi bật** (`.rule-alert-danger` nền đỏ-cam, viền trái đỏ đậm, chữ in đậm gạch chân): **`⚠️ LƯU Ý QUAN TRỌNG: Không chấm công = Nghỉ không lương, không hỗ trợ phí sinh hoạt`** giúp Kỹ thuật dễ nhìn và thực hiện đúng.

### D. Quy trình Tạm ứng 3 bước (Phương án A — Chặt dòng tiền)
- **Bước 1 (`pending` — `🟡 Chờ GĐ duyệt`)**:
  - Nhân viên tự bấm **`💸 Đề nghị tạm ứng`** ngay tại Tab Lịch sử (có tóm tắt công đã duyệt & tổng đã ứng; được Hủy khi đang `pending`).
  - Kế toán có khung **`💸 Tạo đề nghị tạm ứng (Kế toán tạo hộ)`** trên Tab Tạm ứng.
  - **Cổng CEO**: Đã **ẩn hoàn toàn** khung Tạo đề nghị tạm ứng (`#advCreateCard`), danh sách phiếu mở rộng toàn màn hình.
- **Bước 2 (`approved` — `🔵 Đã duyệt · Chờ chi`)**: Chỉ **CEO** được bấm `✔ GĐ Duyệt` / `✖ Từ chối` (trên mỗi phiếu có sẵn số công đã duyệt & tổng đã chi ứng tháng đó).
- **Bước 3 (`disbursed` — `🟢 Đã chi`)**: Kế toán (hoặc CEO) bấm `💵 Xác nhận Đã chi` (có ghi chú CK/tiền mặt).
- **Bảng lương (`computeMonthlyPayroll`) & Xuất Excel (Sheet 4)**: Chỉ trừ các khoản ở trạng thái `disbursed` *(dữ liệu cũ không có `status` mặc định được tính là `disbursed` nhờ `resolveAdvanceStatus()`)*.

### E. Bảng công & Lương cá nhân (Realtime) cho từng nhân sự
- Tại **Cổng Nhân viên ➔ Tab Lịch sử**, thêm thẻ **`📊 Bảng công & Lương của tôi (Realtime)`** (`renderTechPersonalPayslip`) dùng chung công thức `computeMonthlyPayroll()` + **Lịch công từng ngày trong tháng** (`#techMyDayGrid`), tự động cập nhật trực tiếp khi Firebase thay đổi.

---

## 2. GHI CHÚ HỆ THỐNG SƠN DÂN DỤNG (ĐÃ HOÀN TẤT TRƯỚC ĐÓ TRONG CÙNG PHIÊN)
- Thư mục: `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG\` (đã đóng gói `Web_ThienSon_Epoxy.zip`, PASS 7/7 cổng).

---

## 3. LỆNH GỢI Ý ĐỂ MỞ PHIÊN CHAT MỚI (TIẾT KIỆM TOKEN)
```text
Đọc file "D:\AI agent antigravity GG\AI AGENTIC\du_lieu\02_son_cong_nghiep\Bang_luong\SESSION_HANDOFF.md" để nắm bối cảnh, sau đó thực hiện: [nhập yêu cầu mới của Sếp]
```
