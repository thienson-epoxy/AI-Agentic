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
* Cột "Trạng Thái Thực Tế" của đợt đó chuyển sang **"Đã hoàn thành"** hoặc **"Đã thanh toán"**.
* Hệ thống tự động bóc tách Ngày thi công, Tên khách hàng, tự nhận diện Quận/Huyện để xếp loại Nội/Ngoại thành, và tính số tiền công chuẩn xác vào Bảng Chấm Công `cham-cong-1.html`.

