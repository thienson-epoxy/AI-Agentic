# TÀI LIỆU CONTEXT DỰ ÁN: HỆ SINH THÁI BÁO GIÁ THI CÔNG & DANH SÁCH LIÊN KẾT 1
**SƠN DÂN DỤNG & SƠN CÁT MÀU EPOXY - THIÊN SƠN**

> **QUY TẮC BẮT BUỘC DÀNH CHO AI AGENT (MANDATORY AGENT DIRECTIVE):**
> 1. Tài liệu này là **NGUỒN SỰ THẬT DUY NHẤT (Single Source of Truth - SSOT)** cho toàn bộ quy trình phát triển, nâng cấp, bảo trì và kiểm thử hệ sinh thái Báo Giá Thi Công & Danh Sách Liên Kết.
> 2. Mọi tác vụ do người dùng giao sau này **BẮT BUỘC PHẢI ĐỌC VÀ TUÂN THỦ 100%** các nguyên tắc, kiến trúc dữ liệu, công thức tài chính, quy tắc hiển thị và quy trình đóng gói được quy định tại đây.
> 3. Tuyệt đối không tự ý thay đổi các logic cốt lõi đã hoàn thiện (công thức tài chính, cơ chế tách/gộp đợt thi công, phân công kỹ thuật, mã màu riêng biệt từng khu vực, xóa từng đợt thi công).

---

## 1. THÔNG TIN HỆ THỐNG & ĐƯỜNG DẪN TỆP TIN (FILE SYSTEM & PATHS)

* **Thư mục dự án chính:**
  `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG`

* **Thư mục lưu trữ Context:**
  `D:\AI agent antigravity GG\SƠN DÂN DỤNG\FILE CONTEXT`

* **Các tệp tin sản phẩm chính (Production Core Files):**
  1. **`danh-sach-1.html`**: Quản lý & Theo dõi Danh Sách Liên Kết 1 (Giao diện bảng điều khiển trung tâm, phân chia đợt thi công, công nợ, phân công kỹ thuật, tiến độ).
  2. **`bao-gia-1.html`**: Mẫu Báo Giá Thi Công 1 (Tính toán dự toán sơn cát màu, phòng vệ sinh, ban công, phụ phí, tạo mã dự án và chuyển sang file theo dõi).
  3. **`cham-cong-1.html`**: Bảng Chấm Công & Tính Lương Kỹ Thuật (Tự động liên kết Realtime với Danh Sách Liên Kết 1, phân loại công theo 30 quận/huyện, tính tiền công, phụ cấp gửi xe, phát sinh, xuất Zalo & ảnh phiếu lương).
  4. **`index.html`**: Trang điều hướng trung tâm kết nối giữa Báo giá và Danh sách theo dõi.

* **Các tệp tin mẫu đồng bộ (Template Mirrors):**
  * `MAU_LIEN_KET\Danh_sach_lien_ket_1.html` *(Bản sao 100% của `danh-sach-1.html`)*
  * `MAU_BAO_GIA\Bao_gia_lien_ket_1.html` *(Bản sao 100% của `bao-gia-1.html`)*
  * `MAU_CHAM_CONG\Cham_cong_lien_ket_1.html` *(Bản sao 100% của `cham-cong-1.html`)*

* **Gói nén phân phối triển khai:**
  * `Web_ThienSon_Epoxy.zip`: Chứa toàn bộ mã nguồn web đã tối ưu hóa sẵn sàng deploy.

* **Thư mục kịch bản hỗ trợ (Scratch Scripts):**
  * `scratch\update_zip.py`: Script tự động cập nhật các file HTML sửa đổi vào `Web_ThienSon_Epoxy.zip`.
  * `scratch\test_logic.py`: Bộ kiểm thử tự động (Unit Test / Simulation) cho toàn bộ quy tắc tài chính, trạng thái, xóa đợt.
  * `scratch\validate_syntax.py`: Script kiểm tra cú pháp và cấu trúc mã nguồn JavaScript/HTML.

---

## 2. KIẾN TRÚC & QUY TẮC HOẠT ĐỘNG CỦA DANH SÁCH LIÊN KẾT 1 (`danh-sach-1.html`)

### A. Bố Cục Bảng Dữ Liệu Theo Dõi (Table Layout Architecture)
Bảng theo dõi được thiết kế khoa học với cấu trúc kết hợp **Rowspan (dùng chung toàn dự án)** và **Dòng riêng biệt (tách theo từng đợt thi công)**:

1. **Nhóm Cột Dùng Chung (Rowspan = Tổng số đợt thi công của dự án):**
   * **STT**: Số thứ tự dự án trong bảng.
   * **Mã DA / Ngày Tạo**: Mã định danh (ví dụ `DS-123456`) và thời gian tiếp nhận dự án.
   * **Thông Tin Khách Hàng**: Tên khách hàng, Số điện thoại, Địa chỉ công trình. *(Lưu ý: Đã lược bỏ Mã màu và Kỹ thuật thi công khỏi cột này theo yêu cầu người dùng).*
   * **Tài Chính (VNĐ)**: Luôn hiển thị tổng quát cho toàn dự án:
     * `Tổng`: Tổng số tiền của **tất cả các đợt thi công cộng lại**.
     * `Tạm ứng`: Số tiền khách hàng đã tạm ứng.
     * `Còn lại`: Số tiền còn phải thu = $\max(0, \text{Tổng} - \text{Tạm ứng})$.

2. **Nhóm Cột Tách Dòng Riêng Biệt Theo Từng Đợt (Mỗi đợt 1 dòng):**
   * **Lịch Thi Công**: 
     * Hiển thị ngày thi công của đợt đó (ví dụ: `Lần 1: Thứ 5 (15/10/2026)`).
     * **Mã màu của đợt**: Huy hiệu (Badge) màu vàng hiển thị mã màu (ví dụ: `KH01`, `KH08`...). Nếu đợt có nhiều khu vực khác màu thì hiển thị các badge riêng biệt.
     * **Kỹ thuật thi công (KT)**: Phân công thợ phụ trách riêng cho từng đợt (ví dụ: `KT: Tuấn/Hải`).
   * **Diện Tích & Hạng Mục**:
     * Được trình bày thành **2 dòng tinh gọn** cho mỗi khu vực để đảm bảo không chiếm diện tích ngang, bảng không bị tràn màn hình:
       * *Dòng 1*: Tên khu vực kèm mã màu (ví dụ: `1. Nhà vệ sinh số 1 - KH02`).
       * *Dòng 2*: `DT: 3.0 m2 | SL: 1 | 3.700.000 đ`.
     * *(Đã loại bỏ dòng chữ "DT đợt: ..." để tránh trùng lặp thông tin).*
   * **Trạng Thái Thực Tế**:
     * Dropdown lựa chọn trạng thái độc lập cho từng đợt: `Chờ thi công`, `Đang thi công`, `Đã hoàn thành`, `Đã thanh toán`.
   * **Thao Tác (Action Buttons)**:
     * Nút **Sao chép Zalo** (`btn-zalo`): Sao chép tóm tắt nội dung của riêng đợt đó kèm tên kỹ thuật được phân công tương ứng.
     * Nút **Sửa thông tin** (`btn-edit`): Mở modal "Cập Nhật Dự Án".
     * Nút **Xóa đợt** (`btn-delete-phase`): Nút xóa từng đợt thi công riêng lẻ (không có nút xóa gộp toàn bộ trên bảng).

---

### B. Quy Tắc Tài Chính Nghiêm Ngặt (Financial Integrity Rules)

$$\mathbf{TỔNG} = \mathbf{TẠM\ ỨNG} + \mathbf{CÒN\ LẠI}$$

1. **Bảo Toàn Giá Trị "Tổng":**
   * "Tổng" là tổng chi phí của **TẤT CẢ các đợt/khu vực thi công**.
   * Khi người dùng mở modal "Sửa thông tin" ở **Lần 2 (hoặc bất kỳ lần nào)**, ô "Tổng chi phí" **tuyệt đối không được lấy giá trị của riêng lần đó** mà luôn phải nạp tổng chi phí toàn dự án (`projectTotal`). Khi lưu, `p.totalCost` được tính toán lại bảo đảm không bị thu hẹp thành 1 lần thi công.
   * Hàm `loadProjectsFromStorage` và `renderTable` tự động sửa chữa mọi dự án nếu phát hiện `totalCost` nhỏ hơn tổng các đợt.

2. **Quy Tắc Trạng Thái "Đã Thanh Toán":**
   * **Đối với dự án 1 lần thi công:**
     * Khi chọn `Đã thanh toán`: $\text{Tạm ứng} = \text{Tổng}$, $\text{Còn lại} = 0$.
     * Khi chuyển lại trạng thái khác (`Đang thi công`, `Chờ thi công`...): Tự động khôi phục lại giá trị Tạm ứng và Còn lại ban đầu (`originalAdvance`, `prePaidRemaining`).
   * **Đối với dự án nhiều hơn 1 lần thi công:**
     * Chỉ khi **TẤT CẢ các lần thi công đều được chuyển sang `Đã thanh toán`** thì toàn bộ dự án mới được coi là thanh toán xong ($\text{Tạm ứng} = \text{Tổng}$, $\text{Còn lại} = 0$).
     * Nếu chỉ 1 hoặc một số lần chọn `Đã thanh toán`, giá trị Tạm ứng và Còn lại giữ nguyên để người quản lý tiếp tục theo dõi công nợ cho đến khi hoàn thành xong tất cả các đợt.

3. **Quy Tắc Tài Chính Khi Xóa 1 Đợt / Khu Vực Thi Công:**
   * Khi khách hàng hủy hoặc không làm 1 khu vực/đợt và người dùng bấm **Xóa đợt đó**:
     * **Tạm ứng giữ nguyên 100%** theo số tiền khách đã đặt cọc ban đầu (`originalAdvance`).
     * **Tổng giảm xuống** đúng bằng chi phí của đợt/khu vực bị xóa: $\text{Tổng mới} = \text{Tổng cũ} - \text{Chi phí đợt xóa}$.
     * **Còn lại cập nhật lại**: $\text{Còn lại mới} = \max(0, \text{Tổng mới} - \text{Tạm ứng})$.

---

### C. Quy Tắc Lựa Chọn Mã Màu & Lịch Thi Công Riêng Biệt Cho Từng Khu Vực
1. **Lựa chọn màu sắc độc lập trong modal "Sửa thông tin":**
   * Trong modal `editModal`, giao diện phân chia danh sách từng khu vực rõ ràng.
   * Mỗi khu vực sở hữu **1 bộ chọn Mã màu độc lập** (`edit-item-color-${idx}`) với đầy đủ danh sách màu từ `KH01` đến `KH108`.
   * Nếu dự án có từ 2 khu vực trở lên, người dùng hoàn toàn có quyền chọn màu sắc riêng biệt cho từng khu vực, **bất kể các khu vực đó làm chung trong 1 đợt hay chia thành nhiều đợt**.
   * Tiêu đề khu vực và dòng hiển thị chi tiết tự động cập nhật mã màu tương ứng (ví dụ: `1. Nhà vệ sinh số 1 - KH08`).
2. **Lịch thi công & Cơ chế Tự Động Gộp/Tách đợt:**
   * Mỗi khu vực có bộ chọn **Lịch (Thứ)** và **Lịch (Ngày)** riêng.
   * **Quy tắc gộp đợt (Cùng ngày):** Nếu người dùng chọn các khu vực có cùng ngày thi công, hệ thống tự động gộp thành **1 lần thi công duy nhất** (`Lần 1`).
   * **Quy tắc tách đợt (Khác ngày):** Nếu các khu vực có ngày thi công khác nhau, hệ thống tự động chia thành các đợt riêng biệt (`Lần 1`, `Lần 2`...).
   * Cho phép người dùng chuyển đổi linh hoạt giữa 1 lần và nhiều lần thi công chỉ bằng việc điều chỉnh ngày trong bảng "Sửa thông tin".

---

### D. Cơ Chế Phân Công Kỹ Thuật Thi Công & Sao Chép Zalo
1. **Phân công theo từng đợt:**
   * Trong modal "Cập Nhật Dự Án", danh sách kỹ thuật thi công hiển thị dạng checkbox (`chk-tech`).
   * Khi lưu, kỹ thuật được lưu vào thuộc tính `technicians` của đợt tương ứng và hiển thị tại cột **Lịch Thi Công** của đợt đó.
2. **Sao chép tóm tắt gửi Zalo (`copyPhaseZaloText`):**
   * Khi bấm nút sao chép ở Lần nào (ví dụ Lần 1 hay Lần 2), văn bản Zalo được tạo ra với đúng tên kỹ thuật đã phân công cho lần đó:
     `👷 Kỹ Thuật Thi Công: [Tên kỹ thuật lần X]`
   * Tránh hoàn toàn việc nhầm lẫn hoặc hiển thị sai kỹ thuật giữa các đợt.

---

### E. Cơ Chế Xóa Đợt & Đóng Modal An Toàn
1. **Xóa từng đợt:**
   * Nút xóa trên từng dòng gọi hàm `deletePhase(projectId, phaseIdx)`.
   * Dự án có $> 1$ đợt: Xác nhận xóa đợt đó -> Xóa khỏi mảng `phases`, tự động cập nhật lại nhãn các đợt còn lại (`Lần 1`, `Lần 2`...), tính toán lại tài chính và lưu trữ.
   * Dự án chỉ có $1$ đợt: Cảnh báo xóa đợt này sẽ xóa toàn bộ dự án -> Nếu đồng ý sẽ xóa hẳn dự án.
2. **Tự động đóng Modal (`hideEditModalSafely`):**
   * Khi bấm "Lưu thay đổi" hoặc "Xóa đợt này" trong modal, hàm `hideEditModalSafely()` tự động đóng modal Bootstrap, loại bỏ toàn bộ `.modal-backdrop`, xóa bỏ class `modal-open` trên `<body>` và phục hồi thanh cuộn trang, tránh triệt để lỗi kẹt giao diện.

---

## 3. KIẾN TRÚC & QUY TẮC HOẠT ĐỘNG CỦA MẪU BÁO GIÁ THI CÔNG (`bao-gia-1.html`)

1. **Công Thức Tính Giá & Làm Tròn:**
   * Giá cơ bản tính theo diện tích m2 qua hàm `getBaseRateForRestroom(areaVal)`. Ban công cộng thêm $50.000\text{ đ/m2}$.
   * Phụ phí sàn cộng dồn theo các checkbox sàn được chọn (`data-fee`).
   * Phụ phí huyện xa cộng $200.000\text{ đ}$ nếu thuộc danh sách `surchargeDistricts`.
   * Giá ghi đè (`nvs-override-price`): Ưu tiên lấy giá này nếu người dùng chủ động nhập.
   * Luôn làm tròn giá từng hạng mục lên mốc $100.000\text{ đ}$ (`roundTo100k`).
2. **Quy Tắc Liên Kết Sang Danh Sách Theo Dõi (Chuyển File Theo Dõi):**
   * **Không tự ý gán màu mặc định `KH02`:** Nếu người dùng chưa chọn mã màu thì mã màu để trống, không tự ý điền `KH02` làm sai lệch thông tin.
   * **Nhóm đợt tự động:** Phân tích ngày thi công của các hạng mục:
     * Cùng ngày -> Tạo đúng 1 đợt (`Lần 1`).
     * Khác ngày -> Chia thành nhiều đợt (`Lần 1`, `Lần 2`...).
   * **Cơ chế truyền dữ liệu đa kênh:**
     * Kênh 1: Lưu trực tiếp vào LocalStorage `TS_PROJECT_TRACKING_DATA`.
     * Kênh 2: Phát sóng BroadcastChannel `TS_SYNC_CHANNEL` để các tab khác tự cập nhật.
     * Kênh 3: Đẩy trực tiếp lên Firebase Realtime Database.
     * Kênh 4: Đóng gói Base64 qua URL parameter `?importProjectB64=...` khi mở tab danh sách theo dõi.

---

## 4. CƠ CHẾ ĐỒNG BỘ DỮ LIỆU ĐA NỀN TẢNG (STORAGE & REALTIME SYNC)

* **Khóa lưu trữ LocalStorage:** `TS_PROJECT_TRACKING_DATA`
* **Broadcast Channel:** `TS_SYNC_CHANNEL` (Truyền thông điệp `PROJECT_UPDATED`, `LIST_UPDATED` giữa các tab trình duyệt).
* **Cơ sở dữ liệu Đám mây (Firebase Realtime Database):**
  * Node dữ liệu: `TS_PROJECT_TRACKING_DATA/{project_id}`
  * Mỗi thao tác Thêm mới, Sửa thông tin, Đổi trạng thái, Xóa đợt đều thực hiện cập nhật nguyên tử (Atomic Update) lên Firebase để toàn bộ đội ngũ kỹ thuật/văn phòng có cùng dữ liệu theo thời gian thực.

---

## 5. QUY TRÌNH BẮT BUỘC KHI TIẾN HÀNH BẢO TRÌ & SỬA ĐỔI CODE (DEVELOPMENT CHECKLIST)

Bất kỳ AI Agent nào khi thực hiện yêu cầu mới của người dùng **BẮT BUỘC PHẢI THỰC HIỆN ĐỦ 5 BƯỚC SAU:**

1. **Đọc Context:** Đọc lại file Context này tại `D:\AI agent antigravity GG\SƠN DÂN DỤNG\FILE CONTEXT\CONTEXT.md` để nắm vững các ràng buộc.
2. **Chỉnh sửa file nguồn chính:**
   * Sửa file `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG\danh-sach-1.html` (hoặc `bao-gia-1.html`).
   * Đảm bảo không làm hỏng các hàm cốt lõi: `openEditModal`, `saveProjectEdit`, `renderTable`, `changePhaseStatus`, `deletePhase`, `getCostOfItemOrPhase`.
3. **Đồng bộ sang thư mục Mẫu liên kết (Templates):**
   * Copy `danh-sach-1.html` -> `MAU_LIEN_KET\Danh_sach_lien_ket_1.html`.
   * Copy `bao-gia-1.html` -> `MAU_BAO_GIA\Bao_gia_lien_ket_1.html`.
4. **Cập nhật gói nén `Web_ThienSon_Epoxy.zip`:**
   * Chạy script `python scratch\update_zip.py` để đóng gói lại tệp zip phân phối.
5. **Kiểm thử logic & cú pháp (Verification):**
   * Chạy kịch bản kiểm tra cú pháp và logic toán học để chắc chắn không có lỗi JavaScript và đẳng thức $\text{Tổng} = \text{Tạm ứng} + \text{Còn lại}$ luôn được thỏa mãn 100%.
6. **Cập nhật lại tài liệu Context:**
   * Ghi nhận lại các thay đổi mới vào tài liệu Context này nếu có sự nâng cấp thêm về tính năng.

---

## 6. QUY CHẾ CHẤM CÔNG & NGUYÊN TẮC TÍNH LƯƠNG KỸ THUẬT THI CÔNG

### A. Bảng Đơn Giá Tiền Công Chuẩn
| Kỹ Thuật Viên | Vai Trò / Chức Danh | KV1 Nội Thành ($\le 20\text{km}$) | KV1 Ngoại Thành ($> 20\text{km}$) | KV Thứ 2 (hoặc $> 5\text{ m}^2 - 9\text{ m}^2$) |
| :--- | :--- | :---: | :---: | :---: |
| **Vương Văn Minh** | Kỹ thuật thuần túy | 600.000 đ | 700.000 đ | +400.000 đ |
| **Nguyễn Văn Dũng** | Kỹ thuật thuần túy | 600.000 đ | 700.000 đ | +400.000 đ |
| **Trần Đại Vương** | Kỹ thuật kiêm quay dựng | 700.000 đ *(+100k)* | 800.000 đ *(+100k)* | +400.000 đ |
| **Trần Văn Dương** | Kỹ thuật kiêm quay dựng | 700.000 đ *(+100k)* | 800.000 đ *(+100k)* | +400.000 đ |

### B. Danh Mục Địa Bàn Thi Công (30 Quận/Huyện Hà Nội)
* **14 Quận/Huyện Nội thành ($\le 20\text{km}$ - Không phụ phí di chuyển):**
  Ba Đình, Bắc Từ Liêm, Cầu Giấy, Hai Bà Trưng, Hoài Đức, Hoàng Mai, Hà Đông, Nam Từ Liêm, Quốc Oai, Thanh Trì, Thanh Xuân, Thạch Thất, Tây Hồ, Đống Đa.
* **16 Quận/Huyện Ngoại thành ($> 20\text{km}$ - Phụ phí di chuyển 100.000 đ/công):**
  Ba Vì, Chương Mỹ, Gia Lâm, Hoàn Kiếm, Long Biên, Mê Linh, Mỹ Đức, Phú Xuyên, Phúc Thọ, Sóc Sơn, Sơn Tây, Thanh Oai, Thường Tín, Đan Phượng, Đông Anh, Ứng Hòa.

### C. Quy Tắc Số Lượng Khu Vực & Diện Tích
1. **$1 - 5\text{ m}^2$ (hoặc 1 NVS):** Tính **1 công chuẩn** khu vực thứ 1.
2. **$> 5\text{ m}^2 - 9\text{ m}^2$ (hoặc 2 NVS trong cùng nhà):** Tính **2 khu vực** = $1\text{ công chuẩn KV1} + 400.000\text{ đ (KV2)}$. Số tiền 400.000 đ cộng trực tiếp vào thu nhập của thợ phụ trách.
3. **Phân công 2 thợ cùng làm 1 đợt:** Cả 2 thợ đều nhận **100% mức công riêng biệt** (mỗi người hưởng đủ 1 công).

### D. Các Loại Công Sự Vụ & Trường Hợp Đặc Biệt
1. **Sàn ẩm không thi công được:** Dự án chia làm 2 lần $\rightarrow$ Lần 1 (ẩm): **500.000 đ/công**; Lần 2 (hoàn thiện): **500.000 đ/công**.
2. **Bảo hành công trình:** Đơn bảo hành giá trị 0 đ từ Báo giá $\rightarrow$ Chấm công: **500.000 đ/công/lần**. Nếu bảo hành 2 lần (bóc sơn + hoàn thiện) tính 2 công = 1.000.000 đ.
3. **Hỗ trợ chờ việc / trực công ty (Đúng nguyên tắc):**
   * Khi công ty thiếu việc **1 - 2 ngày/đợt**: Tính lương chờ việc hỗ trợ **100.000 đ/ngày**.
   * Khi công ty thiếu việc **3 ngày/đợt trở lên**: Công ty thông báo kỹ thuật nghỉ không lương, không hỗ trợ (*được thông báo và toàn bộ số ngày nghỉ trong đợt đó không có lương, không hỗ trợ*).
4. **Bóc sơn cũ / Công việc phát sinh:** Khách đã sơn vật liệu khác cần bóc bỏ hoặc xử lý mặt bằng khó: Thưởng/cộng thêm **100.000 đ - 200.000 đ/NVS** (có nút chức năng ghi nhận linh hoạt).
5. **Hỗ trợ gửi xe hàng tháng:** Cố định **100.000 đ/tháng/người** cho mỗi kỹ thuật viên.

### E. Điều Kiện Kích Hoạt Chấm Công Tự Động Từ Danh Sách 1
* Đợt thi công có tên kỹ thuật viên được chọn trong `technicians`.
* Cột "Trạng Thái Thực Tế" của đợt đó chuyển sang một trong 3 trạng thái được kích hoạt:
  1. **"Đã hoàn thành"** hoặc **"Đã thanh toán"**: Chấm đủ mức công tiêu chuẩn (KV1 nội thành 600k/700k, ngoại thành 700k/800k, KV2 +400k).
  2. **"Ẩm chưa làm"**: Thợ đã tới công trình nhưng kiểm tra sàn ẩm không đủ điều kiện thi công $\rightarrow$ Hệ thống tự động đẩy sang Bảng Chấm Công tính **500.000 đ/công** cho kỹ thuật viên phụ trách đợt đó, hiển thị huy hiệu "Ẩm chưa làm" và đếm vào nhóm công Sàn Ẩm.
* Các trạng thái **"Chờ thi công"** hoặc **"Đang thi công"**: Tuyệt đối **KHÔNG** chuyển sang chấm công.
  * Khi sàn ẩm hoặc khách hẹn lùi lịch sang hôm khác $\rightarrow$ Gắn trạng thái **"Chờ thi công"**. Kinh doanh sẽ thay đổi lịch thi công (hoặc để trống "Chưa chọn" nếu chưa chốt ngày) và cộng thêm chi phí nếu thỏa thuận được với khách hàng. Khi nào đạt điều kiện thi công mới chuyển trạng thái.

### F. Chuẩn Hóa Ngày Tháng & Cơ Chế Ghi Nhận Phát Sinh Gắn Công Trình
1. **Nguyên Tắc Định Dạng Thời Gian (ngày/tháng/năm):**
   * Toàn bộ ứng dụng, các bảng biểu, phiếu lương, Zalo copy và modal "Ghi Nhận Công Sự Vụ / Phát Sinh" **luôn luôn hiển thị và thao tác theo định dạng chuẩn Việt Nam: Ngày / Tháng / Năm (`DD/MM/YYYY`)**.
   * Bộ chọn thời gian trên Modal sử dụng 3 ô chọn riêng biệt (Ngày: 01-31, Tháng: 01-12, Năm: 2025-2028) kèm bản xem trước thứ trong tuần (ví dụ `15/10/2026 (Thứ 5)`), loại bỏ hoàn toàn lỗi hiển thị đảo tháng/ngày của trình duyệt quốc tế.
2. **Cơ Chế Ghi Nhận Phát Sinh Gắn Đúng Công Trình (Không Tách Dòng Riêng):**
   * Khi ghi nhận công tác phát sinh (ví dụ: `Bóc 1/2 sàn`, `Xử lý cổ ống`...) diễn ra tại một công trình cụ thể (như `THỬ CHẤM CÔNG - DS-756435 - Lần 1`):
     * Khoản phát sinh được **gộp trực tiếp vào chính dòng của công trình đó** trong bảng Lịch Chấm Công 31 Ngày.
     * Cột "Phát Sinh" hiển thị số tiền cộng thêm (ví dụ `+100.000 đ`) kèm nhãn nội dung phát sinh và nút xóa nhanh `×`.
     * Cột "Tổng Tiền" = `Tiền công + Phát sinh` (ví dụ `700.000 đ + 100.000 đ = 800.000 đ`).
     * Vị trí địa lý và nhãn Quận/Huyện (ví dụ: `Gia Lâm` - Ngoại thành) được bảo toàn 100%.
     * Không tạo ra dòng riêng lẻ "Công ty / Công trình -" gây khó theo dõi.
   * Cung cấp nút thao tác nhanh `+ Phát sinh` ngay trên dòng của mỗi công trình trong bảng lịch 31 ngày để mở modal điền nhanh, tự động đồng bộ ngày/tháng/năm, mã dự án và kỹ thuật viên phụ trách.

### G. Chuẩn Hóa Giao Diện Bảng Lịch Chấm Công 31 Ngày (Tối Ưu 1 Màn Hình)
1. **Tiêu Đề & Độ Rộng Cột:**
   * Cột **"Khách Hàng / Hạng Mục"** (rút gọn từ "Khách Hàng / Hạng Mục Công Trình"): Thu nhỏ độ rộng còn ~135px, thông tin tinh gọn.
   * Cột **"Quận Huyện"** (rút gọn từ "Địa Chỉ / Quận Huyện"):
     * *Dòng 1:* Thể hiện thông tin vị trí phía trước quận huyện (ví dụ: `Ecopark` từ `Ecopark, Gia Lâm, Hà Nội`).
     * *Dòng 2:* Huy hiệu quận/huyện nhận diện (ví dụ: badge `Gia Lâm`).
     * *Chấm công Chờ việc / Sự vụ nội bộ:* Mặc định thể hiện là `Văn phòng` ở cả 2 dòng.
2. **Rút Gọn Tên Trạng Thái & Phân Loại Công:**
   * `"Chờ việc (100k/ngày)"` $\rightarrow$ **`"Chờ việc"`** (vì giá trị 100k đã thể hiện rõ ràng ở cột Tiền công).
   * `"Sàn ẩm không làm được (500k)"` / `"Sàn ẩm chưa làm (500k)"` $\rightarrow$ **`"Sàn ẩm không làm"`**.
3. **Cột Tổng Tiền:**
   * Cỡ chữ được đồng bộ ngang bằng với ô Tiền công, giữ in đậm và tông màu xanh chủ đạo (`fw-bold text-primary`) để nổi bật mà không chiếm diện tích quá khổ.
4. **Tối Ưu Cột Phát Sinh & Cột Thao Tác:**
   * Loại bỏ nút bấm trùng lặp `+ Phát sinh` ở cột "Thao Tác". Nút `+ Phát sinh` tinh gọn được đặt trực tiếp tại cột "Phát Sinh" (vừa hiển thị số tiền, vừa thao tác thêm nhanh).
   * Cột "Thao Tác" thu gọn còn 1 nút duy nhất: Nút "Xem phiếu lương thợ" (`fa-file-invoice`) đối với dòng công trình, hoặc nút "Xóa" (`fa-trash-can`) đối với dòng sự vụ thủ công.
5. **Khả Năng Vừa Vặn 1 Màn Hình (No Horizontal Scroll):**
   * Áp dụng cấu hình CSS `.table-calendar` với padding 6px và font-size 0.82rem.
   * Toàn bộ 11 cột có tổng độ rộng ~1030px, hiển thị trọn vẹn trong 1 khung màn hình máy tính (chuẩn 1280px, 1366px, 1920px) mà không bị thanh cuộn ngang gây vướng víu.

### H. Chuẩn Hóa Hiệu Ứng Nút Thao Tác (3D Elevation & Dynamic Glow Shadow)
1. **Cơ Chế Phản Hồi Thị Giác 4 Tầng (Phương Án 3):**
   * *Nhấc 3D Nhẹ (`translateY(-2px) scale(1.04)`):* Nút nhấc bổng 2px theo trục dọc kết hợp phóng siêu nhẹ, tách khỏi mặt phẳng bảng.
   * *Đổ Bóng Phát Sáng Sống Động (Dynamic Glow Shadow):* Tỏa vệt sáng mềm cùng tông màu định danh của nút:
     * Xanh Dương (Zalo / Xem phiếu / Lưu): `box-shadow: 0 5px 16px rgba(37, 99, 235, 0.45)`.
     * Xanh Lá (Xuất ảnh / Excel / + Phát sinh): `box-shadow: 0 5px 16px rgba(16, 185, 129, 0.45)`.
     * Vàng Cam (Công sự vụ / Tạm ứng): `box-shadow: 0 5px 16px rgba(245, 158, 11, 0.5)`.
     * Đỏ (Xóa thủ công / Xóa phát sinh): `box-shadow: 0 5px 16px rgba(239, 68, 68, 0.5)`.
   * *Tăng Sắc Độ & Tương Phản:* Kích hoạt `filter: brightness(1.06)` giúp chữ, biểu tượng icon và viền nút sắc nét, sáng rõ.
   * *Phản Hồi Xúc Giác Nhấn Xuống (`:active`):* Khi click chuột xuống, nút lún nhẹ `translateY(1px) scale(0.97)` và giảm bóng đổ, mang lại cảm giác bấm nút vật lý chân thực.
2. **Phạm Vi Áp Dụng 100% Đồng Bộ:**
   * Cụm nút Đỉnh trang (Header Banner), Nút Công Sự Vụ trên thanh công cụ.
   * Nút Bảng Công & Phiếu Lương ở Bảng 1 (Tổng hợp).
   * Nút Xem phiếu lương (`btn-zalo`), Nút Xóa sự vụ (`btn-delete`), Nút `+ Phát sinh` (`btn-add-ps`), và nút xóa badge phát sinh (`btn-del-ps`) ở Bảng 2 (Bảng chấm công chi tiết).
   * Nút Xuất Ảnh Phiếu Lương & Xuất Ảnh Bảng Chấm Công ở Tab 2, Tab 3 và Toolbar.
   * Toàn bộ nút gợi ý nhanh (+100k, +200k...), nút Lưu, Đóng trong các Modal Popup.

### I. Chuẩn Hóa Bảng Chấm Công Chi Tiết (Full 31 Ngày) & Xuất Ảnh Xác Nhận Đối Soát
1. **Đổi Tên & Bố Trí Bảng:**
   * Tab 2 được đổi tên chính thức thành: **"2. Bảng Chấm Công Chi Tiết"**.
   * Bổ sung nút tác vụ nổi bật màu xanh lá kèm hiệu ứng 3D Elevation: `<button class="btn btn-success"><i class="fa-solid fa-camera"></i> Xuất Ảnh Bảng Chấm Công</button>` tại cả Thanh công cụ (Toolbar) và đầu Tab 2.
2. **Cơ Chế Hiển Thị Đầy Đủ 31 Ngày Cho Từng Kỹ Thuật Viên:**
   * Khi chọn xem từng kỹ thuật viên (hoặc bấm nút "Bảng Công" tại Bảng 1): Hệ thống lặp từ ngày 01 đến ngày cuối cùng của tháng (28/29/30/31 ngày).
   * *Ngày có công tác / Chờ việc / Sàn ẩm:* Hiển thị chi tiết khách hàng, địa chỉ rút gọn, quận/huyện, phân loại công, số công, tiền công, phát sinh, tổng tiền và trạng thái.
   * *Ngày không có công tác (Ngày nghỉ):* Tự động nhận diện thứ trong tuần:
     * **Chủ Nhật:** Nền `row-sunday`, chữ đỏ, phân loại `Chủ Nhật (Nghỉ)`, huy hiệu `Chủ Nhật` (đỏ nhạt).
     * **Thứ Bảy:** Nền `row-saturday`, chữ vàng ấm, phân loại `Thứ Bảy (Nghỉ)`, huy hiệu `Thứ Bảy` (vàng nhạt).
     * **Ngày trong tuần:** Nền mờ `table-light`, phân loại `Nghỉ không lương`, huy hiệu `Nghỉ`.
     * Cột Thao tác của ngày nghỉ có nút nhanh `+` để thêm công việc sự vụ / chờ việc cho chính ngày đó nếu cần.
   * *Dòng Chân Bảng (`tfoot`):* Thể hiện tổng kết tháng gồm: Tổng số công, Tổng tiền công, Thưởng phát sinh, Tổng thu nhập, Phụ cấp gửi xe, Số tiền tạm ứng và **Số tiền thực lĩnh**.
3. **Tiêu Chuẩn Xuất Ảnh Đạt Thẩm Mỹ Doanh Nghiệp (Official Report):**
   * Khung chụp ảnh `#calendar-capture-area` được tích hợp sẵn:
     * Header công ty: *CÔNG TY TNHH ĐẦU TƯ XÂY DỰNG THIÊN SƠN*, tiêu đề báo cáo, kỳ đối soát tháng, họ tên & chức danh kỹ thuật viên, huy hiệu tổng số công và số tiền thực lĩnh.
     * Footer xác nhận: `Kỹ thuật viên ký xác nhận: .......................................`
   * Cơ chế CSS `.capturing-image .hide-on-capture`: Trong lúc chụp ảnh, tất cả các nút bấm giao diện web (nút +, nút Xem phiếu, nút Phát sinh, dấu x xóa phát sinh, cột Thao tác) tự động ẩn hoàn toàn. Bức ảnh PNG xuất ra tinh tươm, phẳng phiu như văn bản in ấn chính thức.
   * Hỗ trợ 2 chế độ: **Sao chép ảnh vào Clipboard** (để dán `Ctrl+V` tức thì vào khung chat Zalo gửi thợ) và **Tải về máy** (file PNG sắc nét độ phân giải cao).
4. **Loại Bỏ Hoàn Toàn Chức Năng Sao Chép Dạng Text Zalo:**
   * Loại bỏ toàn bộ các nút bấm và hàm mã nguồn "Sao chép Zalo" (text thô) trên toàn bộ hệ thống (Toolbar, Bảng 1, Tab 3, Modal), thay thế hoàn toàn bằng định dạng ảnh đồ họa trực quan, chuyên nghiệp và đầy đủ đối soát.

---

## 7. MÔ HÌNH ĐỊNH GIÁ KINH TẾ SƠN DÂN DỤNG (BẢNG TÍNH GIÁ SƠN DÂN DỤNG.XLSX)

### A. Vị Trí & Căn Cứ Lưu Trữ:
* Tệp Excel: `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG\TAILIEU_EXCEL_DOCS\Bảng tính giá sơn dân dụng.xlsx`.
* Căn cứ gốc: Tệp `Mốc tính giá 3m2.xlsx` tại cùng thư mục, với mốc chuẩn $3\text{ m}^2$ có giá vốn $1.887.000\text{ đ}$ ($629.000\text{ đ/m}^2$).
* **Quy chuẩn Phương án 1 (Khách hàng online):** Bổ sung **$5\%$ Chi phí Marketing Online** kết hợp **$5\%$ Kinh doanh/Sale** chốt đơn ($= 10\%$ chi phí thương mại ~ 330k/khách), bảo hành $10\%$, lợi nhuận ròng $\ge 30\%$.

### B. Cấu Trúc Chi Phí & Chuỗi Markup 5 Tầng:
1. **Phân Tách Biến Phí & Định Phí:**
   * *Biến phí theo diện tích $S$:* Vật tư sơn cát ($3\text{ kg/m}^2 \times 100.000\text{ đ/kg} = 300.000\text{ đ/m}^2$) + Keo trám ($50.000\text{ đ/m}^2$) + Vật tư phụ nilon, băng dính ($10.000\text{ đ/m}^2$) = **$360.000\text{ đ/m}^2$**.
   * *Định phí cho 1 khu vực thi công ($\le 5\text{ m}^2$):* Nhân công thợ $600.000\text{ đ/phòng}$ (1 công chuẩn nội thành) + Dụng cụ $60.000\text{ đ/phòng}$ + Khấu hao máy móc $60.000\text{ đ/phòng}$ = **$720.000\text{ đ/phòng}$**.
   * *Tại mốc $3\text{ m}^2$:* Định phí $720.000 / 3 = 240.000\text{ đ/m}^2$ (gồm 200k nhân công + 20k dụng cụ + 20k tài sản), khớp $100\%$ với bảng mốc $3\text{ m}^2$.
2. **Chi Phí Quản Lý & Giá Vốn:**
   * Quản lý $5\%$ tính trên Chi phí trực tiếp.
   * Giá vốn = Chi phí trực tiếp + Quản lý + Khấu hao tài sản.
3. **Chuỗi Markup Tỷ Lệ Chuẩn Xác (Phương Án 1):**
   * Giá sau Bảo hành $10\%$: $P_{BH} = \frac{\text{Giá vốn}}{1 - 10\%} = \frac{\text{Giá vốn}}{0.9}$.
   * Giá sau Marketing Online $5\%$: $P_{MKT} = \frac{P_{BH}}{1 - 5\%} = \frac{P_{BH}}{0.95}$.
   * Giá sau Kinh doanh / Sale $5\%$: $P_{KD} = \frac{P_{MKT}}{1 - 5\%} = \frac{P_{MKT}}{0.95}$.
   * Giá bán gốc lãi $30\%$: $P_{\text{Bán}} = \frac{P_{KD}}{1 - 30\%} = \frac{P_{KD}}{0.7}$.
   * **Công thức gộp siêu gọn:**
     $$P_{\text{Bán}} = \frac{\text{Giá vốn}}{0.9 \times 0.95 \times 0.95 \times 0.7} = \frac{\text{Giá vốn}}{\mathbf{0.568575}} = \text{Giá vốn} \times \mathbf{1.758783}$$
   * *Tại mốc $3\text{ m}^2$:* Thành tiền chuẩn trước làm tròn $= 1.887.000 / 0.568575 = \mathbf{3.318.823\text{ đ}}$ (Đơn giá $= 1.106.274\text{ đ/m}^2$).

### C. Phương Pháp Định Giá Trọn Gói & Nguyên Tắc Làm Tròn Lên Hàng Trăm Nghìn:
1. **Định Giá Trọn Gói Theo Cái / Khu Vực:**
   * Khách hàng dân dụng cải tạo phòng tắm/nhà vệ sinh/ban công có tâm lý mua trọn gói hoàn thiện theo phòng thay vì tính lẻ từng mét vuông.
   * Bảng giá công bố theo gói trọn gói (VNĐ/căn/phòng), đồng thời cung cấp đơn giá quy đổi tương đương theo $\text{m}^2$ để tư vấn viên linh hoạt giải thích khi khách hàng hỏi.
2. **Nguyên Tắc Làm Tròn LÊN Đến Hàng Trăm Nghìn:**
   * Công thức Excel: `ROUNDUP(Thành_Tiền_Gốc, -5)` (hoặc `CEILING(Thành_Tiền_Gốc, 100000)`).
   * Ví dụ thực tế:
     * Phòng $3\text{ m}^2$: $3.318.823\text{ đ} \rightarrow$ **Làm tròn lên $3.400.000\text{ đ/phòng}$** (khớp đúng ví dụ bạn đề xuất).
     * Phòng $1.5\text{ m}^2$: $2.321.593\text{ đ} \rightarrow$ **Làm tròn lên $2.400.000\text{ đ/phòng}$**.
     * Phòng $2.0\text{ m}^2$: $2.654.003\text{ đ} \rightarrow$ **Làm tròn lên $2.700.000\text{ đ/phòng}$**.
     * Phòng $2.5\text{ m}^2$: $2.986.413\text{ đ} \rightarrow$ **Làm tròn lên $3.000.000\text{ đ/phòng}$**.
     * Phòng $4.0\text{ m}^2$: $3.983.643\text{ đ} \rightarrow$ **Làm tròn lên $4.000.000\text{ đ/phòng}$**.
     * Phòng $5.0\text{ m}^2$: $4.648.463\text{ đ} \rightarrow$ **Làm tròn lên $4.700.000\text{ đ/phòng}$**.
3. **Bảo Toàn & Vượt Mục Tiêu Lợi Nhuận $\ge 30\%$:**
   * Nhờ làm tròn LÊN, tỉ lệ lợi nhuận ròng thực tế công ty thu về tại mọi mốc diện tích luôn đạt từ **$30.1\% - 32.3\%$**, loại bỏ hoàn toàn rủi ro hao hụt chi phí.
   * Tại phòng $3\text{ m}^2$ trọn gói $3.400.000\text{ đ}$: Lợi nhuận ròng đạt **$1.076.824\text{ đ}$** ($31.7\%$ doanh thu), chi trả đủ $166.000\text{ đ}$ quảng cáo online, $166.000\text{ đ}$ hoa hồng sale, $210.000\text{ đ}$ quỹ bảo hành và $600.000\text{ đ}$ lương thợ.
4. **Cơ Sở Cập Nhật Vào Mẫu Báo Giá (`bao-gia-1.html`):**
   * Các mốc giá trọn gói chẵn hàng trăm nghìn này là căn cứ chuẩn mực để cập nhật hàm tính giá trong `bao-gia-1.html`, giúp nhân viên kinh doanh báo giá dứt khoát, dễ nhớ và tỷ lệ chốt đơn online cao nhất.

### D. Triển Khai Áp Dụng Trọn Gói Vào Hệ Thống Báo Giá (`bao-gia-1.html` & `Bao_gia_lien_ket_1.html`):
1. **Nguyên Tắc Tính Giá Riêng Biệt Từng Khu Vực (Không Gộp m²):**
   * Mỗi phòng tắm/nhà vệ sinh, ban công, sàn bếp... là một hạng mục độc lập có định phí riêng (thợ, dụng cụ, máy móc, quản lý).
   * **Tuyệt đối không cộng gộp diện tích ($\text{m}^2$) các phòng khác nhau để tra bảng đơn giá chung:**
     * Ví dụ: Dự án có 2 NVS (NVS 1 là $3.0\text{ m}^2$, NVS 2 là $2.0\text{ m}^2$).
     * Giá NVS 1 ($3.0\text{ m}^2$): Tính theo gói $3\text{ m}^2 \rightarrow \mathbf{3.400.000\text{ đ}}$.
     * Giá NVS 2 ($2.0\text{ m}^2$): Tính theo gói $2\text{ m}^2 \rightarrow \mathbf{2.700.000\text{ đ}}$.
     * Tổng giá trị 2 phòng: $3.400.000\text{ đ} + 2.700.000\text{ đ} = \mathbf{6.100.000\text{ đ}}$.
     * Tuyệt đối không cộng $3.0 + 2.0 = 5.0\text{ m}^2$ rồi áp giá $4.700.000\text{ đ}$ (gây thất thoát chi phí thợ và chi phí trực tiếp của 2 phòng riêng biệt).
2. **Hàm Tính Giá Trọn Gói Chuẩn Xác (`calculatePackagePriceForArea(area, isBanCong)`):**
   * *Biến phí:* Sơn lót + phủ $300.000\text{ đ/m}^2$ (Ban công kháng tia UV: $350.000\text{ đ/m}^2$) + Keo trám $50.000\text{ đ/m}^2$ + Phụ liệu $10.000\text{ đ/m}^2$.
   * *Định phí phòng:* Nếu $S \le 5.0\text{ m}^2$: Thợ $600.000\text{ đ}$, Dụng cụ $60.000\text{ đ}$, Khấu hao máy $60.000\text{ đ}$ ($= 720.000\text{ đ/phòng}$). Nếu $S > 5.0\text{ m}^2$: Phần diện tích vượt $+80.000\text{ đ/m}^2$ thợ, $+8.000\text{ đ/m}^2$ dụng cụ, $+8.000\text{ đ/m}^2$ máy móc.
   * *Quản lý trực tiếp:* $+5\%$ trên Chi phí trực tiếp.
   * *Chuỗi Markup chia gộp:* $\text{Giá chuẩn gốc} = \frac{\text{Giá vốn}}{0.568575}$ (bao gồm bảo hành $10\%$, Marketing Online $5\%$, Kinh doanh $5\%$, Lãi ròng $30\%$).
3. **Nguyên Tắc Làm Tròn LÊN Đến Hàng Trăm Nghìn (`roundTo100k`):**
   * Áp dụng `Math.ceil(value / 100000) * 100000`.
   * Đảm bảo giá thành đơn vị khu vực báo cho khách luôn tròn trịa đến 100k, và tỷ lệ lãi ròng thực tế luôn $\ge 30\%$ tại mọi mốc diện tích.
4. **Đồng Bộ & Phân Phối (100% Đồng Nhất):**
   * Đồng bộ 100% nội dung giữa `bao-gia-1.html` và `MAU_BAO_GIA\Bao_gia_lien_ket_1.html`.
   * Cập nhật gói nén `Web_ThienSon_Epoxy.zip` chứa đầy đủ phiên bản mã nguồn mới nhất.

---

## 8. TRUNG TÂM ĐIỀU HÀNH & BÁO CÁO QUẢN TRỊ GIÁM ĐỐC (PHƯƠNG ÁN 1)

### A. Vị Trí Lưu Trữ & Kiến Trúc Liên Thông 1 Cửa:
* **Tệp thực thi độc lập:** `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG\NÂNG CẤP HỆ THỐNG QUẢN TRỊ\NÂNG CẤP HỆ THỐNG QUẢN TRỊ.html`.
* **Thanh Điều Hướng Trung Tâm (Unified Top Command Bar):**
  * Cho phép chuyển đổi tức thì (1 chạm) giữa 4 phân hệ ngay trên cùng một giao diện mà không phải mở nhiều cửa sổ rời rạc:
    1. `📊 1. Quản Trị Giám Đốc` (Bảng điều hành P&L, Cảnh báo công việc & KPI).
    2. `📝 2. Lập Báo Giá` (Nhúng liên thông `../bao-gia-1.html`).
    3. `📋 3. Theo Dõi Dự Án` (Nhúng liên thông `../danh-sach-1.html`).
    4. `👷 4. Chấm Công & Lương` (Nhúng liên thông `../cham-cong-1.html`).
* **Đồng Bộ Dữ Liệu Thời Gian Thực (Zero-Double-Entry):**
  * Dùng chung cơ sở dữ liệu Cloud Firebase (`TS_PROJECT_TRACKING_DATA` & `TS_ATTENDANCE_MANUAL_DATA`), `localStorage` và `BroadcastChannel('TS_SYNC_CHANNEL')`. Nhân viên không phải nhập liệu 2 lần.

### B. 5 Phân Khu Quản Trị Trọng Tâm Dành Cho Giám Đốc & Vận Hành:
1. **Khu Vực I – Trung Tâm Cảnh Báo & Công Việc Cần Lưu Ý Ngay (Tô Màu Nổi Bật):**
   * 🔴 **Thẻ Đỏ (Cần Thu Tiền Ngay):** Tự động quét các dự án đã `"Đã hoàn thành"` nhưng chưa chuyển sang `"Đã thanh toán"` (`Còn lại > 0 đ`). Tích hợp nút 1 chạm **`Thu Đủ Tiền Ngay`** để tất toán tức thì.
   * 🟠 **Thẻ Cam (Cần Gán Thợ / Chốt Lịch):** Quét các đợt thi công đang `"Chờ thi công"` / `"Đang thi công"` mà chưa có tên Kỹ thuật viên hoặc chưa chọn ngày. Tích hợp nút **`Gán Thợ & Lịch`** mở Modal xử lý trong 3 giây.
   * 🟣 **Thẻ Tím (Sàn Ẩm Chờ Hẹn Làm Lại):** Quét các đợt `"Ẩm chưa làm"` (đã phát sinh 500k tiền công thợ kiểm tra) để nhắc nhở liên hệ khách chốt lịch hoàn thiện Lần 2.
   * 🔵 **Thẻ Xanh Lam (Lịch Thi Công Đang Chạy):** Hiển thị danh sách công trình và thợ đang phụ trách.
2. **Khu Vực II – Báo Cáo Tài Chính & Lãi / Lỗ Thực Tế (CEO Real-time P&L):**
   * Bóc tách tự động: `Tổng Doanh Thu Hợp Đồng` $\rightarrow$ `Tiền Mặt Thực Thu` $\rightarrow$ `Công Nợ Phải Thu` $\rightarrow$ `Chi Phí Vật Tư Định Mức (360k/m²)` $\rightarrow$ `Lương Thợ Thực Trả (từ Chấm công)` $\rightarrow$ `Khấu Hao & Quản Lý (5%)` $\rightarrow$ `Quỹ Bảo Hành (10%)` $\rightarrow$ `Chi Phí Marketing (5% định mức hoặc số thực chi Ads)` $\rightarrow$ `Hoa Hồng Sale (5%)` $\rightarrow$ **`LỢI NHUẬN RÒNG THỰC TẾ (VNĐ & %)`**.
3. **Khu Vực III – Bảng Đối Soát Lãi / Lỗ Từng Dự Án (Project Unit Economics):**
   * Soi chi tiết từng dự án trong kỳ; tự động tô nền cảnh báo Đỏ cho dòng còn nợ tiền sau khi hoàn thành, và tô nền Vàng cho dự án có tỷ suất lợi nhuận ròng thấp.
4. **Khu Vực IV & V – Đánh Giá Hiệu Suất Đội Thợ (KPI) & Định Mức Vật Tư Theo Mã Màu:**
   * Xếp hạng hiệu suất 4 kỹ thuật viên (Số công, ca sàn ẩm, ngày chờ việc, tổng lương, doanh thu đóng góp, tỷ lệ Lương/Doanh thu).
   * Thống kê tổng số $\text{kg}$ sơn cần xuất kho ($3\text{ kg/m}^2$), keo trám và chi tiết tiêu thụ theo từng **Mã màu (`KH01` – `KH108`)**.
5. **Tương Thích Đa Thiết Bị & Xuất Ảnh Báo Cáo Giám Đốc:**
   * Tối ưu hóa giao diện cho cả Máy tính (PC/Laptop) và thiết bị di động (iPad, iPhone iOS, điện thoại Android).
   * Tích hợp tính năng **`Xuất Ảnh Báo Cáo Giám Đốc`** (Sao chép trực tiếp vào Clipboard dán Zalo hoặc tải file PNG sắc nét).



---

## 9. NÂNG CẤP MẪU BÁO GIÁ THI CÔNG CHUẨN DOANH NGHIỆP UY TÍN (ROYAL NAVY & GOLD) & ĐỒNG BỘ HỆ THỐNG QUẢN TRỊ

### A. Định Hướng Thiết Kế & Nhận Diện Thương Hiệu (Phương Án 1):
* **Bảng màu chủ đạo:**
  * **Xanh Hải Quân Hoàng Gia (`#1e3a8a` & `#172554`):** Viền trên khung báo giá (`6px`), thanh tiêu đề bảng dự toán và huy hiệu bảo hành, thể hiện sự vững chắc, kỹ thuật chuẩn mực và uy tín pháp nhân.
  * **Vàng Kim Cam Kết (`#d97706` & `#fbbf24`):** Đường viền nhấn kép dưới Header và biểu tượng chứng nhận chất lượng.
  * **Đỏ đặt cọc (`#dc2626`) & Xanh lục nghiệm thu (`#059669`):** Phân tách trực quan dòng tiền Tạm ứng và Còn lại.
* **Cấu trúc Header Pháp Nhân & Tiêu Đề Báo Giá:**
  * Bố cục Flexbox 2 đầu cân đối: Bên trái gồm Logo Thiên Sơn Epoxy + Tên pháp nhân chính thức **`CÔNG TY TNHH ĐẦU TƯ XÂY DỰNG THIÊN SƠN`** + dòng định vị **`Chuyên gia Thi công Sơn Cát Màu & Chống Thấm Dân Dụng`** (ép hiển thị trọn vẹn trên 1 dòng với `white-space: nowrap`).
  * Bên phải gồm Huy hiệu **`BÁO GIÁ CHÍNH THỨC`** và Ngày lập báo giá.
  * Khung tiêu đề trung tâm (`.quote-title-banner`): **`BẢNG BÁO GIÁ THI CÔNG SƠN CÁT MÀU`** kèm thông điệp giá trị cốt lõi (**`Giải pháp chống thấm – Chống trơn trượt – Không mạch – Thẩm mỹ hiện đại`**).
  * Thanh tiêu đề khung Bảo hành liền mạch (`.quote-warranty-header`): **`Cam kết chất lượng và Chế độ bảo hành 12 tháng`**.

### B. Chuẩn Hóa Bộ Font Tiếng Việt `Be Vietnam Pro` Toàn Hệ Thống (Zero Glyph Fallback):
1. **Xóa Sổ Hiện Tượng Chữ Đậm Chữ Nhạt (Glyph Fallback):**
   * Thay thế toàn bộ font `Outfit` / `Montserrat` bằng bộ font **`Be Vietnam Pro`** (`wght@300;400;500;600;700;800`) được thiết kế chuyên biệt cho cấu trúc dấu Tiếng Việt.
   * Kích hoạt `font-synthesis: none`, `-webkit-font-smoothing: antialiased`, kích thước chữ số nguyên (`11px`, `12px`, `13px`, `16px`) và đồng nhất `font-weight` trong từng vùng/hàng, giúp mọi chữ cái có dấu và không dấu trong cùng một khu vực đều nét 100%.
2. **Tối Ưu Hóa Bố Cục Chống Nhảy Dòng (Zero Unnecessary Line-Wrap):**
   * Nâng `.container` từ `1140px` lên `1280px` và điều chỉnh tỷ lệ `.grid-layout` thành `0.95fr 1.05fr`.
   * Gộp `Khách hàng` và `Điện thoại` trên cùng 1 hàng ngang 4 cột; dành trọn chiều ngang (`colspan="3"`) cho `Địa chỉ` và `Lịch thi công`.
   * Áp dụng `white-space: nowrap` và `font-variant-numeric: tabular-nums` cho toàn bộ tiêu đề cột và số tiền.
   * Thay danh sách bảo hành dọc bằng 3 huy hiệu ngang (`.warranty-pill`): `✔ Bong tróc màng sơn` | `✔ Phồng rộp bề mặt` | `✔ Thấm dột qua sàn`.

### C. Đồng Bộ Liên Thông Toàn Hệ Thống (4 Phân Hệ):
* Đồng bộ 100% bộ font `Be Vietnam Pro` và mẫu báo giá mới tại:
  1. `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG\NÂNG CẤP HỆ THỐNG QUẢN TRỊ\NÂNG CẤP HỆ THỐNG QUẢN TRỊ.html`
  2. `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG\bao-gia-1.html` & `MAU_BAO_GIA\Bao_gia_lien_ket_1.html`
  3. `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG\danh-sach-1.html`
  4. `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG\cham-cong-1.html`
  5. Gói nén `D:\AI agent antigravity GG\SƠN DÂN DỤNG\BÁO GIÁ THI CÔNG\Web_ThienSon_Epoxy.zip`.
* **Làm Sạch Dữ Liệu Thử Nghiệm (Bản Trống - Clean Slate):**
  * Thiết lập cơ chế tự động xóa cứng 1 lần (`TS_CLEAN_SLATE_20261019_V1` & `TS_CLOUD_CLEAN_SLATE_20261019_V1`) toàn bộ dữ liệu dự án cũ (`TS_PROJECT_TRACKING_DATA`) và chấm công phát sinh cũ (`TS_ATTENDANCE_MANUAL_DATA`) trên cả trình duyệt (`localStorage`) và đám mây (`Firebase`), đồng thời sửa lỗi đồng bộ trạng thái trống (`val === null`) để đưa toàn bộ 4 phân hệ về bản trống `0` dự án phục vụ đánh giá tính năng từ đầu.

---

## 10. TRÌNH ĐIỀU PHỐI & TỰ ĐỘNG TÁCH ĐỢT SÀN ẨM THÔNG MINH (AUTO-SPLIT 2 LẦN / 3 LẦN / N LẦN)

### A. Ba Kịch Bản Thực Tế Được Giải Quyết Triệt Để (Phương Án 1):
1. **Kịch bản 1 — Từ 2 khu vực trở lên làm cùng ngày, có khu bị ẩm & có khu đủ điều kiện thi công (Tự động tách 3 Lần):**
   * **Lần 1 (`Ẩm chưa làm`, `isDampLog: true`):** Lưu lịch sử khu vực bị ẩm tại ngày gốc. Cho phép tích chọn linh hoạt kỹ thuật viên hưởng công sàn ẩm `500.000đ` hoặc bấm **"Bỏ chọn tất cả (0 KTV)"** nếu gộp cả 2 kỹ thuật sang làm khu khô hoặc điều chuyển việc khác (tránh trả trùng công `500k` + công hoàn thành trong cùng 1 buổi).
   * **Lần 2 (`Đang thi công` / `Đã hoàn thành` / `Đã thanh toán`):** Ghi nhận khu vực không bị ẩm thi công ngay trong ngày gốc; cho phép chọn 1 hoặc 2 kỹ thuật viên cùng làm và nhận đủ lương hoàn thành như thông thường.
   * **Lần 3 (`Chờ thi công`):** Tự động tạo đợt mới cho khu vực bị ẩm với lịch ngày khác (`Chưa chọn` hoặc chọn ngày hẹn mới ngay) và phân bổ kỹ thuật viên; khi hoàn thành được tính đủ lương hoàn thành mà không ghi đè các đợt trước.
2. **Kịch bản 2 — Dự án 1 khu vực duy nhất bị ẩm (Tự động tách 2 Lần độc lập):**
   * **Lần 1 (`Ẩm chưa làm`, `isDampLog: true`):** Giữ nguyên ngày đến kiểm tra và kỹ thuật viên phụ trách để khóa cứng khoản công sàn ẩm **`500.000đ`** trên bảng chấm công.
   * **Lần 2 (`Chờ thi công`):** Tự động sinh đợt mới cho khu vực đó để hẹn lịch ngày khác. Khi thi công xong và chuyển Lần 2 sang `Đã hoàn thành` / `Đã thanh toán`, kỹ thuật viên được cộng thêm công hoàn thành (**`600.000đ / 700.000đ`**) vào đúng ngày mới, tuyệt đối không ghi đè làm mất `500.000đ` của Lần 1.
3. **Kịch bản 3 — Từ 2 khu vực trở lên cùng ngày và ĐỀU BỊ ẨM (Hỗ trợ 2 chế độ tách linh hoạt):**
   * **Lần 1 (`Ẩm chưa làm`, `isDampLog: true`):** Ghi nhận toàn bộ các khu vực bị ẩm trong ngày gốc và tính công `500.000đ/người` cho kỹ thuật viên được tích chọn.
   * **Các đợt thi công lại (`Chờ thi công`):** Hiển thị tùy chọn ngay trong hộp thoại:
     * **Chế độ Gộp chung (`GROUP`):** Gộp các khu vực ẩm vào 1 đợt `Lần 2 (Chờ thi công)` để hẹn làm lại cùng ngày (vẫn có thể bấm `Sửa` để tách ngày riêng về sau).
     * **Chế độ Tách rời từng khu vực (`SEPARATE`):** Tách ngay mỗi khu vực ẩm thành 1 lần `Chờ thi công` riêng biệt (`Lần 2`, `Lần 3`...) để xếp lịch khác ngày hoặc phân bổ thợ độc lập cho từng nhà vệ sinh.

### B. Cơ Chế Bảo Toàn Doanh Thu Hợp Đồng & Cô Lập Đợt Khi Chỉnh Sửa:
* **Không Nhân Đôi Doanh Thu / Diện Tích (`isDampLog: true`, `cost: 0`):** Các đợt lịch sử sàn ẩm (`isDampLog: true`) chỉ phục vụ lưu vết và chấm công `500.000đ` bên `cham-cong-1.html`, có `getCostOfItemOrPhase(ph) = 0` nên Tổng tiền hợp đồng, Đã tạm ứng, Còn lại và thống kê $\text{m}^2$ vật tư sơn không bao giờ bị cộng trùng.
* **Khóa Bảo Vệ Đợt Ẩm Khi Tất Toán:** Khi chuyển trạng thái tổng của dự án sang `Đã thanh toán` (hoặc bấm `Thu Đủ Tiền Ngay` trên Trung tâm Quản trị), hệ thống chỉ chuyển các đợt thi công thực tế sang `Đã thanh toán` và giữ nguyên trạng thái `Ẩm chưa làm` của đợt `isDampLog`.
* **Chỉnh Sửa Cô Lập Theo Từng Lần (`saveProjectEdit`):** Khi bấm nút `Sửa` ở bất kỳ `Lần` nào, hộp thoại chỉ chỉnh sửa (hoặc tách nhỏ nếu chọn khác ngày) đúng `Lần` đó, tuyệt đối không gộp ngược làm mất các đợt đã tách.
