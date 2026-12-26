# AGENTS.md — TCQH OPS Releases (public)
## 1. Tech stack & thư viện
- Repo công bố phiên bản TCQH OPS, không phải repo phát triển source.
- Dùng JSON, Markdown, Git/GitHub Actions và GitHub CLI hiện có; không thêm dependency tùy tiện.
- Source Python/PySide6 và kiểm thử nằm ở repo private TCQH-OPS.
- Không lưu token, mật khẩu, phiên đăng nhập, dữ liệu nghiệp vụ hoặc mã nguồn ở đây.

## 2. Cấu trúc & phân nhánh
- AGENTS.md: quy tắc công bố; release/manifest.json: thông tin stable mới nhất.
- .github/workflows/publish-announcement.yml: workflow công bố stable.
- main chỉ chứa tài liệu và manifest công bố phiên bản chính thức.
- Mọi feature/<slug>, fix/<slug>, PR và preview Admin thuộc repo private.
- Không tạo preview branch/release công khai, không công bố ZIP/EXE hoặc source riêng tư.
- Giữ lịch sử tag/release cũ; không ghi đè, xóa hoặc đổi tag đang phát hành.
- Giữ stable v4.26 đến khi hoàn tất chuyển updater sang source Git đã xác minh.

## 3. Quy tắc công bố
- Không công bố dựa trên nhánh thử nghiệm, PR chưa merge hay code chưa được Admin chấp thuận.
- Chỉ cập nhật manifest public khi stable đã merge, test đạt và private release/tag đã xác minh.
- Tag và release notes stable phải khớp private; khi chuyển sang Git, notes phải có đúng một dòng `TCQH-SOURCE-COMMIT: <40 hex>` và `TCQH-SOURCE-SHA256: <64 hex>` được đối chiếu private tag và source tree.
- Manifest stable vẫn dùng tag, notes, private_release_verified; không đổi manifest cho migration/preview. Workflow công bố chỉ đọc manifest stable đã xác minh.
- private_release_verified chỉ đặt true sau khi xác minh thật; tuyệt đối không đoán.
- Admin dùng Merge Code từ phần mềm để xem PR, conflict và test; xử lý code ở repo private.
- Preview Admin được thông báo và tự áp dụng theo SHA ở kênh private, có kiểm thử và quay về Stable; không ghi vào manifest hoặc releases/latest của repo public.
- Việc áp dụng Preview hay hợp nhất PR không phải là xác nhận phát hành Stable. User/public chỉ nhận bản stable sau bước phát hành riêng.
- Nếu workflow lỗi, giữ bản stable đang có; kiểm tra nguyên nhân, không công bố thành công sai sự thật.

## 4. Lệnh chạy & kiểm tra
- Kiểm tra JSON manifest, định dạng tag, stable commit và notes khớp private.
- Chỉ tạo release public sau private stable và xác nhận của Admin.
- Xác minh workflow publish-announcement hoàn tất, releases/latest đúng tag, không có asset source.
- Không tăng tag cho sửa tài liệu; commit AGENTS.md độc lập với manifest phát hành.
- Cập nhật kết quả kiểm chứng ở STATUS.md của repo private; không thêm thông tin thử nghiệm riêng tư vào repo public.
