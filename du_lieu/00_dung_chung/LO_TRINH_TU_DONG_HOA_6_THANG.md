# LỘ TRÌNH TỰ ĐỘNG HÓA 6 THÁNG — THIÊN SƠN EPOXY

> **Trạng thái**: Chính thức phê duyệt (Boss duyệt thực thi ngày 11/12/2026 — vận hành thực tế rồi điều chỉnh dần)  
> **Nguyên tắc bất biến**: **AI làm 95%, Boss giữ 5% nút duyệt cuối** — Tiết kiệm, Đơn giản, Dễ trước — Giữ cứng **4 điều cấm** (*không tự deploy production, không tự gửi báo giá/sửa hợp đồng, không tự chi tiền/bật ads, không xóa file*).

---

## CHẶNG 1: THÁNG 1 – 2 (CHUẨN HÓA & SINH TIỀN NGAY — CHI PHÍ: 0Đ)
1. **Mảng Sơn Dân Dụng (`TS-GDDD`)**:
   - Vận hành đều Skill `TS-KDDD-CSKH-ONLINE` + Hệ thống 7 cổng (`BAN_DO_HE_THONG_DAN_DUNG.md`).
   - Áp dụng **AI nhìn ảnh (Vision)**: khách gửi ảnh nhà vệ sinh ➔ gợi ý phương án & phối ảnh **Before/After theo mã màu** để kích thích chốt đơn.
   - Cơ chế báo giá **tức thì**: giai đoạn đầu Boss kiểm tra độ chính xác của Cổng báo giá, sau đó chuyển sang **duyệt 1 chạm** (*AI báo duyệt ➔ Boss xác nhận OK ➔ gửi khách ngay*).
2. **Mảng Sơn Công Nghiệp (`TS-GDCN`)**:
   - Đưa Form [khao-sat-nha-xuong.html](file:///d:/AI%20agent%20antigravity%20GG/AI%20AGENTIC/du_lieu/02_son_cong_nghiep/01_khao_sat/khao-sat-nha-xuong.html) vào khảo sát thực tế (kết hợp ghi âm 30 giây tại xưởng ➔ điền nhanh form).
   - Nạp bảng đơn giá vật tư/nhân công Công nghiệp vào `du_lieu/02_son_cong_nghiep/` ➔ Dựng **Bước B: Cổng Báo Giá Công Nghiệp** nạp trực tiếp file `.json` khảo sát từ `TS-KTCN`.

---

## CHẶNG 2: THÁNG 3 – 4 (TĂNG TỶ LỆ CHỐT ĐƠN & NHỊP BÁO CÁO — CHI PHÍ: 0Đ)
1. **Nhịp vàng Chốt Sale (`2 – 4 – 7 ngày`)**: Tự động nhắc lịch & soạn nháp tin nhắn kích khách chốt báo giá / chốt lịch thi công / chốt màu sau tin nhắn cuối cùng.
2. **Báo cáo định kỳ sáng Thứ 2 (08h30)** gửi Boss đúng **3 chỉ số sống còn**:
   - `1. Công nợ quá hạn` (`TS-KKTCN` & `TS-KKTDD`)
   - `2. Công trình tuần này` (`TS-KTCN` & `TS-KTDD`)
   - `3. Khách hàng đã báo giá chờ chốt` (`TS-KDCN` & `TS-KDDD`)
3. **Nhịp Hậu mãi sau nghiệm thu (`7 ngày – 6 tháng – 12 tháng`)**:
   - Nội dung: Cảm ơn khách + ảnh hướng dẫn sử dụng đúng cách + nhờ khách giới thiệu lan tỏa sản phẩm.
   - *Lưu ý*: Bảo hành chỉ kích hoạt theo sự kiện khi khách phản hồi lỗi cần xử lý.
4. **Marketing (`TS-MKT`)**: Đóng gói Skill tạo bài truyền thông đều đặn hàng tuần từ chính ảnh/video công trình thật của thợ.

---

## CHẶNG 3: THÁNG 5 – 6 (NÂNG CẤP CẤP 3 — TỰ ĐỘNG HÓA 24/7 — DUYỆT A/B TRƯỚC KHI CHI)
1. Cắm chuẩn kết nối **MCP** cho phép AI đọc trực tiếp Google Sheets công nợ & lịch thi công.
2. Chỉ khi quy trình Cấp 1–2 đã chạy mượt 100%, mới đề xuất phương án A/B thử nghiệm **n8n / Make + Zalo OA** để nhắc chốt sale & gửi báo cáo tự động 24/7 về điện thoại Boss (vẫn giữ chặt **Chốt chặn Vùng Đỏ**).
