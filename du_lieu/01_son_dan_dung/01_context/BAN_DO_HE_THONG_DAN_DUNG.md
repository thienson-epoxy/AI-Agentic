# BẢN ĐỒ HỆ THỐNG SƠN DÂN DỤNG — THIÊN SƠN EPOXY (1 TRANG)

> **QUY TẮC TIẾT KIỆM TOKEN**: Mọi AI Agent làm việc mảng Sơn Dân Dụng (`TS-GDDD`, `TS-KDDD`, `TS-KTDD`, `TS-KKTDD`) **đọc file này trước**. Chỉ mở [CONTEXT.md](./CONTEXT.md) (450 dòng) khi cần sửa code hoặc tra công thức chi tiết. **Không sửa/xóa file gốc khi chưa có lệnh duyệt của Boss.**

---

## 1. BẢN ĐỒ 7 CỔNG WEB APP (`du_lieu/01_son_dan_dung/04_web_app/`)

| STT | File Web App | Chức năng chính | Phòng ban AI phụ trách & Luồng phối hợp |
|---:|---|---|---|
| 1 | `index.html` | Trang chủ điều hướng toàn bộ hệ thống | `TS-GDDD` (Giám đốc dân dụng) |
| 2 | `bao-gia-1.html` | Báo giá thi công sơn dân dụng (nhà vệ sinh, ban công, sàn...) | `TS-KDDD` (Kinh doanh dân dụng) |
| 3 | `danh-sach-1.html` | Danh sách theo dõi dự án, lịch đợt thi công & công nợ | Dùng chung: `TS-GDDD` + `TS-KDDD` + `TS-KKTDD` |
| 4 | `ky-thuat-1.html` | Quản lý lịch & thông tin kỹ thuật thi công | `TS-KTDD` (Kỹ thuật dân dụng) |
| 5 | `kho-vat-tu-1.html` | Quản lý nhập – xuất – tồn kho vật tư | `TS-KKTDD` (Kho, kế toán dân dụng) |
| 6 | `ban-vat-tu-1.html` | Gồm **2 cổng nhỏ**: *Báo giá vật tư* & *Theo dõi đơn bán vật tư* | `TS-KDDD` (báo giá, chốt đơn, nhận thanh toán) ➔ `TS-KKTDD` (đặt hàng, xuất vật tư — **link thẳng sang `kho-vat-tu-1.html`**) |
| 7 | `cham-cong-1.html` | Chấm công & tính lương thợ theo quận/huyện | `TS-KTDD` (chấm công) ➔ `TS-KKTDD` (tính lương) |

---

## 2. CẤU TRÚC 5 THƯ MỤC DỮ LIỆU (`du_lieu/01_son_dan_dung/`)

| Thư mục | Nội dung lưu trữ | Ghi chú sử dụng |
|---|---|---|
| `01_context/` | Bản đồ này + `CONTEXT.md` + `CONTEXT_BAO_GIA_THI_CONG.md` + `CONTEXT_DANH_SACH_LIEN_KET_1.md` + `HUONG_DAN_SU_DUNG.md` | Các file `CONTEXT*.md` là bản tham chiếu kỹ thuật sâu (lưu ý: đường dẫn trong file cũ là bản gốc bên ngoài). |
| `02_gia_du_toan_vat_tu/` | 7 file Excel bảng giá, dự toán, cơ chế KD, danh sách quận/huyện, đại lý | *Cần chuẩn hóa bước sau*: đánh dấu 1 file giá chuẩn duy nhất. |
| `03_luong_cham_cong/` | 4 file quy tắc tính lương & quy định chấm công | Dữ liệu chuẩn cho cổng `cham-cong-1.html`. |
| `04_web_app/` | 7 file HTML của Hệ thống 7 cổng | Bản đang quản trị trong hệ thống `AI AGENTIC`. |
| `05_anh_khuyen_cao/` | 9 ảnh hướng dẫn, kiểm tra bề mặt, ưu điểm sơn nhà vệ sinh | Tài liệu gửi tư vấn & hướng dẫn khách hàng. |

---

## 3. CHỐT CHẶN AN TOÀN BẮT BUỘC
- ❌ Không tự gửi báo giá / hợp đồng / phiếu lương cho khách hoặc thợ khi chưa có duyệt của Boss.
- ❌ Không tự ý sửa công thức tài chính trong 7 file HTML hoặc xóa bất kỳ file gốc nào.
- ✅ Mọi thay đổi đều phải tạo bản nháp / đề xuất đạt **≥ 90 điểm** và chờ Boss duyệt.

*Cập nhật lần cuối: 07/12/2026 — Phê duyệt bởi Boss (TS-DD-20261207-01).*
