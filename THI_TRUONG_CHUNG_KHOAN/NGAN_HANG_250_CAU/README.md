# Ngân hàng 250 câu hỏi trắc nghiệm – Thị trường chứng khoán

Dự án xây dựng ngân hàng **250 câu hỏi trắc nghiệm**, dựa trên tài liệu môn học do người học cung cấp.

## Repository
- Repository: [exist8506-bot/apk](https://github.com/exist8506-bot/apk)
- Thư mục dự án: `THI_TRUONG_CHUNG_KHOAN/NGAN_HANG_250_CAU/`

## Quy mô và tiêu chuẩn
- Mục tiêu: 5 chương × 50 câu = 250 câu.
- Mỗi câu có 4 phương án A/B/C/D và duy nhất 1 đáp án đúng.
- Cơ cấu độ khó mỗi chương:
  - 15 câu nhận biết
  - 15 câu thông hiểu
  - 15 câu vận dụng
  - 5 câu vận dụng cao
- Mỗi câu cần có: mã câu, chương/chủ đề, mức độ, nội dung câu hỏi, 4 lựa chọn, đáp án, giải thích đáp án đúng, giải thích vì sao các phương án còn lại sai, và căn cứ/mục tài liệu.
- Phân bố đáp án A/B/C/D cân đối; tránh câu trùng lặp và câu đánh đố không có căn cứ.

## Quy trình
1. Đọc và phân tích toàn bộ tài liệu nguồn; lập đề cương kiến thức.
2. Chỉ sau khi hoàn tất phân tích và xác nhận phạm vi chương mới bắt đầu soạn câu hỏi.
3. Soạn từng chương 50 câu; dừng sau mỗi chương và chỉ tiếp tục khi người học nhắn **TIẾP**.
4. Rà soát đáp án, giải thích, độ khó, độ bao phủ và trùng lặp.
5. Cập nhật đáp án, tiến độ và lịch sử chỉnh sửa trong repository.

## Tình trạng phạm vi nguồn
Hiện có 5 PDF được tải lên trong cuộc trò chuyện, mang số chương 1, 3, 4, 5 và 6. **Chưa thấy tài liệu Chương 2**. Cần xác nhận người học muốn dùng đúng 5 chương 1, 3, 4, 5, 6 hay sẽ bổ sung Chương 2 trước khi chốt đề cương và sinh câu hỏi.

## Tệp quản lý
- `DE_CUONG_PHAN_TICH.md`: đề cương phân tích tài liệu.
- `DAP_AN.json`: cấu trúc lưu đáp án và kết quả làm bài.
- `TIEN_DO.json`: trạng thái công việc và kiểm tra chất lượng.
- `CHANGELOG.md`: lịch sử cập nhật.

> Lưu ý: Các PDF nguồn hiện đang được đính kèm trong cuộc trò chuyện ChatGPT; các tệp quản lý và nội dung ngân hàng câu hỏi sẽ được lưu trong repository. Chưa có câu hỏi nào được tạo ở giai đoạn khởi tạo này.
