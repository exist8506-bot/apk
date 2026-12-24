# Ngân hàng 250 câu hỏi trắc nghiệm – Thị trường chứng khoán

Dự án xây dựng bộ câu hỏi trắc nghiệm dựa trên tài liệu môn học do người học cung cấp.

## Phạm vi đang triển khai
- 5 chương có PDF: **Chương 1, 3, 4, 5, 6**.
- Mục tiêu hiện tại: 5 chương × 50 câu = **250 câu**.
- **Chương 2 được chừa trống** để người học bổ sung tài liệu sau; chưa phân tích, chưa sinh câu hỏi, chưa tính vào 250 câu giai đoạn hiện tại.
- Khi bổ sung Chương 2, sẽ xác nhận tổng số câu là 300 hay điều chỉnh phạm vi 250 câu.

## Cơ cấu mỗi chương
- 15 câu nhận biết.
- 15 câu thông hiểu.
- 15 câu vận dụng.
- 5 câu vận dụng cao.
- Mỗi câu có 4 lựa chọn A/B/C/D, duy nhất 1 đáp án đúng, giải thích đáp án đúng và lý do các phương án còn lại sai, chủ đề và trang nguồn.

## Quy trình
1. Phân tích tài liệu nguồn trước khi viết câu hỏi.
2. Lập đề cương và ghi chú những chỗ tài liệu thiếu/lỗi/không rõ.
3. Soạn 50 câu cho từng chương; dừng sau mỗi chương và chỉ tiếp tục khi người học nhắn **TIẾP**.
4. Kiểm tra đáp án, giải thích, độ khó, trùng lặp và phân bố đáp án.
5. Cập nhật đáp án, tiến độ và lịch sử chỉnh sửa vào repository.

## Tệp quản lý
- `DE_CUONG_PHAN_TICH.md`: đề cương chi tiết, nội dung theo chương, trang nguồn và điểm cần lưu ý.
- `DAP_AN.json`: đáp án chuẩn, kết quả và dữ liệu làm bài.
- `TIEN_DO.json`: tình trạng tiến độ và checklist chất lượng.
- `CHANGELOG.md`: nhật ký thay đổi.
- `CHUONG_2_CHO_BO_SUNG/`: vùng trống chờ tài liệu Chương 2.

## Tình trạng
**Giai đoạn phân tích tài liệu đã hoàn tất; chưa tạo câu hỏi nào (0/250).** Chương 1 có mục lục liệt kê đến 1.7 nhưng nội dung PDF chỉ triển khai đến 1.4; đề cương đã ghi rõ giới hạn này. Xem `DE_CUONG_PHAN_TICH.md` trước khi bắt đầu soạn.

Repository: [exist8506-bot/apk](https://github.com/exist8506-bot/apk)  
Thư mục dự án: [THI_TRUONG_CHUNG_KHOAN/NGAN_HANG_250_CAU](https://github.com/exist8506-bot/apk/tree/main/THI_TRUONG_CHUNG_KHOAN/NGAN_HANG_250_CAU)
