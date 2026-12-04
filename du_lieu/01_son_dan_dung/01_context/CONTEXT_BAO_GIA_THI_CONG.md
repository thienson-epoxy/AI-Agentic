# TÀI LIỆU CONTEXT DỰ ÁN: BÁO GIÁ THI CÔNG SƠN CÁT MÀU & SƠN DÂN DỤNG

> **QUY TẮC BẮT BUỘC DÀNH CHO AI AGENT:**
> 1. Tài liệu này là **NGUỒN SỰ THẬT DUY NHẤT (Single Source of Truth)** cho toàn bộ quy trình phát triển, cập nhật và bảo trì các công cụ báo giá sơn dân dụng.
> 2. Mọi tác vụ giao sau này **BẮT BUỘC PHẢI ĐỌC VÀ TUÂN THỦ** các nguyên tắc, cấu trúc thư mục, quy tắc đặt tên, thuật toán tính giá, và cơ chế đồng bộ được quy định trong tài liệu này.

---

## 1. THÔNG TIN HỆ THỐNG & KHÔNG GIAN LÀM VIỆC (WORKSPACE)

* **Không gian làm việc chính (Active Workspace):**
  `D:\AI agent antigravity GG\epoxy_pricing_tool`
  *(Tất cả script tự động hoá, công cụ kiểm thử cú pháp, script biên dịch phải được quản lý tại đây).*

* **Thư mục chứa Báo giá thi công:**
  `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG`

* **Thư mục chứa Báo giá vật tư:**
  `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ VẬT TƯ`

* **Thư mục lưu trữ Context:**
  `D:\AI agent antigravity GG\SƠN DÂN DỤNG\FILE CONTEXT`

* **Các tệp tin sản phẩm chính (Production Files):**
  1. `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG\Báo giá thi công – 25.08 số 1.html` *(Tệp nguồn chính, lưu ý ký tự gạch ngang dài en-dash `–`)*
  2. `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG\index.html` *(Bản sao đồng bộ 100% dùng để deploy nhanh lên Netlify / Web Hosting)*

---

## 2. NGUYÊN TẮC CỐT LÕI CỦA SẢN PHẨM (CORE PRINCIPLES)

1. **Đa nền tảng (Cross-platform):** Giao diện và tính năng phải hoạt động mượt mà, thân thiện trên cả Máy tính (PC/Laptop) và Điện thoại thông minh (Android & iOS).
2. **Không nhập lại dữ liệu:** Báo giá phải có không gian lưu trữ theo tên khách hàng. Khi cần chỉnh sửa, chỉ cần gọi lại tên là mọi dữ liệu cũ tự động điền đầy đủ.
3. **Đồng bộ đám mây chéo thiết bị (PC ↔ Mobile):** Dữ liệu lưu trên máy tính phải xem/sửa được trên điện thoại và ngược lại thông qua mã đồng bộ đám mây.
4. **Đa dạng xuất bản:**
   * Ưu tiên 1: Xuất file dạng văn bản (sao chép Zalo) với định dạng chuẩn, có màu đỏ in đậm ở các trường quan trọng.
   * Ưu tiên 2: Xuất file dạng ảnh hiển thị trực tiếp lên màn hình kèm nút sao chép nhanh để gửi Zalo ngay.
5. **Thiết kế chuyên nghiệp:** Font chữ hiện đại (Montserrat, Inter), độ tương phản cao, bố cục gọn gàng, hiệu ứng phản hồi xúc giác (hover/active) trực quan.

---

## 3. CẤU TRÚC VÀ TÍNH NĂNG CHI TIẾT CỦA BÁO GIÁ THI CÔNG

### A. Nhóm Đồng Bộ Đám Mây (`#sync-key-input`)
* **Kiến trúc lưu trữ:** Giải pháp lai **Hybrid Storage (Local-First + Cloud Sync)**.
* **API máy chủ:** `https://api.restful-api.dev/objects`
* **Thuật toán phân mảnh Master Index (Tránh lỗi HTTP 500 & HTTP 405):**
  * Do máy chủ giới hạn kích thước gói tin < 4KB và giới hạn 50 request/ngày/IP, hệ thống **tuyệt đối không** nén toàn bộ database thành một chuỗi JSON khổng lồ.
  * **Master Index Object:** Lưu danh sách liên kết `{ quotesList: JSON.stringify({ [Tên_khách]: quote_object_id }) }` với kích thước siêu nhẹ (~200 bytes cho 10 khách).
  * **Quote Object:** Mỗi báo giá của một khách hàng được lưu độc lập thành 1 object trên cloud (< 1.5KB/object).
  * **Multi-GET:** Khi kết nối/tải dữ liệu, gọi 1 request duy nhất lấy toàn bộ objects theo dạng: `GET https://api.restful-api.dev/objects?id=id1&id=id2...`
* **Quy trình sử dụng:**
  1. Máy tính: Bấm `[Tạo Mã]` -> sinh mã đồng bộ (UUID), lưu vào `localStorage["epoxy_thi_cong_sync_key"]`, tự đẩy danh sách khách lên cloud.
  2. Điện thoại: Nhập mã vào ô và bấm `[Kết nối đồng bộ]` -> tải Master Index và toàn bộ báo giá về máy, gộp an toàn vào `localStorage["epoxy_thi_cong_quotes"]`.
  3. Khi bấm `[Lưu báo giá]` hoặc `[Xóa]`, hàm tự động cập nhật lên đám mây trong nền.
  4. Khi trang web được mở, hàm `checkAutoSyncOnLoad()` tự động kéo dữ liệu mới nhất về máy.

---

### B. Nhóm Quản Lý & Lưu Trữ Báo Giá (Local Storage)
* **Khóa lưu trữ Local:** `epoxy_thi_cong_quotes`
* **Tính năng tìm kiếm gợi ý (`#quote-search-input`):**
  * Tích hợp dropdown ảo `#quotes-dropdown-list` hiển thị danh sách khách hàng.
  * Hỗ trợ tìm kiếm không dấu (`removeAccents`) theo thời gian thực khi gõ phím.
  * Nhấn `Enter` để tự động chọn báo giá trùng khớp.
* **Tự động đồng bộ Tên lưu trữ (`#quote-save-name`):**
  * Khi người dùng nhập tên khách hàng tại `#cust-name`, trường `#quote-save-name` sẽ tự động cập nhật theo thời gian thực (trừ khi người dùng chủ động gõ sửa tay - đánh dấu qua `dataset.manual = "true"`).
* **Nút Lưu (`#btn-save-quote`) & Nút Xóa (`#btn-delete-quote`):**
  * Bấm `Lưu báo giá`: Lưu toàn bộ form (khách hàng, lịch trình, danh sách phòng, diện tích, phụ phí, tạm ứng) vào Local Storage và đồng bộ Cloud.
  * Bấm `Xóa`: Hiển thị confirm xác nhận, xóa khỏi Local Storage, xóa ID tương ứng trên Cloud.

---

### C. Nhóm Dữ Liệu Cũ & Phục Hồi ("Dạng văn bản")
* **Nút bấm:** `[Dạng văn bản]` (Đã bỏ nút "Dạng ảnh" theo yêu cầu người dùng).
* **Cơ chế hoạt động:**
  * Mở popup `#zalo-import-modal`, cho phép người dùng dán toàn bộ đoạn text báo giá Zalo cũ vào ô textarea.
  * Hàm `parseZaloText(text)` tự động bóc tách từng dòng bằng Regular Expression.
  * **Lưu ý kỹ thuật đặc biệt:** Khi biên dịch file HTML qua script Python, bắt buộc phải dùng Raw String (`r'''...'''`) cho khối `parseZaloText` để tránh lỗi nhân đôi dấu gạch chéo ngược (`\\s`, `\\d`), ngăn chặn triệt để lỗi `TypeError: Cannot read properties of undefined (reading 'trim')`.

---

### D. Nhóm Thông Tin Khách Hàng & Dự Án
* **Tên khách hàng:** `#cust-name`
* **Địa chỉ công trình:** `#cust-address` (Hỗ trợ tự nhận diện quận huyện để tính phụ phí)
* **Số điện thoại:** `#cust-phone`
* **Lựa chọn màu sắc:** `#cust-color`
  * Danh sách mã màu chuẩn: `Chưa chọn`, `KH01`, `KH02`, `KH03`, `KH04`, `KH05`, `KH06`, `KH07`, `KH08`, `KH09`, `KH18`, `KH108`. *(Lưu ý: mã màu `KH09` đã được bổ sung theo yêu cầu).*
* **Thuế VAT 8%:** `#cust-vat` (`không` hoặc `có`).
* **Lịch thi công:** `#cust-day` (Thứ 2 đến Chủ nhật) và `#cust-date` (ngày được sinh tự động theo thời gian thực).

---

### E. Quy Tắc Tính Giá & Công Thức Thi Công
1. **Đơn giá cơ bản nhà vệ sinh/khu vực:**
   * Tính theo hàm diện tích `getBaseRateForRestroom(areaVal)`.
   * Nếu là Ban công (tên chứa chữ "ban cong"): Cộng thêm `50.000 VNĐ/m2`.
2. **Phụ phí sàn (Floor Surcharges):**
   * Các checkbox sàn (xử lý ẩm, chống thấm, cổ ống, v.v.): Cộng dồn tỷ lệ phụ phí `data-fee` vào đơn giá m2.
3. **Phụ phí ngoại thành / Quận huyện xa:**
   * Nếu thuộc danh sách `surchargeDistricts`: Cộng phụ phí cố định `200.000 VNĐ`.
4. **Giá ghi đè (Override Price):**
   * Nếu nhập giá tại ô `nvs-override-price`: Bỏ qua công thức tự động, lấy trực tiếp giá này. Nếu nhập số < 10.000 thì nhân với 1.000 (Ví dụ gõ 9000 -> 9.000.000 VNĐ).
5. **Quy tắc làm tròn:**
   * Luôn làm tròn giá từng hạng mục lên mốc 100.000 VNĐ (`roundTo100k`).
6. **Tổng tiền & Tạm ứng:**
   * `Tổng cộng = Tổng chi phí các hạng mục + VAT 8% (nếu có)`.
   * `Tạm ứng mặc định = 50% Tổng cộng` (làm tròn 100k).
   * `Tạm ứng tùy chỉnh`: Nếu nhập số vào ô `#down-payment`, lấy giá trị này nhân với 1.000.
   * `Còn lại cần thanh toán = Tổng cộng - Tạm ứng`.

---

### F. Định Dạng Xuất Báo Giá Zalo (Text Export)
Khi người dùng bấm nút **[Sao chép báo giá (Zalo)]**, hệ thống ghi đồng thời 2 định dạng vào Clipboard:

1. **Plain Text (Dành cho Zalo):**
```text
--- BÁO GIÁ THI CÔNG SƠN CÁT MÀU ---
Khách hàng: [Tên khách]
Địa chỉ: [Địa chỉ]
Số điện thoại: [Số điện thoại]
Mã màu: [Mã màu]
Lịch thi công: [Thứ X (ngày DD/MM/YYYY)]
1. [Tên phòng 1] | DT: [X.X] m2 | SL: [1]
2. [Tên phòng 2] | DT: [X.X] m2 | SL: [1]
--------------------------------------
- Tổng diện tích: [X.X] m2
- Tổng cộng: [X.XXX.XXX] VNĐ
- Tạm ứng: [X.XXX.XXX] VNĐ
- Còn lại cần thanh toán: [X.XXX.XXX] VNĐ
```

2. **Rich Text / HTML (Dành cho Word / Outlook / Email):**
   * Dòng tiêu đề `--- BÁO GIÁ THI CÔNG SƠN CÁT MÀU ---` và các nhãn `Mã màu:`, `Lịch thi công:` được định dạng **IN ĐẬM MÀU ĐỎ** (`color: #ef4444; font-weight: bold;`).

---

### G. Định Dạng Xuất Ảnh (Image Export)
* **Thư viện sử dụng:** `html2canvas.min.js` (scale 2.5, backgroundColor: `#ffffff`, useCORS: true).
* **Quy trình:**
  1. Render vùng `#quote-capture-area`.
  2. Hiển thị popup modal `#image-modal` chứa ảnh render rõ nét.
  3. Tự động tải file ảnh xuống máy (`Bao_gia_thi_cong_[Ten_khach].png`).
  4. Có nút **[Sao chép ảnh]** để người dùng bấm copy trực tiếp blob ảnh vào clipboard và dán ngay vào Zalo chat.

---

### H. Hiệu Ứng Phản Hồi Trực Quan (Tactile Visual Feedback)
* Toàn bộ nút hành động có CSS transition mượt mà. Khi di chuột hoặc chạm tay trên điện thoại: nổi lên 2px (`translateY(-2px)`), đổ bóng sâu hơn, sáng màu hơn.
* **Nút "Sao chép báo giá (Zalo)":** Khi bấm, chuyển sang màu Xanh Emerald (`#10b981`), hiện chữ `✓ Đã sao chép Zalo!` trong 2 giây.
* **Nút "Xuất báo giá dạng ảnh":** Khi bấm, chuyển sang trạng thái xám xoay spinner `Đang tạo...`, sau khi hiển thị modal chuyển sang màu Xanh Emerald `✓ Đã tạo!` trong 2 giây.
* **Nút "Sao chép ảnh":** Trong modal, khi bấm copy ảnh thành công, nút chuyển sang màu Xanh Emerald `✓ Đã sao chép!` trong 2 giây.

---

## 4. HƯỚNG DẪN BẢO TRÌ & NGUYÊN TẮC CẬP NHẬT CODE SAU NÀY

Khi nhận bất kỳ yêu cầu điều chỉnh nào từ người dùng, Agent tiếp theo **BẮT BUỘC PHẢI THỰC HIỆN ĐỦ CÁC BƯỚC SAU:**

1. **Kiểm tra File nguồn:**
   * Đọc file nguồn tại: `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG\Báo giá thi công – 25.08 số 1.html`.
2. **Không làm mất các tính năng cũ:**
   * Giữ nguyên toàn bộ cấu trúc: Đồng bộ Cloud (Master Index), Danh sách khách hàng Local (Search/Filter), Zalo Parser, Image Export Modal, Dual Clipboard.
3. **Xử lý mã nguồn Python an toàn:**
   * Không in trực tiếp chuỗi Unicode tiếng Việt ra PowerShell console nếu không bắt ngoại lệ `UnicodeEncodeError`.
   * Khi thay thế biểu thức Regex trong JS, luôn dùng Python Raw String để không làm hỏng các ký tự gạch chéo đơn.
4. **Kiểm tra cú pháp nghiêm ngặt trước khi bàn giao:**
   * Chạy script Python phân tích cú pháp để kiểm tra đóng mở ngoặc nhọn `{}` và ngoặc tròn `()` trong JavaScript của file HTML.
5. **Đồng bộ song song 2 file:**
   * Luôn ghi đè nội dung hoàn chỉnh sang **CẢ 2 TỆP**:
     - `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG\Báo giá thi công – 25.08 số 1.html`
     - `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG\index.html`
6. **Cập nhật lại tài liệu Context:**
   * Nếu có thay đổi lớn về biến số, công thức tính, hoặc đường dẫn, phải cập nhật bổ sung vào file Context này.
