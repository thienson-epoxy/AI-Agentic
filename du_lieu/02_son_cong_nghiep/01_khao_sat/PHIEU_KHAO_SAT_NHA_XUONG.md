# PHIẾU TIẾP NHẬN & KHẢO SÁT NHÀ XƯỞNG CHUẨN — MẢNG SƠN CÔNG NGHIỆP (`TS-GDCN`)

> **Trạng thái**: Chính thức áp dụng (Boss đã duyệt — 09/12/2026)  
> **Phạm vi**: `TS-KDCN` (Kinh doanh công nghiệp) & `TS-KTCN` (Kỹ thuật công nghiệp)  
> **Công cụ nhập liệu offline (0 đồng, 0 Token)**: Mở trực tiếp file [khao-sat-nha-xuong.html](file:///d:/AI%20agent%20antigravity%20GG/AI%20AGENTIC/du_lieu/02_son_cong_nghiep/01_khao_sat/khao-sat-nha-xuong.html) trên máy tính hoặc điện thoại.

---

## 1. CHỐT CHẶN BẮT BUỘC (THIẾU = DỪNG, CHƯA LÊN BÁO GIÁ)
Tuyệt đối **KHÔNG** chuyển sang bước xây dựng giá / lên báo giá nếu thiếu bất kỳ mục nào sau đây:
1. **Địa điểm thi công** (xác định chi phí vận chuyển máy móc, nhân công).
2. **Danh sách hạng mục & Khối lượng thực tế** (tách rõ từng hạng mục: `Sàn`, `Tường`, `Vách`, `Ram dốc`, `Bể`, `Lối đi / Kẻ vạch`, `Khác`).
3. **Đánh giá tình trạng bề mặt theo `%` đạt tiêu chuẩn** cho từng hạng mục theo đúng cấu trúc soi chiếu 1 dòng:
   - `[Hạng mục] - [Bề mặt: Bê tông / Sàn đã sơn / Khác] - [Mới / Cũ] - [Đạt ...% (Xấu ...%)]`
4. **Ảnh / Video thực tế** (nền, tường, vách).
5. Nếu hạng mục rơi vào **Trường hợp 2 (Nền xấu > 30%)**: bắt buộc có **đề xuất phương án xử lý cụ thể của `TS-KTCN`**.

---

## 2. QUY ƯỚC 2 NGƯỠNG XỬ LÝ NỀN THEO `%` (DO `TS-KTCN` ĐÁNH GIÁ THỰC TẾ)
`% Mức xấu = 100% - % Đạt tiêu chuẩn`

| Mức đánh giá | Ngưỡng | Quy tắc xử lý & Căn cứ tính phát sinh |
|---|---|---|
| **Tiêu chuẩn (100%)** | Xấu `0%` | Thi công theo quy trình tiêu chuẩn. Không phát sinh. |
| **Trường hợp 1** | **Xấu 1% – 30%** *(Đạt 70% – 99%)* | Giữ quy trình sơn tiêu chuẩn, tính phát sinh tăng `%` Vật tư, `%` Nhân công *(mặc định gợi ý bằng `% mức xấu`, kỹ thuật sửa tay theo thực tế)* + Chi phí khác + Ghi chú chi tiết. |
| **Trường hợp 2** | **Xấu > 30%** *(Đạt < 70%)* | **CẢNH BÁO — CẦN BƯỚC XỬ LÝ RIÊNG**: Kỹ thuật bắt buộc chọn/ghi chú cụ thể: **Mài toàn bộ / Mài điểm**; **Thêm số lớp sơn** hoặc **Thêm vật liệu xử lý khác** (vữa ngăn ẩm, vữa xử lý...) + Đề xuất `%` phát sinh / chi phí khác. |

---

## 3. PHÂN QUYỀN CHỦNG LOẠI SƠN (`TS-KTCN` ➔ `TS-KDCN`)
1. **Khách chỉ định**: Ghi rõ **Tên sản phẩm + Hãng sản xuất**.
2. **Thiên Sơn đề xuất (KT đã đề xuất)**: Ghi rõ **Chủng loại hệ sơn** (`Dạng lăn` / `Dạng tự san` / `Khác`) + **Hãng sản xuất**.
3. **Kỹ thuật chưa đề xuất**: Bàn giao sạch sang **`TS-KDCN`** tư vấn & chốt chính xác tên sản phẩm, hãng sản xuất trước khi xây dựng giá.

---

## 4. LUỒNG CHUYỂN GIAO SANG KINH DOANH (`TS-KDCN`)
- Sau khi hoàn tất khảo sát trên [khao-sat-nha-xuong.html](file:///d:/AI%20agent%20antigravity%20GG/AI%20AGENTIC/du_lieu/02_son_cong_nghiep/01_khao_sat/khao-sat-nha-xuong.html), bấm nút **`Chuyển sang Kinh doanh (TS-KDCN)`**.
- Hệ thống sẽ tự kiểm tra chốt chặn và xuất:
  1. **File hồ sơ chuyển giao `.json`** (để nạp trực tiếp vào Cổng Báo Giá Công Nghiệp ở Bước B hoặc gửi cho Agent `TS-KDCN` đọc 100% chính xác).
  2. **Thẻ bàn giao sạch** (copy gửi Zalo nhóm Kinh doanh để `TS-KDCN` bổ sung chi tiết, xây dựng giá và trình Boss duyệt).
