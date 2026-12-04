# 🚀 Auto Facebook Post & Cookie Manager

Ứng dụng tự động hóa trên nền tảng **Playwright Chromium** giúp quản lý phiên đăng nhập bằng **Facebook Cookies** và tự động đăng bài hàng loạt lên các **Hội nhóm (Facebook Groups)** kèm hình ảnh hoặc video, hỗ trợ cấu hình kép qua `config/config.json` hoặc **Web Dashboard** trực quan.
<img src="https://raw.githubusercontent.com/genyhomes/vnifbauto/refs/heads/main/Screenshot%202026-12-04%20111236.jpg">

**Download tại:**  https://forumviet.com/threads/phan-mem-auto-facebook-post-vao-cac-group-su-dung-cookie-mien-phi.9186/

## ✨ Tính năng chính

- **Quản lý Facebook Cookies:** Trích xuất Cookie sau khi đăng nhập thủ công (`Get Cookie`), nhập Cookie thủ công (JSON / chuỗi `c_user=...; xs=...;`), nạp Cookie vào phiên Chromium riêng biệt và kiểm tra trạng thái **LIVE / DIE / CHECKPOINT**.
- **Tài khoản đăng bài đa dạng (Cá nhân & Facebook Pages):** Quét danh sách Fanpage đang quản lý (`npm run scan-pages` hoặc nút **Tải danh sách Pages** trên Web UI), tự động chuyển đổi sang tư cách Page để đăng bài (hỗ trợ **Luân phiên các Page** qua từng nhóm hoặc **Mỗi Page đăng tất cả nhóm**).
- **Quét & Chọn Hội nhóm:** Tự động quét danh sách nhóm đã tham gia (`/groups/joins/`) của Trang cá nhân hoặc của Page đã chọn, lưu ra `config/groups.json`, tích chọn trực quan trên Web UI hoặc nhập thủ công URL/ID nhóm.
- **Tự động đăng bài, Dán nhanh (Paste) & Spintax:** Mặc định **dán trực tiếp nội dung (Paste)** vào khung soạn thảo để đăng siêu nhanh (vẫn giữ tùy chọn gõ từng ký tự nếu cần), hỗ trợ **Spintax** lồng nhau `{Xin chào {mọi người|các bạn}|Chào cả nhà|Hello}`, tải nhiều **Hình ảnh** (`.jpg`, `.png`, `.webp`) hoặc **Video** (`.mp4`, `.mov`), và tự động nhận diện trạng thái `PUBLISHED` / `PENDING_APPROVAL`.
- **Anti-Detect & Giả lập hành vi:** Gõ phím từng ký tự tự nhiên, cuộn trang trước khi tương tác, giãn cách ngẫu nhiên `min - max` giây giữa các bài, hỗ trợ gắn **Proxy** riêng (`http://user:pass@ip:port` hoặc `ip:port:user:pass`) và tùy chỉnh `User-Agent`.
- **Triển khai nhanh trên Windows:** Đi kèm các file `.bat` (`install.bat`, `start-ui.bat`, `run.bat`) để cài đặt thư viện và chạy trên mọi máy tính Windows chỉ bằng 1 cú click.

## ⚡ Cài đặt & Chạy nhanh trên Windows (`.bat`)

1. Cài đặt **Node.js v18+** (tải tại https://nodejs.org/).
2. Nhấp đúp **`install.bat`** để tự động cài đặt `npm install` và trình duyệt **Playwright Chromium**.
3. Nhấp đúp **`start-ui.bat`** để khởi chạy **Web Dashboard** tại `http://localhost:3003` (trình duyệt sẽ tự động mở), hoặc nhấp đúp **`run.bat`** để mở menu đầy đủ các tính năng CLI & Web UI.

## 🛠️ Các lệnh CLI

| Lệnh | Chức năng |
| :--- | :--- |
| `npm run ui` | Khởi chạy Web Dashboard tại `http://localhost:3003` (có thể đổi cổng bằng biến môi trường `PORT`). |
| `npm run get-cookie` | Mở Chromium để đăng nhập Facebook thủ công và tự động lưu Cookie vào `config/cookies.json`. |
| `npm run check-cookie` | Kiểm tra trạng thái sống/chết (`LIVE` / `DIE` / `CHECKPOINT`) của Cookie đã lưu. |
| `npm run scan-pages` | Quét danh sách các Facebook Pages đang quản lý và lưu vào `config/pages.json`. |
| `npm run scan-groups` | Quét danh sách các nhóm đã tham gia và lưu vào `config/groups.json`. |
| `npm run start` | Chạy chiến dịch tự động đăng bài theo thông số trong `config/config.json`. |
| `npm test` | Chạy bộ kiểm thử tự động các module cốt lõi. |

## ⚠️ Lưu ý bảo mật & Anti-Checkpoint

- **Không chia sẻ `config/cookies.json`:** File này đã được thêm vào `.gitignore`.
- **Giãn cách đăng bài:** Nên giữ `delayBetweenPostsSeconds` từ **45 - 120 giây** và luôn dùng **Spintax** để tránh trùng lặp nội dung.
