# Ex07 – Hỏi đáp và spec cho hạn mức giờ đặt phòng

---

## 1. Hội thoại agent hỏi – bảng ghi lại

> Yêu cầu agent hỏi từng câu một về "Mỗi người một tuần chỉ được đặt một số giờ thôi."

| # | Câu hỏi agent | Khuyên | Bạn chọn | Lý do |
|---|---------------|--------|----------|-------|
| 1 | Hạn mức một tuần là bao nhiêu giờ? | 10 giờ (phổ biến cho môi trường văn phòng) | **8 giờ** | Vừa đủ 1 ngày làm việc, tránh người giữ phòng quá nhiều trong tuần |
| 2 | Tuần tính từ thứ mấy đến thứ mấy — thứ Hai đến Chủ Nhật hay Chủ Nhật đến thứ Bảy? | Thứ Hai–Chủ Nhật (khớp lịch làm việc) | **Thứ Hai–Chủ Nhật** | Đồng ý với lời khuyên |
| 3 | Lịch đã hủy có tính vào hạn mức không, hay được trả lại giờ? | Không tính (đã hủy thì trả lại) | **Không tính** | Khuyến khích hủy sớm thay vì giữ phòng bỏ trống |
| 4 | Khi đổi giờ làm lịch dài thêm, phần giờ tăng thêm có bị kiểm tra hạn mức không? | Có, kiểm tra phần dôi ra | **Có** | Không để người dùng lách bằng cách đặt ngắn rồi đổi thành dài |
| 5 | Người đã vượt hạn mức từ trước khi có tính năng này thì xử lý thế nào — chặn đặt mới hay xóa lịch cũ? | Chặn đặt mới, giữ lịch cũ nguyên vẹn | **Chưa biết, cần hỏi chị Linh** | Lịch cũ có thể là hợp lệ theo chính sách trước; không nên tự quyết định có hồi tố hay không |
| 6 | Thông báo khi bị chặn hiện gì — chỉ báo bị chặn hay cho thấy số giờ đã dùng? | Hiện số giờ đã dùng để người dùng tự điều chỉnh | **"Bạn đã dùng X giờ trong tuần này, hạn mức 8 giờ"** | Cho thấy con số cụ thể giúp người dùng quyết định hủy lịch nào để lấy lại giờ |
| 7 | Admin hoặc lễ tân có được đặt vượt hạn mức không? | Thêm role bypass nếu cần linh hoạt | **Không có ngoại lệ trong phiên bản này** | Đơn giản hóa; nếu cần thiết sẽ thêm sau khi có yêu cầu rõ ràng |

**Câu chọn khác lời khuyên hoặc "chưa biết":**
- Câu 1: chọn 8 giờ thay vì 10 giờ được khuyên.
- Câu 5: ghi "chưa biết, cần hỏi chị Linh" thay vì tự quyết.

---

## 2. Spec weekly-quota.md

Xem file: `ex07/docs/specs/weekly-quota.md`

Năm phần đã có: Vấn đề · Phạm vi · Hành vi · Tiêu chí nghiệm thu · Câu hỏi còn mở.

---

## 3. Đối chiếu spec với từng câu đã chốt

| Câu chốt | Nơi phản ánh trong spec | Lệch? |
|----------|------------------------|-------|
| Câu 1: 8 giờ/tuần | Hành vi 1: "Hạn mức là 8 giờ mỗi người mỗi tuần" | Không lệch |
| Câu 2: Thứ Hai–Chủ Nhật | Hành vi 1: "Tuần tính từ thứ Hai đến Chủ Nhật" | Không lệch |
| Câu 3: Lịch hủy không tính | Hành vi 2: "Chỉ tính các lịch chưa hủy (`cancelled_at IS NULL`)" | Không lệch |
| Câu 4: Đổi giờ dài thêm bị kiểm | Hành vi 4: "Khi đổi giờ làm lịch dài thêm, phần giờ tăng thêm cũng bị tính" | Không lệch |
| Câu 5: Chưa biết, cần hỏi | Câu hỏi còn mở: "Cần xác nhận lại với chị Linh" + Hành vi 6 ghi tạm "chỉ chặn đặt mới" | **Lệch nhẹ**: Hành vi 6 đã ghi hành vi mặc định dù câu 5 chưa chốt → cần đánh dấu là tạm thời, chờ xác nhận |
| Câu 6: Thông báo rõ số giờ | Hành vi 5: "Bạn đã dùng X giờ trong tuần này, hạn mức 8 giờ" | Không lệch |
| Câu 7: Không có ngoại lệ | Phạm vi: "Không làm: phân role admin để bypass" | Không lệch |

**Chỗ lệch cần sửa:** Hành vi 6 nên thêm ghi chú `[TẠM THỜI – chờ xác nhận chị Linh]` để không bị hiểu là đã chốt.

---

## 4. Tính tay hai tiêu chí nghiệm thu

### Dữ liệu mẫu từ db.js

Nam trong tuần 14–20/12/2026 (Thứ Hai–Chủ Nhật):

| ID | Ngày | Giờ bắt đầu | Giờ kết thúc | Thời lượng | cancelled_at |
|----|------|-------------|--------------|------------|--------------|
| 1 | 2026-12-14 | 09:00 | 10:00 | 1.0 giờ | NULL |
| 2 | 2026-12-15 | 14:00 | 15:30 | 1.5 giờ | NULL |

**Tổng giờ Nam đang có:** 1.0 + 1.5 = **2.5 giờ**

---

### Tiêu chí 1 — Đặt thêm 5 giờ (08:00–13:00 một ngày trong tuần)

- Giờ hiện tại: 2.5
- Giờ sẽ thêm: 5.0
- Tổng mới: 2.5 + 5.0 = **7.5 giờ**
- 7.5 ≤ 8 → **Được chấp nhận** ✓

Cách kiểm: Gọi `POST /api/bookings` với `owner=Nam, date=2026-12-16, startTime=08:00, endTime=13:00`. Mong đợi: `201 Created`.

---

### Tiêu chí 2 — Đặt thêm 1 giờ nữa sau khi đã có 7.5 giờ

- Giờ hiện tại: 7.5 (sau khi tiêu chí 1 thành công)
- Giờ sẽ thêm: 1.0
- Tổng mới: 7.5 + 1.0 = **8.5 giờ**
- 8.5 > 8 → **Bị chặn** ✓

Thông báo mong đợi: `"Bạn đã dùng 7.5 giờ trong tuần này, hạn mức 8 giờ"`.

Cách kiểm: Gọi `POST /api/bookings` với `owner=Nam, date=2026-12-16, startTime=14:00, endTime=15:00`. Mong đợi: `400` với `error` chứa "7.5 giờ" và "hạn mức 8 giờ".

---

**Kết luận tính tay:** Hai tiêu chí dùng được số thực từ dữ liệu mẫu, không cần thêm fixture. Ai chạy thử cũng ra cùng kết quả vì dữ liệu seed cố định trong db.js.
