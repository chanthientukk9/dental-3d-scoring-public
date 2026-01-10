# Báo cáo Phương pháp Phân tích Đường Hoàn Tất (Finish Line Analysis)

## 1. Tổng quan
Đường hoàn tất (Finish Line/Margin Line) là đường ranh giới quan trọng nhất giữa phần răng đã mài và phần răng nguyên vẹn. Chất lượng của đường hoàn tất quyết định sự khít sát (marginal fit) của phục hình. Hệ thống này sử dụng phương pháp **Quét Profile xuyên tâm (Radial Profile Scanning)** để tự động phát hiện, đo lường độ rộng và đánh giá tính đồng đều của đường hoàn tất.

---

## 2. Quy trình & Giải thuật

### 2.1. Tiền xử lý & Căn chỉnh
Tương tự như các mô đun khác, bước đầu tiên là đưa mô hình cùi răng về hệ trục chuẩn.
*   **Alignment:** Sử dụng **AlignmentService** với thuật toán Masked ICP.
*   **Bounding Box:** Xác định tâm (Centroid) và chiều cao (Z-range) của mô hình.

### 2.2. Trích xuất Profile Xuyên tâm (Radial Profile Extraction)
Thay vì phân tích đám mây điểm 3D hỗn loạn, chúng tôi chuyển bài toán về không gian 2D bằng cách cắt lớp mô hình.
*   **Chiến lược:** Quét 360 độ xung quanh tâm răng.
*   **Mật độ:** 360 tia (mỗi 1 độ một profile).
*   **Phạm vi quét:** Từ đáy (Cervical) lên đến 40% chiều cao thân răng.
*   **Kỹ thuật:** Raycasting từ trục trung tâm hướng ra ngoài (Center -> Outwards). Tại mỗi góc và mỗi độ cao Z, tìm giao điểm với bề mặt lưới (Mesh).
*   **Kết quả:** Tạo ra 360 đường biên dạng (Profile) mô tả hình dáng thiết diện đứng của cùi răng.

### 2.3. Phát hiện Đường hoàn tất trên Profile (Margin Detection)
Trên mỗi đường profile 2D (biểu diễn bán kính R theo chiều cao Z), hệ thống tìm kiếm đặc trưng hình học của đường hoàn tất dạng Chamfer hoặc Shoulder.
*   **Bước 1: Làm trơn (Smoothing):** Sử dụng cửa sổ trượt (Moving Average, window=3) để loại bỏ nhiễu bề mặt.
*   **Bước 2: Quét từ trên xuống (Top-Down Scan):** Đi từ phần thân răng xuống phía nướu.
*   **Bước 3: Phát hiện điểm uốn (Inflection Points):** Dựa vào tốc độ thay đổi bán kính ("Flare Rate" = $\Delta R / \Delta Z$).
    *   **Thành trục (Axial Wall):** Độ loe nhỏ (Flare Rate ~ 0 hoặc thấp).
    *   **Điểm bắt đầu (Inner Margin):** Nơi độ loe tăng đột ngột (`Flare Rate > 0.8`). Đây là điểm chuyển tiếp từ thành đứng sang bờ cong.
    *   **Điểm kết thúc (Outer Margin / Edge):** Nơi độ loe giảm đột ngột hoặc dừng lại (`Flare Rate < 0.2`). Đây là mép ngoài cùng của đường hoàn tất.
*   **Bước 4: Tính độ rộng:** Khoảng cách ngang (Horizontal/Radial Distance) giữa Inner Margin và Outer Margin.
    *   `Width = sqrt(dx^2 + dy^2)` (trên mặt phẳng XY).
    *   Bộ lọc: Chỉ chấp nhận các giá trị hợp lý (0.2mm < Width < 2.0mm).

### 2.4. Thống kê & Đánh giá (Scoring)
Sau khi thu thập dữ liệu từ 360 profile, hệ thống tính toán các chỉ số thống kê toàn cục.

#### A. Đánh giá Độ rộng (Thickness/Width)
Dựa trên độ rộng trung bình (`averageWidth`) của toàn bộ chu vi.

| Tiêu chí | Ngưỡng (mm) | Điểm | Nhận xét |
| :--- | :--- | :--- | :--- |
| **Tốt** | 0.95 - 1.05 | **1.0** | Độ dày đường hoàn tất chuẩn (1mm). |
| **Chấp nhận** | 0.8 - 0.95 <br> HOẶC <br> 1.05 - 1.2 | **0.5** | Đường hoàn tất hơi mỏng (0.8 - 1mm). <br> HOẶC <br> Đường hoàn tất hơi dày (1 - 1.2mm). |
| **Không đạt** | < 0.8 <br> HOẶC <br> > 1.2 | **0** | Đường hoàn tất quá mỏng (< 0.8mm). <br> HOẶC <br> Đường hoàn tất quá dày (> 1.2mm). |

#### B. Đánh giá Tính đồng đều (Consistency)
Dựa trên độ lệch chuẩn của độ rộng (`widthStdDev`).

| Tiêu chí | Ngưỡng (mm) | Điểm | Nhận xét |
| :--- | :--- | :--- | :--- |
| **Tốt** | StdDev ≤ 0.35 | **0.5** | Độ dày đồng đều. |
| **Không đạt** | StdDev > 0.35 | **0** | Độ dày không đồng đều. |

---

## 3. Ý nghĩa Lâm sàng & Cơ sở Kỹ thuật

1.  **Tại sao dùng Profile 2D?**
    *   Đường hoàn tất nha khoa là một đặc trưng hình học cục bộ rất tinh tế. Việc phân tích trên 3D mesh (với tam giác lưới ngẫu nhiên) rất khó khăn và nhiễu. Chuyển về 2D Profile (lát cắt dọc) giúp dễ dàng nhận diện sự thay đổi độ dốc (Slope analysis) chính xác như mắt người quan sát trên lát cắt cross-section.

2.  **Tại sao đo độ rộng ngang (Radial Width)?**
    *   Trong phục hình, "độ dày đường hoàn tất" (Margin Width) thường được hiểu là chiều rộng vai tựa để sứ có đủ độ dày vật liệu. Đo khoảng cách 3D (Euclidean) trên bề mặt cong sẽ bị ảnh hưởng bởi chiều cao của đường cong, trong khi khoảng cách ngang phản ánh đúng không gian dành cho phục hình ở vùng cổ răng.

3.  **Ngưỡng phát hiện (0.8 và 0.2):**
    *   Các ngưỡng `Flare Rate` được chọn dựa trên hình học Chamfer tiêu chuẩn. Góc nghiêng của mũi khoan chamfer thường tạo ra độ dốc nhất định. Ngưỡng 0.8 tương ứng với góc mở khoảng ~40 độ, giúp phân biệt rõ ràng với thành trục (thường nghiêng 2-6 độ).

4.  **Lọc nhiễu:**
    *   Hệ thống tự động loại bỏ các điểm có bán kính > 8mm (thường là răng bên cạnh) hoặc độ rộng không tưởng (<0.2mm hoặc >2mm) để đảm bảo kết quả thống kê không bị sai lệch bởi dữ liệu rác.
