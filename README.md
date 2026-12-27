# VocabFlow v2 – Website học 20 từ vựng

## Nội dung
- Giữ nguyên 20 từ tiếng Anh trong đề thi đính kèm.
- Có nghĩa tiếng Việt, tiếng Trung giản thể, tiếng Trung phồn thể và Pinyin.
- Có IPA, ví dụ Anh–Việt và nút đọc phát âm (Web Speech API).
- Có học từng từ, luyện gõ, trắc nghiệm, bài kiểm tra 20 câu.
- Có phản hồi đúng/sai, đáp án đúng, danh sách từ cần ôn, thống kê và lịch sử.
- Lưu tiến độ bằng LocalStorage; giao diện sáng/tối và responsive.

## Chạy website
Mở `index.html` bằng Chrome, Edge hoặc Safari. Không cần cài package.

## Đưa vào OpenCode
Giải nén ZIP, mở thư mục `english_vocabulary_website_v2` trong OpenCode. Nếu dự án hiện tại đã có framework, hãy yêu cầu OpenCode chuyển các chức năng/dữ liệu vào framework đó, không thay thế stack hoặc xóa tính năng cũ.

## Deploy Vercel
Với bản HTML tĩnh: đưa thư mục lên GitHub, import repository trong Vercel, chọn Framework Preset `Other`, Build Command để trống và Output Directory là `.` rồi Deploy.

## Lưu ý
- LocalStorage chỉ lưu trên trình duyệt/thiết bị hiện tại, không đồng bộ giữa các thiết bị.
- Giọng đọc tùy trình duyệt và hệ điều hành.
- Tài liệu đề thi đính kèm chỉ cung cấp nghĩa tiếng Việt; bản dịch giản thể/phồn thể và Pinyin được bổ sung riêng để phục vụ học tập.
- Bản ZIP là website HTML độc lập, chưa được kiểm thử trong môi trường dự án/framework riêng của bạn.
