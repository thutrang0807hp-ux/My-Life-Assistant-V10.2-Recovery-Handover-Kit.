Không có dữ liệu production trong gói. Đặt bản export D1 đã mã hóa ở nơi riêng tư. schema.sql gồm bảng nền theo lịch sử triển khai và DDL trích từ code V10.2; không phải export thực tế.

## V11.9 schema note
`schema.sql` is the older V10.2 reference, not a live export. Newer tables are initialized in the current Worker source, including reports11, report_runs11, ring_alerts111, task_completion114, follow_options115 and follow115. Inspect source migrations and export production D1 before recovery. No production data is included.
