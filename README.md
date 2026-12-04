# My Life Assistant — V10.2
Bàn giao ngày 03/12/2026. Bot cá nhân tiếng Việt, một người dùng. Chủ sở hữu đã báo deploy V10.2; chưa xác nhận test voice end-to-end sau deploy. Code lưu ở đây là bản phát hành, không phải bản tải trực tiếp từ production.

## Bắt đầu
- `code/worker.mjs` và `worker.txt`: cùng nội dung, bản đang dùng theo xác nhận của chủ sở hữu.
- `SYSTEM_ARCHITECTURE.md`: cấu hình, luồng xử lý, database.
- `FEATURES.md`: chức năng, lệnh, giới hạn.
- `RECOVERY.md`: sao lưu, khôi phục, kiểm thử.
- `TROUBLESHOOTING.md`: lỗi đã gặp và cách chẩn đoán.
- `CHANGELOG.md`: lịch sử nâng cấp theo cuộc trao đổi.
- `AI_HANDOVER.md`: yêu cầu dành cho AI tiếp quản.
- `database/schema.sql`: schema tham chiếu; không chứa dữ liệu thật.
- `old-versions/`: code cũ để đối chiếu/rollback, không mặc định deploy.

Không cần lưu cả cuộc chat. Lưu ZIP này ở ít nhất hai nơi, cùng bản export D1 riêng. Không đưa token, key hoặc dữ liệu cá nhân lên repo công khai. Không có bản sao database production trong ZIP này.
## Current recovery source: V11.9
Use `code/worker.mjs` or `code/worker.txt`. V11–V11.9 snapshots are in `versions/`; V10.2 remains in `old-versions/`. Repository readback verified against retrieved source text. Production deployment and D1 behavior not independently tested.
