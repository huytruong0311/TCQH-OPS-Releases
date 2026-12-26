# AGENTS.md — TCQH OPS Releases (public)
## 1. Tech stack & thư viện
- Repo thông báo phiên bản, không phát triển source; dùng Markdown/JSON/GitHub Actions.
- Mã Python và CI lưu ở private TCQH-OPS; không lưu token, mật khẩu, dữ liệu hay source.

## 2. Cấu trúc & phân phối
- main: AGENTS.md, release/manifest.json, .github/workflows/publish-announcement.yml.
- Không tạo/gửi ZIP/EXE mới, không clone/source/preview công khai.
- Private main là source ổn định; bản thử `live/<slug>` và thông báo Admin chỉ ở private.
- Manifest legacy v4.26 giữ nguyên đến khi bản Git đầu tiên được Admin duyệt; giữ tag/release cũ.

## 3. Công bố
- Chỉ công bố khi source đã được hợp nhất, CI đạt, Admin duyệt phát hành, private tag đã xác minh.
- Manifest Git: format=git-delta-v1, tag, notes, source_commit (40 hex),
  source_tree_sha256 (64 hex), private_release_verified=true chỉ sau xác minh.
- Tag private phải trỏ đúng commit và digest cây runtime; User tải file chênh lệch từ private qua quyền đọc.
- Không tăng tag cho tài liệu; không công bố branch/PR/bản thử; không sửa release cũ.
- Áp dụng bản thử/merge vào main không đồng nghĩa duyệt phát hành Stable.
- Nếu lỗi verification/workflow, giữ phiên bản đang công bố và báo nguyên nhân.

## 4. Kiểm tra
- Xác minh JSON, tag, commit, digest và private release trước cập nhật manifest.
- Chạy workflow công bố; đối chiếu releases/latest đúng tag, không có asset source.
- Cập nhật STATUS tại private; commit tài liệu độc lập manifest, không đổi tag.
