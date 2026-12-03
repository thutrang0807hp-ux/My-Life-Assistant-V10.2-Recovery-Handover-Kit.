# Xử lý sự cố
## Nhắc không đến
Đã từng xảy ra vì thêm Cron nhưng chưa Save. Kiểm tra Settings > Trigger Events sau reload; Cron mỗi phút. /reminders xem giờ và active; kiểm tra UTC so với UTC+7. Edit code > Schedule > Trigger scheduled event để chẩn đoán; gửi được thủ công chưa chứng minh Cron tự chạy. Sau Save từng có nhắc đến trễ khoảng vài phút. Xem Observability và lỗi Scheduled job failed. Không xóa DB.
## Mini App trắng màn hình
V10.1 từng bị trắng, đóng/mở lại Telegram thì hoạt động. Nguyên nhân chưa xác định. Nếu tái diễn, kiểm tra /app trong Chrome (thiếu initData ngoài Telegram là bình thường), HTTP response, console, WebView, script Telegram, /app/api và auth. Không bỏ HMAC. Có thể tối ưu render shell trước, tải tab theo nhu cầu nếu xác định đúng nút thắt.
## Xóa nhầm / xác nhận lặp
V9 thiếu natural delete; V9.1 từng xóa nhầm task khi nói “vừa tạo”; V9.2 thêm snapshot/ID và mã; bare “Xác nhận” từng tạo mã mới. V10.1 thêm nút xác nhận/hủy. Kiểm tra ID, snapshot, thời hạn, callback; không đoán task. /undo chỉ hoàn tác nếu trạng thái phù hợp; kiểm tra danh sách sau mỗi lần.
## Voice chỉ trả transcript
V10/V10.1 cố ý chỉ chép lời. V10.2 gọi handleMessage sau transcript; nếu vẫn chỉ chép lời, kiểm tra bản deploy, câu bị chặn, log và API. Không tự chạy xác nhận qua voice.
## API lỗi
Kiểm tra HTTP status, model thực sự hỗ trợ endpoint/tool, quota/billing, secrets và binding. Không log token hoặc dữ liệu nhạy cảm. Không tự đổi model hoặc giá nếu chưa xác minh.