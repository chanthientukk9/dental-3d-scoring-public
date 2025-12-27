# Occlusal Reduction Scoring Report

**Generated:** 12/27/2025, 10:35:16 AM
**Reference Model:** preop.stl
**Models Analyzed:** 10

---

## 📚 Giải thích các khái niệm

Để dễ hiểu báo cáo này, dưới đây là giải thích các thuật ngữ chính:

### **Mặt nhai (Occlusal Surface)**
Mặt nhai là bề mặt của chiếc răng dùng để nhai (phần trên cùng của răng). Báo cáo này đo lường mức độ mài của mặt nhai khi chuẩn bị để trồng sứ nhân tạo.

### **Vertices (Đỉnh)**
Mỗi mô hình 3D được tạo thành từ hàng triệu điểm nhỏ gọi là vertices. Báo cáo phân tích các điểm này trên mặt nhai để đánh giá chất lượng quá trình mài.

### **REDUCTION METRICS - Chỉ số giảm chiều cao**
Đây là những số liệu đo lường mức độ giảm chiều cao của mặt nhai:

- **Average Reduction (Giảm trung bình):** Trung bình cộng mức giảm ở tất cả các điểm. Giá trị lý tưởng là **1.0 - 1.5 mm**.
  - < 0.6 mm: Mài quá ít
  - 0.6 - 1.0 mm: Mài hơi ít
  - 1.0 - 1.5 mm: Tốt (lý tưởng)
  - 1.5 - 2.0 mm: Mài hơi nhiều
  - > 2.0 mm: Mài quá nhiều

- **Std Deviation (Độ lệch chuẩn):** Đo lường độ đồng đều của quá trình mài. Giá trị càng thấp = mài càng đều.
  - Thấp (< 0.3 mm): Quá trình mài rất đều
  - Vừa (0.3 - 0.4 mm): Quá trình mài tương đối đều
  - Cao (> 0.4 mm): Quá trình mài không đều

- **Min/Max Reduction:** Giá trị mài nhỏ nhất và lớn nhất tìm thấy trong quá trình mài.

- **Percentiles (P10, P50, P90):** Chia dữ liệu thành 100 phần bằng nhau:
  - **P10 (Tứ phân vị thấp):** 10% số điểm có giá trị giảm thấp hơn giá trị này
  - **P50 (Median/Trung vị):** Điểm giữa - 50% số điểm dưới, 50% số điểm trên
  - **P90 (Tứ phân vị cao):** 90% số điểm có giá trị giảm thấp hơn giá trị này

### **DISTRIBUTION - Phân bố**
Cho biết bao nhiêu phần trăm của mặt nhai rơi vào từng danh mục:

- **Under-reduced (< 1.5mm):** Diện tích mài chưa đủ - cần mài thêm
- **Ideal Range (1.5 - 2.0mm):** Diện tích mài ở mức lý tưởng - tốt nhất
- **Over-reduced (> 2.0mm):** Diện tích mài quá nhiều - có thể xâm phạm tủy hoặc làm yếu chân răng

Ví dụ: "Under-reduced 98.4%" có nghĩa 98.4% mặt nhai chưa đủ mài.

### **SCORING - Chấm điểm**
Đánh giá chất lượng tổng thể dựa trên Average Reduction:

**Thang điểm:**
- **1.0/1 - Tốt (Good):** Average Reduction từ 1.0 - 1.5mm ✅
  - Quá trình mài hoàn hảo, sẵn sàng trồng sứ
  
- **0.5/1 - Chấp nhận (Acceptable):** Average Reduction từ 0.6 - 1.0mm hoặc 1.5 - 2.0mm ⚠️
  - Có thể chấp nhận nhưng cần chú ý
  - 0.6 - 1.0mm: Mài hơi ít, cần mài thêm
  - 1.5 - 2.0mm: Mài hơi nhiều, cần cẩn thận bảo tồn mô
  
- **0.0/1 - Không đạt (Fail):** Average Reduction < 0.6mm hoặc > 2.0mm ❌
  - Không đạt yêu cầu, cần làm lại

**Grade (Xếp loại):**
- **Tốt:** Score = 1.0
- **Chấp nhận:** Score = 0.5
- **Không đạt:** Score = 0.0

### **Feedback - Nhận xét**
Mô tả chi tiết về tình trạng quá trình mài và khuyến nghị cải thiện.

### **Các chỉ số khác**
- **Processing Time:** Thời gian xử lý phân tích (tính bằng mili giây)
- **Alignment Error:** Sai số khi căn chỉnh hai mô hình (giá trị nhỏ = tốt)
- **Total Occlusal Vertices:** Tổng số đỉnh được phân tích trên mặt nhai

---

## Summary Table

| Model ID | Average (mm) | Std Dev | Min   | Max   | Score  | Grade     | Feedback                                                |
| -------- | ------------ | ------- | ----- | ----- | ------ | --------- | ------------------------------------------------------- |
| 139      | 0.623        | 0.374   | 0.000 | 1.785 | 0.50/1 | Chấp nhận | Mài hơi ít (0.6 - 1.0mm). Cần mài thêm một chút.        |
| 148      | 1.440        | 0.261   | 0.910 | 2.254 | 1.00/1 | Tốt       | Độ mài mặt nhai đạt chuẩn (1.0 - 1.5mm).                |
| 149      | 1.580        | 0.325   | 0.964 | 2.990 | 0.50/1 | Chấp nhận | Mài hơi nhiều (1.5 - 2.0mm). Cần chú ý bảo tồn mô răng. |
| 242      | 1.239        | 0.255   | 0.696 | 1.963 | 1.00/1 | Tốt       | Độ mài mặt nhai đạt chuẩn (1.0 - 1.5mm).                |
| 251      | 1.290        | 0.248   | 0.761 | 2.083 | 1.00/1 | Tốt       | Độ mài mặt nhai đạt chuẩn (1.0 - 1.5mm).                |
| 255      | 0.886        | 0.359   | 0.275 | 2.992 | 0.50/1 | Chấp nhận | Mài hơi ít (0.6 - 1.0mm). Cần mài thêm một chút.        |
| 265      | 0.986        | 0.218   | 0.532 | 1.870 | 0.50/1 | Chấp nhận | Mài hơi ít (0.6 - 1.0mm). Cần mài thêm một chút.        |
| 330      | 1.291        | 0.346   | 0.560 | 2.324 | 1.00/1 | Tốt       | Độ mài mặt nhai đạt chuẩn (1.0 - 1.5mm).                |
| 416      | 1.239        | 0.362   | 0.536 | 2.276 | 1.00/1 | Tốt       | Độ mài mặt nhai đạt chuẩn (1.0 - 1.5mm).                |
| 500      | 1.371        | 0.245   | 0.895 | 2.345 | 1.00/1 | Tốt       | Độ mài mặt nhai đạt chuẩn (1.0 - 1.5mm).                |

---

## Detailed Results by Model

### Model 139

#### REDUCTION METRICS

- **Average Reduction:** 0.623 mm
- **Std Deviation:** 0.374 mm
- **Min Reduction:** 0.000 mm
- **Max Reduction:** 1.785 mm
- **P10 (Low Percentile):** 0.159 mm
- **P50 (Median):** 0.579 mm
- **P90 (High Percentile):** 1.169 mm

#### DISTRIBUTION

- **Under-reduced (<1.5mm):** 20,680 vertices (98.4%)
- **Ideal Range (1.5-2mm):** 330 vertices (1.6%)
- **Over-reduced (>2mm):** 0 vertices (0.0%)
- **Total Occlusal Vertices:** 21,010

#### SCORING

- **Score:** 0.50/1
- **Grade:** Chấp nhận
- **Feedback:** Mài hơi ít (0.6 - 1.0mm). Cần mài thêm một chút.
- **Processing Time:** 1486ms
- **Alignment Error:** 0.182010

---

### Model 148

#### REDUCTION METRICS

- **Average Reduction:** 1.440 mm
- **Std Deviation:** 0.261 mm
- **Min Reduction:** 0.910 mm
- **Max Reduction:** 2.254 mm
- **P10 (Low Percentile):** 1.106 mm
- **P50 (Median):** 1.426 mm
- **P90 (High Percentile):** 1.805 mm

#### DISTRIBUTION

- **Under-reduced (<1.5mm):** 13,732 vertices (59.4%)
- **Ideal Range (1.5-2mm):** 9,094 vertices (39.3%)
- **Over-reduced (>2mm):** 296 vertices (1.3%)
- **Total Occlusal Vertices:** 23,122

#### SCORING

- **Score:** 1.00/1
- **Grade:** Tốt
- **Feedback:** Độ mài mặt nhai đạt chuẩn (1.0 - 1.5mm).
- **Processing Time:** 1109ms
- **Alignment Error:** 0.071279

---

### Model 149

#### REDUCTION METRICS

- **Average Reduction:** 1.580 mm
- **Std Deviation:** 0.325 mm
- **Min Reduction:** 0.964 mm
- **Max Reduction:** 2.990 mm
- **P10 (Low Percentile):** 1.249 mm
- **P50 (Median):** 1.533 mm
- **P90 (High Percentile):** 1.961 mm

#### DISTRIBUTION

- **Under-reduced (<1.5mm):** 11,282 vertices (45.6%)
- **Ideal Range (1.5-2mm):** 11,197 vertices (45.3%)
- **Over-reduced (>2mm):** 2,249 vertices (9.1%)
- **Total Occlusal Vertices:** 24,728

#### SCORING

- **Score:** 0.50/1
- **Grade:** Chấp nhận
- **Feedback:** Mài hơi nhiều (1.5 - 2.0mm). Cần chú ý bảo tồn mô răng.
- **Processing Time:** 1009ms
- **Alignment Error:** 0.168661

---

### Model 242

#### REDUCTION METRICS

- **Average Reduction:** 1.239 mm
- **Std Deviation:** 0.255 mm
- **Min Reduction:** 0.696 mm
- **Max Reduction:** 1.963 mm
- **P10 (Low Percentile):** 0.876 mm
- **P50 (Median):** 1.245 mm
- **P90 (High Percentile):** 1.568 mm

#### DISTRIBUTION

- **Under-reduced (<1.5mm):** 17,802 vertices (83.3%)
- **Ideal Range (1.5-2mm):** 3,575 vertices (16.7%)
- **Over-reduced (>2mm):** 0 vertices (0.0%)
- **Total Occlusal Vertices:** 21,377

#### SCORING

- **Score:** 1.00/1
- **Grade:** Tốt
- **Feedback:** Độ mài mặt nhai đạt chuẩn (1.0 - 1.5mm).
- **Processing Time:** 1155ms
- **Alignment Error:** 0.183523

---

### Model 251

#### REDUCTION METRICS

- **Average Reduction:** 1.290 mm
- **Std Deviation:** 0.248 mm
- **Min Reduction:** 0.761 mm
- **Max Reduction:** 2.083 mm
- **P10 (Low Percentile):** 0.992 mm
- **P50 (Median):** 1.258 mm
- **P90 (High Percentile):** 1.632 mm

#### DISTRIBUTION

- **Under-reduced (<1.5mm):** 16,327 vertices (80.5%)
- **Ideal Range (1.5-2mm):** 3,889 vertices (19.2%)
- **Over-reduced (>2mm):** 78 vertices (0.4%)
- **Total Occlusal Vertices:** 20,294

#### SCORING

- **Score:** 1.00/1
- **Grade:** Tốt
- **Feedback:** Độ mài mặt nhai đạt chuẩn (1.0 - 1.5mm).
- **Processing Time:** 1112ms
- **Alignment Error:** 0.059060

---

### Model 255

#### REDUCTION METRICS

- **Average Reduction:** 0.886 mm
- **Std Deviation:** 0.359 mm
- **Min Reduction:** 0.275 mm
- **Max Reduction:** 2.992 mm
- **P10 (Low Percentile):** 0.428 mm
- **P50 (Median):** 0.876 mm
- **P90 (High Percentile):** 1.332 mm

#### DISTRIBUTION

- **Under-reduced (<1.5mm):** 16,535 vertices (97.2%)
- **Ideal Range (1.5-2mm):** 421 vertices (2.5%)
- **Over-reduced (>2mm):** 62 vertices (0.4%)
- **Total Occlusal Vertices:** 17,018

#### SCORING

- **Score:** 0.50/1
- **Grade:** Chấp nhận
- **Feedback:** Mài hơi ít (0.6 - 1.0mm). Cần mài thêm một chút.
- **Processing Time:** 1159ms
- **Alignment Error:** 0.084485

---

### Model 265

#### REDUCTION METRICS

- **Average Reduction:** 0.986 mm
- **Std Deviation:** 0.218 mm
- **Min Reduction:** 0.532 mm
- **Max Reduction:** 1.870 mm
- **P10 (Low Percentile):** 0.746 mm
- **P50 (Median):** 0.960 mm
- **P90 (High Percentile):** 1.271 mm

#### DISTRIBUTION

- **Under-reduced (<1.5mm):** 15,681 vertices (98.3%)
- **Ideal Range (1.5-2mm):** 265 vertices (1.7%)
- **Over-reduced (>2mm):** 0 vertices (0.0%)
- **Total Occlusal Vertices:** 15,946

#### SCORING

- **Score:** 0.50/1
- **Grade:** Chấp nhận
- **Feedback:** Mài hơi ít (0.6 - 1.0mm). Cần mài thêm một chút.
- **Processing Time:** 1110ms
- **Alignment Error:** 0.098632

---

### Model 330

#### REDUCTION METRICS

- **Average Reduction:** 1.291 mm
- **Std Deviation:** 0.346 mm
- **Min Reduction:** 0.560 mm
- **Max Reduction:** 2.324 mm
- **P10 (Low Percentile):** 0.846 mm
- **P50 (Median):** 1.289 mm
- **P90 (High Percentile):** 1.747 mm

#### DISTRIBUTION

- **Under-reduced (<1.5mm):** 14,210 vertices (71.0%)
- **Ideal Range (1.5-2mm):** 5,332 vertices (26.6%)
- **Over-reduced (>2mm):** 470 vertices (2.3%)
- **Total Occlusal Vertices:** 20,012

#### SCORING

- **Score:** 1.00/1
- **Grade:** Tốt
- **Feedback:** Độ mài mặt nhai đạt chuẩn (1.0 - 1.5mm).
- **Processing Time:** 1134ms
- **Alignment Error:** 0.071434

---

### Model 416

#### REDUCTION METRICS

- **Average Reduction:** 1.239 mm
- **Std Deviation:** 0.362 mm
- **Min Reduction:** 0.536 mm
- **Max Reduction:** 2.276 mm
- **P10 (Low Percentile):** 0.752 mm
- **P50 (Median):** 1.226 mm
- **P90 (High Percentile):** 1.721 mm

#### DISTRIBUTION

- **Under-reduced (<1.5mm):** 15,053 vertices (72.1%)
- **Ideal Range (1.5-2mm):** 5,605 vertices (26.9%)
- **Over-reduced (>2mm):** 206 vertices (1.0%)
- **Total Occlusal Vertices:** 20,864

#### SCORING

- **Score:** 1.00/1
- **Grade:** Tốt
- **Feedback:** Độ mài mặt nhai đạt chuẩn (1.0 - 1.5mm).
- **Processing Time:** 1102ms
- **Alignment Error:** 0.092179

---

### Model 500

#### REDUCTION METRICS

- **Average Reduction:** 1.371 mm
- **Std Deviation:** 0.245 mm
- **Min Reduction:** 0.895 mm
- **Max Reduction:** 2.345 mm
- **P10 (Low Percentile):** 1.081 mm
- **P50 (Median):** 1.343 mm
- **P90 (High Percentile):** 1.694 mm

#### DISTRIBUTION

- **Under-reduced (<1.5mm):** 15,904 vertices (71.7%)
- **Ideal Range (1.5-2mm):** 5,937 vertices (26.7%)
- **Over-reduced (>2mm):** 355 vertices (1.6%)
- **Total Occlusal Vertices:** 22,196

#### SCORING

- **Score:** 1.00/1
- **Grade:** Tốt
- **Feedback:** Độ mài mặt nhai đạt chuẩn (1.0 - 1.5mm).
- **Processing Time:** 1130ms
- **Alignment Error:** 0.093701

---

## Statistics Summary

- **Average of All Averages:** 1.195 mm
- **Best Model:** 148 (Score: 1.00/1, Grade: Tốt)
- **Worst Model:** 139 (Score: 0.50/1, Grade: Chấp nhận)
- **Pass Rate (Score >= 0.5):** 100.0%
