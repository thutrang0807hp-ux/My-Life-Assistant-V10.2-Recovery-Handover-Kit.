# Kiến trúc và cấu hình
## Hạ tầng hiện tại (theo trao đổi triển khai)
- Telegram bot: @quagia223bot; chat private, một user được phép.
- Cloudflare Worker: little-cake-1b80; https://little-cake-1b80.thutrang0807-hp.workers.dev
- D1: my-life-db, binding `DB` ở production.
- Cron: `* * * * *` (mỗi phút); phải Save trong Settings > Trigger Events.
- Secrets: `ALLOWED_USER_ID`, `OPENAI_API_KEY`, `TELEGRAM_BOT_TOKEN`, `WEBHOOK_SECRET`. Không lưu giá trị trong tài liệu.
- BotFather Menu Button: My Life, URL Worker + `/app`.
- Múi giờ Asia/Ho_Chi_Minh; một số logic dùng UTC+7 cố định.

## Luồng code (đối chiếu V10.2)
`fetch`: GET /app trả HTML nhúng, /app/api xử lý Mini App; POST kiểm tra header X-Telegram-Bot-Api-Secret-Token, chat private và user ID. Callback p7: và s101: đi vào proCallback/callback101. Text vào handleMessage, ảnh/PDF/voice vào agentMedia; chạy qua ctx.waitUntil. GET thông thường báo Database connected/missing.
`handleMessage`: nhóm menu → friendlyCommand → safeSchema → command10 → guard92 → safeCommand → habitCommand → proCommand → agentCommand → dailyCommand → naturalIntent → switch lệnh hoặc agentChat.
`scheduled`: Promise.allSettled chạy checkReminders, checkDaily, checkProactive, checkHabits, checkPrice10; log lỗi từng job.
Mini App: appUser xác minh HMAC initData Telegram, tuổi auth_date và user ID; appApi đọc/ghi D1. Không bỏ xác thực để sửa lỗi trắng màn hình. HTML nằm trong APP_HTML.
AI: MODEL trong code là gpt-6-luna; voice dùng gpt-4o-mini-transcribe. Đây là giá trị code, không phải xác nhận khả dụng hoặc giá API hiện tại. Responses API cho chat/tool calls và web; audio/transcriptions cho voice. Ảnh/PDF được gửi đến API, không cho agent ghi dữ liệu từ attachment. Dữ liệu chat và memory lưu D1.
Nguồn ngoài: Telegram Bot API, OpenAI API, Open-Meteo, VnExpress RSS, vang.today, Vietcombank XML. Xem getWeather/getNews/getGold/getUSD/getMarket để biết endpoint và mapping chính xác.

## D1
Bảng nền: tasks, reminders, messages, settings, api_usage. Các bảng mở rộng được tạo lười trong code: daily_checkins, agent_memory, agent_alerts, agent_options, pro_options, pro_tasks, habit_options, habit_events, v9_task_audit, v92_pending, price_alerts10. Audit trigger ghi xóa và đổi status/deadline. Xem schema.sql; khi phục hồi ưu tiên schema export thật từ D1.