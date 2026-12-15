# HƯỚNG DẪN SỬ DỤNG APP CHẤM CÔNG & BẢNG LƯƠNG (SƠN CÔNG NGHIỆP)

> **File App:** `cham-cong-cong-nghiep.html`  
> **Đối tượng áp dụng:** Bộ phận Văn phòng (4 nhân sự, gồm Trần Đại Vương) + Bộ phận Kỹ thuật công trình (4 nhân sự) + Cổng Kế toán / Quản trị  
> **Chi phí vận hành:** **0 đồng** (Firebase Realtime Database sẵn có của Thiên Sơn Epoxy tại nhánh riêng `son_cong_nghiep/cham_cong_v1`, ảnh hóa đơn tự nén nhẹ ~60–100KB).

---

## 1. Tài khoản & Mã PIN mặc định

### I. Bộ phận Văn phòng (Lương tháng — Công chuẩn mặc định 25 ngày/tháng)
| Họ và tên | Chức vụ | Lương CB / tháng | Phụ cấp ăn trưa | BHXH (10.5%) | Mã PIN |
|---|---|---:|---:|---:|:---:|
| **Bùi Thị Hà** | Kế toán | 11.000.000đ | 30.000đ/ngày làm | 682.500đ | `5555` |
| **Triệu Thị Diệu Thúy** | NVKD | 12.000.000đ | 840.000đ/tháng | 840.000đ | `6666` |
| **Hoàng Phi Khanh** | NVKD | 11.000.000đ | 0đ | 557.550đ | `7777` |
| **Trần Đại Vương** | Kỹ thuật VP | 15.000.000đ | 0đ | 557.550đ | `8888` |

### II. Bộ phận Kỹ thuật công trình (Lương ngày)
| Họ và tên | Chức vụ | Lương CB / ngày | Hỗ trợ chờ việc | BHXH (10.5%) | Mã PIN |
|---|---|---:|---:|---:|:---:|
| **Mạch Văn Khanh** | KTV | 650.000đ | 120.000đ/ngày duyệt | 557.550đ | `1111` |
| **Lê Ngọc Hường** | KTV | 600.000đ | 120.000đ/ngày duyệt | 557.550đ | `2222` |
| **Ngân Văn Tuấn** | KTV | 500.000đ | 120.000đ/ngày duyệt | 557.550đ | `3333` |
| **Mạch Văn Khải** | KTV | 650.000đ | 120.000đ/ngày duyệt | 557.550đ | `4444` |

### III. Cổng Kế toán / Quản trị (Ưu tiên Máy tính)
- **Tài khoản:** `Kế toán / Quản trị` — Mã PIN mặc định: **`9999`** *(nên đổi trong tab Cài đặt sau khi triển khai)*.

---

## 2. Hướng dẫn cho Kỹ thuật viên công trình (Điện thoại)

1. **Đăng nhập 1 lần**: Chọn tên trong mục *Kỹ thuật công trình* ➔ nhập 4 số PIN (máy tự nhớ cho lần sau).
2. **Nguyên tắc giờ chót & không chấm công (BẮT BUỘC)**:
   - Báo công & báo chi phí muộn nhất **12:00 trưa ngày hôm sau** (theo giờ máy chủ).
   - **Không chấm công** (hoặc quá 12:00 trưa) = **Nghỉ không lương, không hỗ trợ phí sinh hoạt**.
3. **4 nút chấm công & Dải tăng ca 1 dòng**:
   - `✅ Đủ công (1 ngày)` · `🌗 Nửa công (0.5 ngày)` · `⏳ Nghỉ chờ việc (Hỗ trợ 120k/người)` · `❌ Nghỉ phép (Không lương)`.
   - Tăng ca chọn nhanh trên 1 dòng từ `0.5h` đến `4h` (chạm lại để bỏ chọn).
   - Chi phí mua ngoài: bấm **`➕ THÊM KHOẢN CHI PHÍ`**, chọn loại chi, nhập tiền, chụp ảnh hóa đơn.

---

## 3. Hướng dẫn cho Kế toán / Quản trị (Ưu tiên Máy tính)

Giao diện tự động mở rộng toàn màn hình máy tính (tới `1640px`), có thanh menu ngang trên cùng gồm **5 tab**:

1. **`✅ Duyệt hằng ngày`**: Bố cục **2 cột song song** (trái: Chấm công & Tăng ca · phải: Chi phí mua ngoài), lọc được theo Bộ phận / Nhân sự / Tháng. Duyệt 1 chạm, đánh dấu Lễ (`×200%/×300%`), Sửa, Từ chối hoặc Chấm hộ.
2. **`🏢 Chấm công Văn phòng`**:
   - **Quy định giờ làm việc**: Bắt đầu trước **08:30**, kết thúc sau **17:00**; **Thứ 7 làm giờ như ngày thường nhưng chỉ làm 2 tuần/tháng**.
   - Nhân sự Văn phòng mở app có sẵn 2 nút **`🟢 Bắt đầu`** và **`🔵 Kết thúc`** (tự ghi giờ chuẩn máy chủ, tự tính số phút đi muộn / về sớm và bộ đếm `Thứ 7 tháng này: X / 2`).
   - Trên ma trận chấm công tháng (ngày 1–31): hiển thị cột **`T7 (2/th)`** và **`Muộn/Sớm`**; rê chuột vào ô ngày để xem chi tiết giờ Vào – Ra; bấm **`⚡ Chấm nhanh T2–T6 + 2 Thứ 7`** để điền nhanh cả tháng.
   - Bấm vào từng ô ngày để xoay vòng: `1` (Đi làm) ➔ `0.5` (Nửa ngày) ➔ `P` (Nghỉ phép hưởng lương) ➔ `L` (Nghỉ lễ hưởng lương) ➔ `0` (Nghỉ không lương).
   - Chỉnh được **Công chuẩn của từng tháng** (mặc định 24 ngày).
3. **`💵 Tạm ứng`**: Ghi nhận khoản tạm ứng lương (`TIỀN NHẬN`) cho cả Văn phòng & Kỹ thuật.
4. **`📊 Bảng lương & Xuất Excel`**: Bảng lương mở rộng chiều ngang hiển thị đầy đủ tất cả các cột cho cả **I. Bộ phận Văn phòng** & **II. Bộ phận Kỹ thuật công trình** (nhập trực tiếp được cột *Thưởng % DT*), kèm nút **`📥 Xuất Excel chuẩn 4 Sheet`**.
5. **`⚙️ Cài đặt nhân sự`**: Thêm/sửa/đóng băng nhân sự, đổi PIN, bật/tắt bắt buộc ảnh hóa đơn, sao lưu JSON.
