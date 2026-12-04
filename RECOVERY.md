# Sao lưu và khôi phục
## Làm ngay
1. Nhắn bot `Sao lưu dữ liệu`, tải JSON về và giữ riêng tư. Code backup chỉ lấy tasks, reminders, messages, settings, agent_memory, agent_options, pro_options, pro_tasks, habit_options, habit_events, api_usage. Không gồm daily_checkins, agent_alerts, v9_task_audit, v92_pending, price_alerts10; bảng lỗi có thể là null.
2. Export toàn bộ D1 từ Cloudflare (hoặc Wrangler đã đăng nhập đúng account): `npx wrangler d1 export my-life-db --remote --output=backup.sql`. Kiểm tra file và schema, lưu mã hóa; không chạy import vào production để thử.
3. Lưu secrets trong password manager, không trong ZIP. Nếu token từng lộ, rotate rồi đăng ký lại webhook. Không chia sẻ screenshot chứa secret.
4. Lưu ZIP này và bản backup D1 ở hai nơi. Sau mỗi deploy lưu code mới, ngày, changelog, backup trước migration.

## Phục hồi nếu mất Worker
Tạo Worker mới hoặc dùng Worker hiện có; gắn D1 production đúng binding DB; nếu mất DB thì tạo DB mới và import bản SQL đã kiểm tra vào DB mới trước. Cấu hình secrets; deploy code/worker.mjs (hoặc copy worker.txt vào editor). Cài Cron mỗi phút và Save. Đăng ký webhook bằng Telegram Bot API setWebhook với URL Worker và secret_token tương ứng WEBHOOK_SECRET; thực hiện riêng tư, không dán token vào chat. Kiểm tra getWebhookInfo. Cập nhật BotFather Menu Button /app nếu URL đổi. Không tạo DB trắng thay thế DB đang dùng. Schema tham chiếu chỉ dành cho DB mới khi không có export; không phục hồi được dữ liệu cũ.

## Kiểm thử sau deploy
- GET root báo Database connected; nhắn bot danh sách việc.
- Tạo task test, xem ở Mini App, xóa đúng ID qua xác nhận, undo rồi dọn task test.
- Tạo nhắc sau 2 phút; chờ Cron tự gửi, không chỉ trigger thủ công.
- /checkin kiểm tra giờ và enabled; /morning /evening xem nội dung.
- Voice hỏi tin AI, voice tạo lịch nhắc; kiểm tra DB bằng /reminders; thử voice xác nhận phải bị chặn.
- Web có nguồn, ảnh/PDF không tự tạo task, giá vàng/USD đúng đơn vị.
- Xem Observability lỗi scheduled/POST; kiểm tra usage và hóa đơn thật.
Rollback: lưu backup trước; chọn bản cũ tương thích schema, không xóa bảng mới; test lại. Không coi node --check là test tích hợp.
## V11.9 recovery
Use current source under `code/`. Preserve existing D1 data and secret bindings; export D1 before migration. V11 series snapshots are under `versions/`. V10.2 rollback source is under `old-versions/`. Do not assume a source rollback reverses database migrations. Verify Telegram webhook, cron, task rename, priorities and follow-ups after deployment.
