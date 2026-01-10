# Báo cáo Phương pháp Tính toán Góc Hội Tụ (Total Occlusal Convergence - TOC)

## 1. Tổng quan
Báo cáo này trình bày phương pháp hình học tính toán (Computational Geometry) để tự động đo lường **Tổng góc hội tụ (Total Occlusal Convergence - TOC)** của cùi răng đã mài. Đây là chỉ số quan trọng nhất để đánh giá khả năng lưu giữ (retention) và kháng lực (resistance) của phục hình cố định.

---

## 2. Quy trình & Giải thuật

### 2.1. Tiền xử lý: Đồng trục hướng lắp (Path of Insertion Alignment)
Trước khi đo góc, hệ thống phải xác định được "hướng lắp phục hình".
*   **Phương pháp:** Sử dụng thuật toán **Masked ICP (Iterative Closest Point)** để chồng chập mẫu răng mài (Prepared) lên mẫu răng gốc (Reference).
*   **Chi tiết:**
    *   Chỉ sử dụng **40% phần dưới** (vùng chân răng, nướu) để làm dữ liệu đầu vào cho ICP, tránh ảnh hưởng từ vùng đã mài.
    *   Sử dụng **Rigid ICP** (Xoay + Tịnh tiến) thay vì chỉ tịnh tiến. Thuật toán sử dụng **Iterative Polar Decomposition** để tính toán ma trận xoay tối ưu (thay thế cho SVD) nhằm đảm bảo độ chính xác cao nhất.
    *   **Tham số:** `maxIterations = 50`, `tolerance = 1e-6`, `useMask = true`.
    *   **Pre-alignment:** Thực hiện căn chỉnh tâm khối (Centroid Matching) trên vùng masked trước khi chạy ICP.
*   **Lý luận:** Răng gốc thường có trục thẳng đứng tự nhiên. Việc căn chỉnh này đồng nhất "Trục Z" của hệ toạ độ 3D với "Hướng lắp" (Path of Insertion) của cùi răng [1].

### 2.2. Bước 1: Xác định Răng đích (Target Isolation)
Trong trường hợp file scan chứa nhiều răng hoặc mô nướu, cần cô lập răng cần chấm điểm.
*   **Thuật toán:** **Center-based Seeding (Khoanh vùng trọng tâm)**.
*   **Cách làm:**
    1.  Tính toán hộp bao (Bounding Box) của toàn bộ file scan.
    2.  Xác định tâm hình học (Centroid) trên mặt phẳng XY: `centerX = (minX + maxX) / 2`, `centerY = (minY + maxY) / 2`.
    3.  Tính bán kính cô lập: `isolationRadius = min(widthX, widthY) * 0.4` (40% của cạnh ngắn nhất).
    4.  Chỉ thu thập các điểm dữ liệu nằm trong bán kính này từ tâm.
    5.  **Fallback:** Nếu không tìm thấy điểm nào trong vùng trung tâm, hệ thống sẽ sử dụng toàn bộ bounding box.
*   **Cơ sở:** Trong nha khoa kỹ thuật số, răng cần điều trị luôn là tiêu điểm và được đặt ở trung tâm khung hình scan (Field of View). Các điểm dữ liệu ở rìa thường là răng lân cận hoặc nhiễu [2].

### 2.3. Bước 2: Xác định Mặt thành (Axial Wall Detection)
Cần phân biệt "Thành răng" (nơi đo góc) với "Mặt nhai" (Occlusal) và "Đường hoàn tất" (Margin).
*   **Thuật toán:** **Lọc kép (Dual Filtering)** dựa trên Chiều cao và Vector pháp tuyến.
*   **Tiêu chí lọc:**
    1.  **Vị trí (Z-Height):** 
        *   Tính chiều cao cục bộ (Local Height) trong vùng cô lập: `height = maxZ - minZ`.
        *   Loại bỏ **10% đỉnh cao nhất**: `topThreshold = maxZ - (height * 0.10)` (mặt nhai).
        *   Loại bỏ **15% đáy thấp nhất**: `bottomThreshold = minZ + (height * 0.15)` (vùng đường hoàn tất cong/chamfer).
        *   Chỉ chọn các điểm nằm trong khoảng: `bottomThreshold < z < topThreshold`.
    2.  **Hướng (Normal Vector):** Chỉ chọn các điểm có Vector pháp tuyến ($\vec{n}$) tạo với trục đứng ($\vec{Z}$) một góc từ **45° đến 100°**.
        *   $< 45^\circ$: Mặt nhai (nằm ngang).
        *   $> 100^\circ$: Vùng lẹm (Undercut) quá mức hoặc lỗi scan.
        *   Công thức: `angleDeg = radToDeg(angleTo(upVector))`, với `upVector = (0, 0, 1)`.

### 2.4. Bước 3: Tính toán & Phân vùng (Segmentation & Calculation)
Góc hội tụ không được tính trên toàn bộ bề mặt gộp chung, mà phải chia theo các cặp mặt đối diện.

1.  **Tính góc tại từng điểm:**
    $$ \text{Góc nghiêng (Taper)} = 90^\circ - \text{Góc}(\vec{n}, \vec{Z}) $$
    *   Nếu thành răng thẳng đứng: Góc = 0°.
    *   Nếu thành răng thuôn vào trong: Góc > 0° (Convergence).
    *   Nếu thành răng mở ra ngoài: Góc < 0° (Undercut).
    *   **Công thức:** `taper = 90 - angleDeg`, với `angleDeg = radToDeg(angleTo(upVector))`.

2.  **Phân vùng (Segmentation) sử dụng PCA:**
    *   **Bước 1:** Tính tâm khối (Centroid) của tất cả các điểm trong vùng axial.
    *   **Bước 2:** Thực hiện **PCA (Principal Component Analysis)** trên mặt phẳng XY để tự động phát hiện trục chính (Major Axis) và trục phụ (Minor Axis) của răng.
        *   Tính ma trận hiệp phương sai (Covariance Matrix): `[[sxx, sxy], [sxy, syy]]`.
        *   Tính eigenvalue và eigenvector lớn nhất để xác định hướng trục chính.
    *   **Bước 3:** Xoay hệ tọa độ để căn chỉnh trục chính với trục X toàn cục.
        *   **Heuristic:** Trục dài (Major Axis) thường là Mesial-Distal, trục ngắn (Minor Axis) thường là Buccal-Lingual.
    *   **Bước 4:** Chia các điểm thành 4 vùng dựa trên góc cực (Polar Angle) sau khi xoay:
        *   **Buccal (+Y):** 45° - 135°
        *   **Mesial (-X):** 135° - 225°
        *   **Lingual (-Y):** 225° - 315°
        *   **Distal (+X):** 315° - 360° hoặc 0° - 45°

3.  **Tính TOC (Total Occlusal Convergence):**
    *   Tính giá trị trung bình (Mean) của taper trong mỗi sector.
    *   $TOC_{B-L} = \text{Mean}(\text{Buccal}) + \text{Mean}(\text{Lingual})$
    *   $TOC_{M-D} = \text{Mean}(\text{Mesial}) + \text{Mean}(\text{Distal})$
    *   Hệ thống cũng trả về các thống kê khác: `min`, `max`, `count` cho mỗi sector.

---

## 3. Cơ sở Khoa học & Tham chiếu

Phương pháp tiếp cận này dựa trên các nguyên tắc vàng trong Phục hình cố định:

1.  **Tại sao phải đo TOC thay vì độ nghiêng từng thành?**
    *   Theo **Shillingburg** và **Goodacre**, khả năng lưu giữ của mão răng phụ thuộc vào tổng góc hội tụ của hai thành đối diện. Một thành có thể thẳng đứng (0°), thành kia nghiêng 10° vẫn tạo ra TOC 10° chấp nhận được [3].

2.  **Ngưỡng đánh giá (Scoring Thresholds):**
    
    **Mesial-Distal (M-D):**
    *   **Tốt (Good - 1.0 điểm):** 6° - 12°
    *   **Chấp nhận (Acceptable - 0.5 điểm):** 2° - 6° hoặc 12° - 20°
        *   Nếu < 6°: "Mesial-Distal is slightly too parallel"
        *   Nếu > 12°: "Mesial-Distal is slightly overtapered"
    *   **Không đạt (Fail - 0 điểm):** < 2° hoặc > 20°
        *   Nếu < 2°: "Mesial-Distal is too parallel/undercut risk"
        *   Nếu > 20°: "Mesial-Distal is significantly overtapered"
    
    **Buccal-Lingual (B-L):**
    *   **Tốt (Good - 1.0 điểm):** 6° - 20°
    *   **Chấp nhận (Acceptable - 0.5 điểm):** 0° - 6° hoặc 20° - 30°
        *   Nếu < 6°: "Buccal-Lingual is slightly too parallel"
        *   Nếu > 20°: "Buccal-Lingual is slightly overtapered"
    *   **Không đạt (Fail - 0 điểm):** < 0° hoặc > 30°
        *   Nếu < 0°: "Buccal-Lingual has undercut"
        *   Nếu > 30°: "Buccal-Lingual is significantly overtapered"
    
    **Lưu ý:** Hệ thống đánh giá riêng biệt cho từng hướng (M-D và B-L), và trả về điểm số, grade, và feedback cụ thể cho mỗi hướng.

3.  **Tại sao loại bỏ vùng rìa (10% Top, 15% Bottom)?**
    *   Vùng chuyển tiếp giữa mặt nhai và thành bên (bo tròn) và vùng đường hoàn tất (chamfer/shoulder) có độ cong hình học tự nhiên, không phản ánh độ thuôn thực tế của thành cùi. Việc đưa các điểm này vào sẽ làm sai lệch (thường là tăng giả tạo) chỉ số TOC [4].

4.  **Tại sao sử dụng PCA để phân vùng?**
    *   PCA tự động phát hiện hướng chính của răng dựa trên hình dạng thực tế, không cần giả định trước về hướng của răng. Điều này giúp hệ thống hoạt động chính xác với các răng có hướng khác nhau (răng cửa, răng hàm, răng nghiêng).
    *   Heuristic mapping (Major Axis → Mesial-Distal, Minor Axis → Buccal-Lingual) dựa trên đặc điểm giải phẫu học: trục dài của răng thường là hướng Mesial-Distal.

---

### Tài liệu tham khảo (References)
*   *[1] Tiu, J., et al. (2015). "A new method for the 3D measurement of total occlusal convergence." Journal of Dentistry.*
*   *[2] Ender, A., & Mehl, A. (2011). "Accuracy of complete-arch dental impressions: a new method of measuring trueness and precision."*
*   *[3] Shillingburg, H. T., et al. "Fundamentals of Fixed Prosthodontics." Quintessence Publishing.*
*   *[4] Goodacre, C. J., et al. (2001). "Designing for esthetics and durability."*

