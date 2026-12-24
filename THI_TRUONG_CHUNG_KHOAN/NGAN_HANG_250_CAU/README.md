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

## Tệp quản lý
- `DE_CUONG_PHAN_TICH.md`: đề cương chi tiết, nội dung theo chương, trang nguồn và điểm cần lưu ý.
- `DAP_AN.json`: đáp án chuẩn, kết quả và dữ liệu làm bài.
- `TIEN_DO.json`: tình trạng tiến độ và checklist chất lượng.
- `CHANGELOG.md`: nhật ký thay đổi.
- `CHUONG_2_CHO_BO_SUNG/`: vùng trống chờ tài liệu Chương 2.
- `CHUONG_1_50_CAU.md`: 50 câu Chương 1.
- `CHUONG_3_50_CAU.md`: 50 câu Chương 3.
- `CHUONG_4_50_CAU.md`: 50 câu Chương 4.
- `CHUONG_5_50_CAU.md`: 50 câu Chương 5.
- `CHUONG_6_50_CAU.md`: 50 câu Chương 6.
- `BANG_DAP_AN_250_CAU.md`: bảng tra nhanh đáp án của 250 câu.

## Tình trạng
**Đã hoàn thành 250/250 câu (Chương 1, 3, 4, 5 và 6).** Chương 6 bao quát khái niệm quyền chọn, call/put, quyền chọn kiểu Mỹ/châu Âu, ITM/ATM/OTM, lời/lỗ của bốn vị thế mua/bán call/put và ứng dụng phòng ngừa rủi ro, đầu cơ, đòn bẩy, đa dạng hóa, tạo thu nhập. **Chương 2 vẫn được chừa trống** vì chưa có PDF; không có nội dung thay thế được tự suy đoán. Khi bổ sung Chương 2, sẽ xác nhận có nâng mục tiêu lên 300 câu hay điều chỉnh phạm vi 250 câu.

Repository: [exist8506-bot/apk](https://github.com/exist8506-bot/apk)  
Thư mục dự án: [THI_TRUONG_CHUNG_KHOAN/NGAN_HANG_250_CAU](https://github.com/exist8506-bot/apk/tree/main/THI_TRUONG_CHUNG_KHOAN/NGAN_HANG_250_CAU)


## Kiểm tra chất lượng cuối
- Đã xác minh 250 câu hỏi và 250 khóa đáp án; mỗi chương có PDF (1, 3, 4, 5, 6) có đúng 50 câu và 50 đáp án.
- Đã rà soát cơ cấu độ khó của từng chương theo tỷ lệ 15/15/15/5.
- Đã rà soát tiêu đề của 250 câu: không phát hiện tiêu đề trùng khớp hoàn toàn; các cặp tương tự được giữ lại khi kiểm tra những tình huống/biến đầu vào khác nhau.
