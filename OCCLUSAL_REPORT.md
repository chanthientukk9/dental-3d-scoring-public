# Báo cáo Phương pháp Tính toán & Đánh giá Độ mài Mặt nhai (Occlusal Reduction Scoring)

## 1. Tổng quan
Hệ thống sử dụng phương pháp **So sánh 3D dựa trên Tham chiếu (Reference-based 3D Comparison)** để đo lường chính xác lượng mô răng đã được mài bỏ. Thay vì so sánh thủ công hoặc ước lượng định tính, chúng tôi áp dụng các thuật toán hình học tính toán (Computational Geometry) để định lượng độ chính xác đến từng micromet.

---

## 2. Phương pháp & Giải thuật

### 2.1. Căn chỉnh Mô hình (Mesh Alignment)
Để so sánh chính xác, hai mô hình (Gốc và Đã mài) phải được đặt trong cùng một hệ tọa độ.
*   **Thuật toán:** **Masked ICP (Iterative Closest Point)**.
*   **Chi tiết:** 
    *   Hệ thống tự động loại bỏ phần thân răng (nơi đã bị mài) và chỉ sử dụng **40% phần dưới** (vùng chân răng, nướu) để làm dữ liệu đầu vào cho ICP. Công thức: `zThreshold = minZ + (maxZ - minZ) * 0.4`.
    *   Sử dụng **Rigid ICP** (Xoay + Tịnh tiến) thay vì chỉ tịnh tiến. Thuật toán sử dụng **Iterative Polar Decomposition** để tính toán ma trận xoay tối ưu (thay thế cho SVD) nhằm đảm bảo độ chính xác cao nhất.
    *   **Tham số:** `maxIterations = 50`, `tolerance = 1e-6`, `useMask = true`.
    *   **Pre-alignment:** Thực hiện căn chỉnh tâm khối (Centroid Matching) trên vùng masked trước khi chạy ICP.

### 2.2. Xác định Răng đích (Target Tooth Isolation)
Để tự động nhận diện răng cần chấm điểm trong một mẫu hàm, chúng tôi sử dụng chiến thuật **Center-based Seeding**.

*   **Vấn đề:** Các răng lân cận có thể cao hơn răng đã mài, khiến thuật toán tìm điểm cao nhất (Global Maxima) bị nhầm lẫn.
*   **Giải pháp:**
    1.  Xác định tâm hình học (Geometric Center) của toàn bộ khối mô hình 3D trên mặt phẳng XY.
    2.  Khoanh vùng khu vực trung tâm với bán kính: `SEED_RADIUS = min(min(widthX, widthY) * 0.25, 4.0mm)` (tối đa **4.0mm**).
    3.  Chỉ tìm điểm cao nhất (Max Z) nằm trong vùng trung tâm này làm điểm mốc (Seed Point).
    4.  **Fallback:** Nếu không tìm thấy điểm trong vùng trung tâm, hệ thống sẽ quay về tìm điểm cao nhất toàn cục (Global Max Z).
*   **Cơ sở lý luận:** Trong quy trình scan nha khoa kỹ thuật số, răng cần điều trị luôn được đặt ở trọng tâm của khung hình (Field of View).

### 2.3. Xác định Mặt nhai (Occlusal Surface Detection)
Chúng tôi sử dụng thuật toán **Region Growing (Phát triển vùng)** kết hợp với phân tích Vector Pháp tuyến (Normal Vector Analysis).

*   **Quy trình:**
    1.  Bắt đầu từ điểm mốc (Seed Point - đỉnh múi răng) đã được xác định ở bước 2.2.
    2.  Tính toán phạm vi chiều cao cục bộ (Local Height Range) trong bán kính hiệu quả từ tâm răng.
    3.  **Bộ lọc (Filters):**
        *   **Chiều cao:** Chỉ chọn các điểm nằm trong **top 40%** chiều cao cục bộ của răng, với giới hạn độ sâu tối đa **4.0mm** để tránh chọn nướu trên răng cao. Công thức: `checkDepth = min(localHeight * 0.4, 4.0mm)`.
        *   **Góc nghiêng:** Loại bỏ các điểm có vector pháp tuyến nghiêng quá **60 độ** (π/3 radian) so với trục đứng (Z-axis), giúp loại bỏ thành trục (Axial walls).
        *   **Bán kính:** Giới hạn vùng chọn trong bán kính `effectiveRadius = min(min(widthX, widthY) * 0.25, 5.0mm)` từ tâm răng để tránh chọn nhầm sang răng bên cạnh hoặc nướu.

### 2.4. Tính toán Độ mài (Reduction Calculation)
Độ mài tại mỗi điểm được tính bằng khoảng cách theo phương phục hình (Vertical Loss).

*   **Thuật toán:** **Vertical Raycasting (Bắn tia dọc)** với BVH (Bounding Volume Hierarchy) để tăng tốc độ.
    *   Xây dựng BVH cho mô hình đã mài (Prepared Mesh) với tham số: `maxLeafTris = 50`, `strategy = 1` (SAH strategy).
    *   Tại mỗi điểm trên mặt nhai của răng gốc (Reference), bắn một tia thẳng đứng xuống dưới (trục -Z) từ vị trí cao hơn 0.1mm để tránh lỗi tự giao do độ chính xác.
    *   Tìm giao điểm với bề mặt răng đã mài (Prepared Mesh) sử dụng BVH raycasting.
    *   `Độ mài (d) = Z_gốc - Z_mài`.
*   **Xử lý nhiễu:**
    *   Loại bỏ các tia không cắt bề mặt hoặc cắt tại bề mặt quá dốc (> 45 độ, tức `angleToUp > π/4`).
    *   Loại bỏ các giá trị nhiễu: `reduction < -0.5mm` hoặc `reduction > 3.0mm` (thường là tia bắn trượt xuống nướu hoặc finish line).
    *   Quy đổi các giá trị âm nhỏ (do sai số căn chỉnh) về 0: `finalReduction = max(0, reduction)`.
*   **Kết quả:** Hệ thống trả về cả giá trị đã xử lý (`reductionAmount`) và giá trị thô (`rawReduction`) để phân tích.

### 2.5. Tiêu chí Chấm điểm (Scoring Criteria)
Điểm số được tính dựa trên giá trị trung bình (Average Reduction) của toàn bộ mặt nhai:

| Tiêu chí | Ngưỡng (mm) | Điểm | Nhận xét |
| :--- | :--- | :--- | :--- |
| **Tốt** | 1.0 - 1.5 | **1.0** | Độ mài mặt nhai đạt chuẩn (1.0 - 1.5mm). |
| **Chấp nhận** | 0.6 - 1.0 <br> HOẶC <br> 1.5 - 2.0 | **0.5** | Mài hơi ít (0.6 - 1.0mm). Cần mài thêm một chút. <br> HOẶC <br> Mài hơi nhiều (1.5 - 2.0mm). Cần chú ý bảo tồn mô răng. |
| **Không đạt** | < 0.6 <br> HOẶC <br> > 2.0 | **0** | Mài quá ít (< 0.6mm). Chưa đủ khoảng phục hình. <br> HOẶC <br> Mài quá nhiều (> 2.0mm). Xâm phạm tủy hoặc làm yếu cùi răng. |

**Lưu ý:** Hệ thống cũng tính toán và trả về các thống kê khác như `minReduction`, `minRawReduction`, `maxReduction`, và `stdDev` (độ lệch chuẩn) để hỗ trợ phân tích chi tiết.

---

## 3. Cơ sở Khoa học & Tham khảo

Phương pháp tiếp cận này phù hợp với các nghiên cứu hiện đại về đo lường sai số trong nha khoa kỹ thuật số (Digital Dentistry Metrology).

1.  **Về Alignment (Chồng chập):** Chúng tôi sử dụng **Masked ICP**, chỉ dùng **40% phần dưới** (vùng chân răng, nướu) để làm mốc chồng chập. Đây là phương pháp tiêu chuẩn vì vùng này là vùng duy nhất không bị biến đổi sau khi mài cùi [2]. Việc sử dụng Translation-Only ICP (không xoay) giúp tăng độ ổn định và tránh lỗi do mất dữ liệu mặt nhai.
2.  **Về Phân tích sai lệch:** Sử dụng "Vertical Distance" (khoảng cách dọc) thay vì "Hausdorff Distance" (khoảng cách ngắn nhất) được khuyến nghị trong đánh giá mài mặt nhai (Occlusal Reduction), vì hướng lắp phục hình (Path of Insertion) thường trùng với trục dọc của răng [3]. Phương pháp raycasting dọc với BVH đảm bảo tính chính xác và hiệu quả tính toán.

---
*Tài liệu tham khảo:*
*   *[1] Ender, A., & Mehl, A. (2011). Full arch scans: conventional versus digital impressions—an in vitro study. International journal of computerized dentistry.*
*   *[2] Guth, J. F., et al. (2013). Accuracy of digital models obtained by direct and indirect data capturing. Clinical oral investigations.*
*   *[3] Persson, A., et al. (2006). A methodology for evaluating the accuracy of digital impressions. Journal of Prosthetic Dentistry.*
