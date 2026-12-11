# Portfolio – Phạm Thị Hồng Minh · Data Analyst

> **Toàn bộ dữ liệu trong repo là dữ liệu mô phỏng.** Tên công ty, thương hiệu, nhân sự, địa chỉ và số liệu đều là giả lập, chỉ dùng để minh hoạ phương pháp và kỹ năng.
>
> **All data in this repository is simulated.** Company, brands, people, addresses and figures are fictional and serve only to illustrate methods and skills.

**Xem trực tiếp / Live demo:** https://hongminhpham1512-ship-it.github.io/portfolio/

---

## 1. NSO Tracking Dashboard
[`nso-dashboard.html`](nso-dashboard.html)

**Bài toán:** theo dõi tiến độ mở cửa hàng mới (New Store Opening) của một chuỗi F&B: hàng trăm mặt bằng do đội tìm mặt bằng (Site Finder) nhập, đi qua nhiều bước duyệt, cần báo cáo hằng ngày cho quản lý.

**Giải pháp:**
- Gộp nhiều nguồn dữ liệu (danh sách mặt bằng, quy trình duyệt, kế hoạch, dự báo doanh thu) thành một báo cáo HTML tương tác, tự cập nhật.
- Funnel 5 tầng: Mới về → Offer BU → BU duyệt → BOM duyệt → Đã ký; so với kế hoạch lũy kế theo tuần.
- Kiểm định giả thuyết "vì sao chưa đạt plan" (số lượng, chất lượng, tắc nghẽn, đi sai vùng, cannibalisation) với ngưỡng cảnh báo.
- Hiệu suất theo Site Finder / team; danh sách nhắc việc tự động theo quy tắc nghiệp vụ.
- Kế hoạch phủ phường theo nhóm ưu tiên; tra cứu chi tiết từng mặt bằng, lọc đa chiều.

**Kết quả (dự án thực tế):** thời gian cập nhật báo cáo giảm từ 2–4 giờ (Excel thủ công) xuống dưới 1 phút xử lý; kiểm tra lỗi dữ liệu tự động.

**Problem:** track the New Store Opening pipeline of an F&B chain – hundreds of candidate sites entered by the Site Finder team, moving through several approval stages, reported to management daily.

**Solution:**
- Merged multiple sources (site list, approval workflow, plan, sales forecast) into one self-updating interactive HTML report.
- 5-stage funnel: New → Offered to BU → BU approved → BOM approved → Signed; compared with the cumulative weekly plan.
- Hypothesis checks for "why are we behind plan" (volume, quality, bottlenecks, off-target areas, cannibalisation) with alert thresholds.
- Performance by Site Finder / team; automatic follow-up reminders driven by business rules.
- Ward coverage plan by priority group; drill-down search and multi-dimensional filters.

**Impact (real project):** report update time cut from 2–4 hours (manual Excel) to under 1 minute of processing, with automated data-quality checks.

**Công cụ / Tools:** Python (pandas), HTML/CSS/JavaScript, Excel, Claude Code.

---

## 2. Delivery Hub Web Map
[`delivery-hub-map.html`](delivery-hub-map.html)

**Bài toán:** chọn vị trí hub giao hàng mới sao cho phục vụ được nhu cầu đơn mà không ăn mòn doanh thu (cannibalisation) của cửa hàng hiện hữu.

**Phương pháp:**
1. Gán mỗi đơn giao hàng cho cửa hàng thực hiện, tính khoảng cách giao.
2. Vùng phục vụ = convex hull của 50% / 80% / 100% đơn gần nhất mỗi cửa hàng.
3. Chấm điểm hub đề xuất: nằm trong vùng 50% của cửa hàng khác → *Cannibal*; nằm trong ≥ 2 vùng 80% hoặc nhu cầu thấp trong bán kính 2 km → *Cân nhắc*; còn lại → *Ưu tiên*.
4. Xuất bản đồ web tương tác để quản lý bật/tắt lớp và tra cứu.

**Problem:** choose new delivery-hub locations that capture order demand without cannibalising existing stores.

**Method:**
1. Assign each delivery order to its fulfilling store and compute delivery distance.
2. Service area = convex hull of the nearest 50% / 80% / 100% of each store's orders.
3. Score proposed hubs: inside another store's 50% zone → *Cannibal*; inside ≥ 2 80% zones or low demand within 2 km → *Review*; otherwise → *Priority*.
4. Publish an interactive web map so managers can toggle layers and look up each hub.

**Công cụ / Tools:** QGIS, Python, Leaflet (web map), Claude Code.

---

## Liên hệ / Contact
- Email: hongminh.pham1512@gmail.com
