# Spec: Hạn mức giờ đặt phòng theo tuần

## Vấn đề
Một số người giữ phòng quá nhiều trong tuần, khiến người khác không đặt được. Cần giới hạn số giờ mỗi người được đặt trong một tuần.

## Phạm vi
- Làm: kiểm tra tổng giờ chưa hủy trong tuần trước khi cho đặt; chặn nếu vượt hạn mức; hiện thông báo rõ số giờ đã dùng.
- Không làm: phân role admin để bypass; gợi ý giờ còn trống; áp dụng hạn mức riêng theo từng người hoặc từng phòng.

## Hành vi
1. Hạn mức là **8 giờ** mỗi người mỗi tuần. Tuần tính từ **thứ Hai đến Chủ Nhật** theo lịch làm việc.
2. Chỉ tính các lịch **chưa hủy** (`cancelled_at IS NULL`). Lịch đã hủy được trả lại giờ vào hạn mức.
3. Khi người dùng gửi yêu cầu đặt phòng, server tính tổng giờ chưa hủy của `owner` trong tuần chứa ngày đặt. Nếu tổng + giờ mới vượt 8 giờ, trả về lỗi `400`.
4. Khi đổi giờ làm lịch dài thêm, phần giờ tăng thêm cũng bị tính vào hạn mức. Nếu vượt thì chặn đổi.
5. Thông báo lỗi hiện: **"Bạn đã dùng X giờ trong tuần này, hạn mức 8 giờ"** (X làm tròn đến 0.5 giờ gần nhất).
6. Lịch đặt trước khi tính năng này có mặt vẫn được giữ nguyên; chỉ chặn các lượt **đặt mới** hoặc **đổi giờ dài thêm** từ thời điểm triển khai.

## Tiêu chí nghiệm thu
1. Nam đã có 2.5 giờ trong tuần 14–20/12. Đặt thêm lịch 5 giờ (08:00–13:00): được chấp nhận (tổng = 7.5 giờ ≤ 8).
2. Nam đặt tiếp 1 giờ nữa cùng tuần: bị chặn (tổng sẽ = 8.5 giờ > 8), thấy thông báo "Bạn đã dùng 7.5 giờ trong tuần này, hạn mức 8 giờ".
3. Nam hủy lịch 14/12 09:00–10:00 (1 giờ), sau đó đặt lại 1 giờ cùng tuần: được chấp nhận (tổng = 6.5 giờ).
4. Nam đổi lịch 15/12 từ 14:00–15:30 thành 14:00–17:00 (thêm 1.5 giờ): bị chặn nếu tổng vượt 8 giờ; thành công nếu chưa vượt.
5. Hà có 1 giờ trong tuần 14–20/12. Đặt 8 giờ liên tiếp: bị chặn (tổng = 9 giờ > 8).
6. Đặt lịch tuần 21–27/12: hạn mức tính lại từ đầu, không cộng dồn từ tuần trước.

## Câu hỏi còn mở
- Người đã vượt hạn mức từ trước khi triển khai: hiện tại chỉ chặn đặt mới, không hồi tố lịch cũ. Cần xác nhận lại với chị Linh xem có cần thông báo cho những người đó không.
