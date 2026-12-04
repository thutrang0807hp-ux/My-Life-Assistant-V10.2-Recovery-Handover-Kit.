# Chỉ dẫn bàn giao cho AI tiếp quản
Đọc code/worker.mjs và các tài liệu trước khi đề xuất thay đổi. Code là nguồn chính cho hành vi; tài liệu mô tả mục tiêu và lịch sử. Hỏi chủ sở hữu về lỗi thực tế, phiên bản production và log nếu thiếu. Không tuyên bố đã kiểm tra/deploy nếu chưa làm. Giữ nguyên D1, binding, webhook, Cron, xác thực Mini App và dữ liệu hiện có; migration phải tương thích, có backup và rollback. Ưu tiên patch nhỏ, kiểm tra node --check và cung cấp file hoàn chỉnh dễ copy/deploy. Nêu rõ phần chưa test thực tế.

## Quyết định của chủ sở hữu
- Trợ lý cá nhân một người dùng, tiếng Việt tự nhiên; ít slash command, ít thao tác, chi phí thấp.
- Không thêm quản lý thu chi (đã có app riêng).
- Chưa kết nối Gmail/Google Calendar; chỉ thêm khi chủ sở hữu yêu cầu.
- Không tự tạo task/deadline từ ảnh/PDF, không tự đổi deadline hay lịch làm việc; hỏi lại nếu mơ hồ.
- Xóa task/đổi deadline cần xác nhận đúng đối tượng, ưu tiên nút; không suy đoán “việc ấy”. Voice tra cứu thực hiện ngay, tạo việc/nhắc nếu rõ, xác nhận thao tác nguy hiểm qua nút/text.
- Học thói quen chỉ đề xuất, không tự đổi lịch. Giữ Mini App và bot chat đồng bộ.
- Không nâng cấp vô hạn: ưu tiên ổn định, sửa lỗi thực tế.

## Điểm cần rà soát nếu nâng cấp
Backup JSON chưa đầy đủ; xác nhận không nhất thiết phủ mọi đường ghi; Cron check-in đúng phút có thể bỏ lỡ; usage chưa phản ánh đủ phí; web/model cần xác minh khả dụng; voice có thể nhận sai tên/giờ; webhook retry chưa được chứng minh idempotent toàn bộ. Không tự sửa những điểm này trong bản bàn giao.

Prompt dùng khi mở chat mới: “Đây là bộ bàn giao My Life Assistant V10.2. Đọc README, AI_HANDOVER và code hiện tại. Giữ nguyên dữ liệu và quyết định thiết kế. Lỗi/yêu cầu mới của tôi là: [mô tả]. Hãy xác định nguyên nhân, đề xuất patch nhỏ, kiểm tra cú pháp và nói rõ phần chưa kiểm thử.”
## V11.9 handover
Current source: `code/worker.mjs`. Preserve task IDs, deadlines, progress and priorities when renaming. Priority convention: red high, yellow medium, green low. Interpret natural language, clarify ambiguous task references, and confirm actual D1 writes before claiming success. Follow-up and reporting features require existing D1 and cron. Inspect actual source before changing behavior. Live tests remain outstanding.
