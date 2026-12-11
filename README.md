# 🎓 Trợ lý học tập AI

Webapp tĩnh **1 file HTML** giúp học sinh Việt Nam học với AI: giải thích bài, tạo câu hỏi trắc nghiệm, tóm tắt bài học. Mở `index.html` là chạy — không cần cài đặt, không cần máy chủ.

## Tính năng
- **Giải thích bài**: từng bước, ví dụ đời thường, ý cần nhớ, câu hỏi kiểm tra nhanh. AI hướng dẫn cách nghĩ thay vì làm hộ.
- **Tạo trắc nghiệm**: 4 lựa chọn A–D, đáp án + giải thích tách riêng ở cuối.
- **Tóm tắt**: ý chính, thuật ngữ, câu hỏi ôn tập.

## Cách dùng
1. Lấy API key miễn phí tại [tokenharbor.ai](https://tokenharbor.ai) — tầng Free không cần thẻ, dùng model có hậu tố `:free` (ví dụ `deepseek-v4.1-flash:free`). Nhớ bật **free models** trong dashboard.
2. Mở `index.html`, bấm **Cài đặt API**, dán key của bạn.
3. Chọn chức năng, nhập nội dung, bấm **Hỏi AI**.

Key chỉ lưu trong trình duyệt của bạn (localStorage) và chỉ gửi tới endpoint bạn cấu hình. Đổi được mọi endpoint tương thích OpenAI (đổi ô Endpoint + Model).

## Lưu ý
AI có thể trả lời sai. Hãy kiểm chứng với sách giáo khoa và thầy cô. Không nhập thông tin cá nhân nhạy cảm vào câu hỏi, nhất là khi dùng model miễn phí.

## Giấy phép
MIT — dùng, sửa, chia sẻ tự do. Dự án cộng đồng của [Tiện Ích Số](https://tienichso.id.vn) phục vụ giáo dục.
