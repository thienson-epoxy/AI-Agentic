# HƯỚNG DẪN SỬ DỤNG APP CHẤM CÔNG & CHI PHÍ KỸ THUẬT (SƠN CÔNG NGHIỆP)

> **File App:** `cham-cong-cong-nghiep.html`  
> **Đối tượng áp dụng:** 4 Kỹ thuật viên thi công công trình + Bộ phận Kế toán  
> **Chi phí vận hành:** **0 đồng** (dùng chung Firebase Realtime Database của Thiên Sơn Epoxy tại nhánh riêng `son_cong_nghiep/cham_cong_v1`, ảnh hóa đơn tự nén nhẹ ~60–100KB ngay trên điện thoại).

---

## 1. Tài khoản & Mã PIN mặc định

| Vai trò | Họ và tên | Lương ngày | BHXH (10.5%) | Mã PIN mặc định |
|---|---|---:|---:|:---:|
| Kỹ thuật | **Mạch Văn Khanh** | 650.000đ | 557.550đ | `1111` |
| Kỹ thuật | **Lê Ngọc Hường** | 600.000đ | 557.550đ | `2222` |
| Kỹ thuật | **Ngân Văn Tuấn** | 500.000đ | 557.550đ | `3333` |
| Kỹ thuật | **Mạch Văn Khải** | 650.000đ | 557.550đ | `4444` |
| **Kế toán / Quản trị** | **Ms Hà / Boss** | — | — | `9999` |

*(Khuyến nghị: Kế toán vào tab **Cài đặt** để đổi mã PIN quản trị `9999` sau khi đưa vào sử dụng chính thức.)*

---

## 2. Hướng dẫn cho Kỹ thuật viên (trên điện thoại)

1. **Đăng nhập 1 lần duy nhất**: Mở app ➔ chạm vào tên mình ➔ bấm 4 số PIN. Điện thoại sẽ **tự nhớ đăng nhập**, lần sau mở lên là dùng luôn.
2. **Nguyên tắc giờ chót & không chấm công (BẮT BUỘC)**:
   - Công và chi phí của ngày nào phải gửi **muộn nhất là 12:00 trưa ngày hôm sau** (tính theo giờ chuẩn máy chủ, không thể chỉnh lùi giờ điện thoại).
   - **Không chấm công** (hoặc quá 12:00 trưa) = **Nghỉ không lương, không hỗ trợ phí sinh hoạt**.
3. **Cách báo hằng ngày (chỉ mất 15 giây)**:
   - Chọn thẻ **Hôm nay** hoặc **Hôm qua** (nếu chưa qua 12h trưa).
   - **Bước 1 — Chấm công**: Chọn 1 trong 4 nút:
     - `✅ Đủ công (1 ngày)`
     - `🌗 Nửa công (0.5 ngày)`
     - `⏳ Nghỉ chờ việc (Hỗ trợ 120k/người)` — dùng khi nghỉ gián đoạn, chờ thi công (cần Kế toán duyệt).
     - `❌ Nghỉ phép (Không lương)`
   - **Giờ tăng ca (nếu có)**: Chạm chọn trực tiếp trên 1 dòng từ `0.5h` đến `4h` (chạm lại lần nữa để bỏ chọn nếu không tăng ca).
   - Nhập **Tên công trình** ➔ bấm **`GỬI CHẤM CÔNG`**.
   - **Bước 2 — Báo chi phí mua ngoài (nếu có)**: Bấm **`THÊM KHOẢN CHI PHÍ`** ➔ chọn loại chi (`Đổ xăng`, `Mua vật tư lẻ`, `Sửa xe/máy`, `Ship đồ`, `Nhà nghỉ`, `Khác`) ➔ nhập số tiền ➔ **chụp ảnh hóa đơn** ➔ bấm **`GỬI KHOẢN CHI PHÍ`**.
4. **Xem lại tháng**: Chạm tab **`Lịch sử tháng`** ở đáy màn hình để xem tổng công, tăng ca và chi phí đã được Kế toán duyệt.

---

## 3. Hướng dẫn cho Kế toán (Ms Hà / Boss)

- **Tab `Duyệt`**:
  - Kiểm tra danh sách chấm công & chi phí đang **Chờ duyệt** (có giờ gửi thực tế và ảnh hóa đơn bấm phóng to).
  - Bấm **`✔ Duyệt`** (ngày thường), **`🎉 Duyệt Lễ (×2/×3)`** (nếu là ngày lễ), **`✏️ Sửa`** (chỉnh công/tăng ca/số tiền kèm lý do), hoặc **`✖ Từ chối`**.
  - Có nút **`➕ Chấm hộ / Bổ sung (Quá hạn)`** để Kế toán xử lý các trường hợp ngoại lệ sau 12h trưa.
- **Tab `Tạm ứng`**: Ghi nhận các khoản tạm ứng lương (`TIỀN NHẬN`) cho từng KTV.
- **Tab `Bảng lương`**: Tự động tính lương đúng công thức file `_Bảng lương T11.2026` (chỉ tính các khoản **Đã duyệt**) + nút **`📥 Xuất Excel (4 Sheet)`** tải về file `.xlsx` gồm đủ 4 sheet:
  1. `Bang_luong_Txx`
  2. `Cham_cong_Txx`
  3. `Tang_ca_Txx`
  4. `Chi_phi_mua_ngoai`
- **Tab `Cài đặt`**:
  - Bật/tắt quy định **Bắt buộc chụp ảnh hóa đơn khi báo chi phí**.
  - Thêm/sửa/đóng băng KTV (lương ngày, BHXH, mã PIN) — giữ nguyên dữ liệu cũ.
  - Sao lưu toàn bộ dữ liệu dạng file `.json` về máy tính.

---

## 4. Cách mở trên điện thoại cho KTV

- Hiện file đang lưu cục bộ tại thư mục `Bang_luong`.
- Để 4 KTV mở trực tiếp trên điện thoại mọi lúc mọi nơi, chỉ cần **Boss phê duyệt deploy** file `cham-cong-cong-nghiep.html` lên hosting web hiện có của Thiên Sơn Epoxy (cùng chỗ với `cham-cong-1.html` mảng dân dụng) rồi gửi link cho KTV lưu ra màn hình chính điện thoại (Add to Home Screen).
