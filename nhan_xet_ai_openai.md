# Phân Tích Kết Quả Kiểm Tra Mối Hàn

## 1) Chẩn đoán nhanh
Khuyết tật trội là nứt (creck) với diện tích 322065 px, chiếm 97.8% tổng diện tích khuyết tật. Điểm nổi bật là tỷ lệ khuyết tật cao (62.49%).

## 2) Phân hạng chất lượng tổng thể
**Kém (≥ 2.00%)**: Tỷ lệ khuyết tật là 62.49%, vượt xa ngưỡng kém, cho thấy mối hàn có nhiều khuyết tật nghiêm trọng.

## 3) Bảng tóm tắt theo lớp

| Lớp       | #box | Tổng diện tích (px) | Mean_conf (0–1) | Ghi chú       |
|-----------|------|---------------------|------------------|---------------|
| creck     | 1    | 322065              | 0.9565           |               |
| LOP       | 3    | 4168                | 0.3935           | **LOW-CONF**  |
| porosity  | 4    | 3005                | 0.5261           |               |

## 4) Xếp hạng rủi ro theo lớp (Top-3)
1. **Creck**: 322065 px × 1.00 = 322065 (rủi ro cao nhất do diện tích lớn).
2. **LOP**: 4168 px × 0.95 = 3956.6 (rủi ro trung bình, nhưng mean_conf thấp).
3. **Porosity**: 3005 px × 0.40 = 1202 (rủi ro thấp nhất).

## 5) Nứt (creck/LOP) & mép ảnh
Nứt có thể chạy dài và không bám mép, không có dấu hiệu bỏ sót ở rìa (flags.edges.left/right = false). Không cần mở rộng ROI.

## 6) Độ tin cậy & ổn định
Mean_conf của LOP thấp (0.3935) nhưng diện tích lớn, có nguy cơ FP. Đề xuất điều chỉnh threshold và lọc diện tích tối thiểu.

## 7) Quyết định chất lượng (Gate)
**FAIL**: Tỷ lệ lỗi cao (62.49%) và có khuyết tật nứt nghiêm trọng.

## 8) Kế hoạch hành động ưu tiên (Action Plan)

| Nhiệm vụ                | Nhóm phụ trách | Mục đích                          | Cách làm ngắn                       | Hạn      |
|-------------------------|----------------|-----------------------------------|-------------------------------------|----------|
| Kiểm tra nứt (creck)   | NDT            | Đánh giá mức độ nghiêm trọng      | Mài mở rãnh + hàn vá theo WPS     | T+1d     |
| Kiểm tra LOP           | NDT            | Xác minh khuyết tật               | Kiểm tra cục bộ tại vị trí LOP     | T+3d     |

## 9) NDT bổ sung & xác minh
PT/MT cho nứt bề mặt; UT/RT nếu nghi ngờ thể tích; VT tăng cường để xác nhận/loại trừ FP/FN.

## 10) Rủi ro công nghệ/chụp ảnh
Không có dấu hiệu ánh sáng/phản xạ/noise. Đề xuất cải thiện góc chụp và khoảng cách để giảm bỏ sót.

## 11) Cải thiện thuật toán
1. Tăng mẫu tiêu cực cho nứt.
2. Cân bằng lớp giữa các loại khuyết tật.
3. Augment cho nứt mảnh/dài.
4. Xử lý sát biên để giảm bỏ sót.

## 12) KPI theo dõi cho lần chạy tới
1. Tỷ lệ LOW-CONF theo lớp.
2. Tỷ lệ mask chạm biên.
3. Recall ước tính trên crack dài.
4. FP/ảnh.