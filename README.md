# JAVIS AI 2.0 – MVP
Next.js + Supabase + Gemini. Giao diện tiếng Việt. Đây là mã nguồn thử nghiệm, chưa được kiểm thử tích hợp hoặc production build do môi trường tạo mã không truy cập npm.

## 1. Supabase
Mở SQL Editor → New query, dán toàn bộ `supabase/migrations/001_init.sql`, Run một lần trên dự án mới. SQL tạo bảng, RLS, bucket riêng và hạn mức 10 yêu cầu AI/tài khoản/ngày. Trong Settings/API Keys lấy Project URL và publishable key (hoặc legacy anon key). Không dùng service_role. Trong Authentication → URL Configuration, đặt Site URL bằng URL Vercel sau khi deploy. Bật xác nhận email; SMTP mặc định có giới hạn, cần SMTP riêng trước khi mở rộng người dùng.

## 2. GitHub
Giải nén ZIP. Mở https://github.com/viethoang06-crypto/javis-ai → Add file → Upload files. Kéo các file và thư mục bên trong javis-ai (không kéo thư mục bao ngoài) vào trang upload; nếu trình duyệt bỏ qua file ẩn, tạo `.gitignore` và `.env.example` thủ công theo nội dung mẫu. Commit changes. Không upload `.env.local` hay khóa bí mật.

## 3. Vercel
Add New → Project → Import javis-ai. Framework Next.js, root là thư mục chứa package.json. Environment Variables:
- NEXT_PUBLIC_SUPABASE_URL: Project URL
- NEXT_PUBLIC_SUPABASE_ANON_KEY: publishable/anon key
- GEMINI_API_KEY: khóa Gemini bí mật
- GEMINI_MODEL: gemini-2.5-flash (đổi nếu tài khoản không hỗ trợ)
- ADMIN_USER_ID: tùy chọn, UUID tài khoản của bạn từ Supabase Authentication → Users, sau khi đăng ký.
Deploy. Nếu đổi biến môi trường, redeploy. Gói Hobby chỉ phù hợp sử dụng cá nhân phi thương mại; kiểm tra điều khoản trước khi mở cho cộng đồng hoặc kinh doanh.

## 4. Chạy local
Node 22, `npm install`, sao chép `.env.example` thành `.env.local` và điền giá trị, `npm run dev`, mở localhost:3000. `npm run build` để kiểm tra build.

## 5. Kiểm thử trước khi chia sẻ
- Đăng ký hai tài khoản A/B, xác nhận email, đăng nhập, tạo học kỳ/môn học. B không được thấy dữ liệu A, kể cả truy cập API trực tiếp.
- Tải DOCX/PPTX/TXT, mở file, hỏi AI theo môn; kiểm tra tài liệu của A không truy cập được bởi B.
- PDF cần dán văn bản thủ công, chưa OCR. Kiểm tra hạn mức 10 lượt AI/ngày; hạn mức tổng của Google vẫn áp dụng, nhiều tài khoản có thể làm cạn quota. Không bật billing nếu muốn tránh phí; thêm giới hạn toàn hệ thống và chống bot trước khi mở công khai.
- Kiểm tra flashcard, nhiệm vụ, thống kê, quyền admin. Admin hiện chỉ kiểm tra quyền, quản lý thực tế trong Supabase Dashboard.
- Gemini gửi đoạn văn bản tài liệu đến Google; thông báo người dùng và tránh tài liệu nhạy cảm, kiểm tra điều khoản xử lý dữ liệu Free tier.

## Giới hạn MVP
AI tạo đề/flashcard/chấm bài/lịch ở dạng văn bản; người dùng lưu thủ công vào các mục tương ứng. Chưa có chấm điểm tự động theo cấu trúc, lịch thông minh, spaced repetition, OCR, Google OAuth, tìm kiếm vector hoặc trích dẫn theo trang. PDF lưu file nhưng cần dán text; DOCX/PPTX trích text cơ bản. Tối đa 10 MB/file, 60k ký tự lưu, 45k ký tự gửi AI. Xóa học kỳ/môn học có thể để lại file trong Storage cần dọn thủ công. Chưa kiểm thử trên tài khoản thật; không coi là production-ready.
