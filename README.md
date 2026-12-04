# Project 1 · Vela — OTIF mùa cao điểm (Mốc 1 · EDA)

```
Project1_Vela/
├── De_bai_Project1_Vela.pdf      đề bài
├── data/Vela_P1_Dataset.xlsx     dữ liệu gốc (data/cache/*.pkl: bản đọc nhanh, tự tạo lại nếu xóa)
├── EDA_Vela_OTIF.ipynb           notebook EDA (đã chạy, có output)
├── EDA_KhamPha_Vela.pdf / .docx / .html   báo cáo khám phá dữ liệu (3 trang)
└── figures/                      biểu đồ PNG (01–06 từ notebook, 07–11 cho báo cáo khám phá)
```

Phạm vi phân tích: **đơn đặt 01/2017–08/2018** (99.092 / 99.441 đơn). Bỏ 2016 vì quá ít đơn và thiếu tháng 11/2016, bỏ 09–10/2018 vì chỉ còn 20 đơn.
Mọi số dưới đây lấy từ output của notebook.

## Khớp dữ liệu
- `QC_Summary`: **30/30 kiểm định khớp**.
- Khóa không trùng, không có khóa ngoại mồ côi, mọi ngày nằm trong `dim_date`.
- Vấn đề dữ liệu cần ghi trong báo cáo:
  - 1.358 đơn có mốc bàn giao trước mốc duyệt. Trong đó 680 đơn khác ngày lịch, nên chặng 2 ra số âm.
  - 23 đơn có mốc giao trước mốc bàn giao.
  - 161 đơn có mốc bàn giao trước cả lúc đặt hàng.
  - Thiếu mốc ở đơn đã giao: 8 đơn thiếu `delivered_ts`, 14 đơn thiếu `approved_ts`.
  - 6 đơn đã hủy (`canceled`) nhưng vẫn có `delivered_ts`.

## Bốn chỉ tiêu, toàn kỳ
| Chỉ tiêu | Giá trị |
|---|---|
| OTIF | **92,1%**, thiếu 2,9 điểm % so với chuẩn 95%; chỉ 7/20 tháng đạt chuẩn |
| On-Time Delivery | 93,2% |
| In-Full | 98,8% |
| Cycle time | trung vị 10 ngày, trung bình 12,5 ngày; sàn cam kết trung vị 24 ngày |

## Nhận định chính (theo cây vấn đề)
1. **OTIF trượt vì giao trễ, ít khi vì thiếu hàng.** Trong các đơn không đạt OTIF, 84% chỉ trễ, 15% chỉ thiếu hàng, 0,5% vừa trễ vừa thiếu.
2. **Lời hứa bị phá vào mùa cao điểm.**
   - 11/2017 (Black Friday): OTIF 85,7%, thấp hơn 9,3 điểm % so với trung bình 06–10/2017, trong khi số đơn tăng lên 7.544.
   - 02–03/2018 còn tệ hơn: OTIF 85,0% và 80,3%.
3. **Vận chuyển là khâu chậm nhất.**
   - Chặng vận chuyển chiếm 74% thời gian xử lý đơn, kho chiếm 21%, duyệt thanh toán 4%.
   - Đơn trễ tốn thêm 19,9 ngày ở chặng vận chuyển, nhưng chỉ thêm 2,9 ngày ở kho.
4. **Kho bàn giao trễ kéo theo giao trễ.** Khi kho bàn giao trễ, 21,1% đơn bị giao trễ; khi bàn giao đúng hạn, tỷ lệ này chỉ 5,4%. Handover SLA toàn kỳ đạt 91,1%.
5. **Đông Bắc kém nhất, kể cả khi so cùng hãng.**
   - OTIF vùng Đông Bắc 86,4%, vùng Nam 92,8%.
   - Ở Đông Bắc, mọi hãng chỉ đạt 85–90%.
   - Bang tệ nhất (n ≥ 100): AL 77,8%, MA 81,1%. Riêng bang RJ có 12.377 đơn mà OTIF chỉ 86,8%.
6. **Đơn nhiều kho không trễ hơn, nhưng hay thiếu hàng hơn.** In-Full 92,6% so với 98,8% của đơn một kho.
7. **Phần mở rộng – đánh giá của khách:** đơn đúng hạn được 4,29 điểm, đơn trễ chỉ 2,27 điểm.

## Việc tiếp theo trong Power BI
Xem mục 10 của notebook: nối quan hệ, cột chặng tính theo **ngày lịch**, mẫu số riêng cho từng chỉ tiêu, dùng `USERELATIONSHIP` khi xem theo ngày giao.
Khi dựng xong, đối chiếu số liệu trên Power BI với bảng tháng ở mục 6 của notebook.
