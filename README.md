# Finora – bản chạy không cần backend
Đưa toàn bộ nội dung thư mục này lên GitHub, import vào Vercel, chọn Vite và Deploy. Không cần biến môi trường. Nếu cập nhật repository cũ, xóa các biến VITE_SUPABASE_URL và VITE_SUPABASE_ANON_KEY nếu muốn dùng chế độ cục bộ.

Tài khoản cục bộ dùng PBKDF2 với salt ngẫu nhiên. Đây không phải xác thực máy chủ hay bảo mật dữ liệu tài chính: người có quyền truy cập trình duyệt có thể đọc/sửa dữ liệu. Không dùng mật khẩu thật hoặc dữ liệu nhạy cảm. Không đồng bộ thiết bị, không khôi phục qua email; xóa dữ liệu trình duyệt sẽ mất dữ liệu. Tài khoản mới trống, demo có dữ liệu mẫu. Các giới hạn nghiệp vụ của bản 0.4 vẫn còn.

Điện thoại: mở URL HTTPS bằng Safari > Chia sẻ > Thêm vào màn hình chính; Android Chrome > menu > Cài đặt ứng dụng.
