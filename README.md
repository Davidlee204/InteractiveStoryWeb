# InteractiveStoryWeb - Nền Tảng Kể Chuyện Tương Tác

## 📖 Mô Tả Dự Án

**InteractiveStoryWeb** là một nền tảng web hiện đại cho phép người dùng tạo, xuất bản và đọc các câu chuyện tương tác (interactive fiction) với cơ chế chọn lựa (branching narratives). Nền tảng kết hợp giữa mô hình cộng đồng xã hội (như Wattpad) và hệ thống câu chuyện có lựa chọn (như "Choose Your Own Adventure").

Người dùng có thể:
- 📝 Tạo và quản lý các câu chuyện nhiều chương
- 🎯 Tương tác với câu chuyện thông qua các lựa chọn ảnh hưởng đến hành trình
- 👥 Xây dựng cộng đồng xung quanh các tác giả yêu thích
- 📚 Quản lý thư viện cá nhân và đánh giá nội dung
- ⭐ Cá nhân hóa trải nghiệm đọc thông qua dữ liệu người dùng

---

## 🎯 Mục Tiêu Dự Án

1. **Tạo Nền Tảng Kể Chuyện Tương Tác** - Cung cấp công cụ mạnh mẽ để tác giả tạo các câu chuyện phi tuyến
2. **Xây Dựng Cộng Đồng Sáng Tạo** - Kết nối tác giả và độc giả thông qua hệ thống theo dõi, bình luận, đánh giá
3. **Tối Ưu Hóa Trải Nghiệm Người Dùng** - Cung cấp giao diện trực quan cho việc tạo, quản lý và đọc câu chuyện
4. **Đảm Bảo Chất Lượng Nội Dung** - Triển khai hệ thống kiểm duyệt toàn diện với chặn người dùng, báo cáo nội dung
5. **Hỗ Trợ Người Dùng** - Cấu trúc ticketing hỗ trợ khách hàng với phản hồi từ quản trị viên
6. **Tích Hợp Công Nghệ Hiện Đại** - Sử dụng ASP.NET Core, Entity Framework Core, SignalR cho trải nghiệm responsive

---

## 🔧 Vai Trò Backend (ASP.NET Core)

### Trách Nhiệm Chính

#### 1. **Thiết Kế Kiến Trúc Cơ Sở Dữ Liệu**
   - Xây dựng 21 mô hình dữ liệu để biểu diễn các thực thể: Story, Chapter, ChapterSegment, Choice, User, Comment, Rating, v.v.
   - Thiết lập các mối quan hệ phức tạp (one-to-many, many-to-many)
   - Triển khai cascading deletes để đảm bảo toàn vẹn dữ liệu
   - Quản lý 30+ migrations để theo dõi lịch sử phát triển schema

#### 2. **Phát Triển API RESTful**
   - **9 Controllers** xử lý các yêu cầu từ Frontend:
     - `StoryController`: CRUD câu chuyện, xuất bản, quản lý metadata
     - `ChapterController`: Quản lý chương trong câu chuyện
     - `SegmentController`: Quản lý các đoạn văn bản (segments) của từng chương
     - `ChoiceController`: Quản lý các lựa chọn nhánh câu chuyện
     - `HighlightController`: Quản lý bookmarks/highlights của độc giả
     - `AccountController`: Quản lý hồ sơ người dùng, theo dõi/bỏ theo dõi, thông báo
     - `AdminController`: Chặn người dùng, ẩn câu chuyện, quản lý báo cáo
     - `ImportController`: Xử lý import câu chuyện từ file DOCX/PDF
     - `HomeController`: Hiển thị trang chủ, khám phá câu chuyện

#### 3. **Xử Lý Xác Thực & Phân Quyền**
   - Triển khai ASP.NET Core Identity cho quản lý người dùng
   - Xây dựng hệ thống Role-Based Access Control (RBAC) với 2 vai trò: Admin, User
   - Áp dụng yêu cầu mật khẩu mạnh (6+ ký tự, digit, special char)
   - Quản lý phiên làm việc với timeout 30 phút
   - Cấp quyền truy cập theo endpoint (Authorize, AuthorizeRoles)

#### 4. **Phát Triển Dịch Vụ Nghiệp Vụ**
   - **FileParserService**: Xử lý import DOCX/PDF, phát hiện tiêu đề chương tự động, chia nhỏ thành segments
   - **NotificationHub (SignalR)**: Gửi thông báo real-time đến người dùng đã kết nối
   - **GmailEmailSender**: Gửi email (password reset, thông báo)
   - **MarkdownFormatter & TextFormatter**: Xử lý định dạng nội dung

#### 5. **Quản Lý Dữ Liệu & Ứng Dụng Kỹ Thuật**
   - Sử dụng Entity Framework Core 9.0 cho ORM
   - Triển khai async/await cho tất cả các thao tác database
   - Quản lý transactions cho các thao tác phức tạp
   - DbInitializer tự động khởi tạo tài khoản Admin

#### 6. **Hệ Thống Kiểm Duyệt & Bảo Mật**
   - Hỗ trợ chặn người dùng/câu chuyện
   - Hệ thống báo cáo nội dung (stories, comments)
   - Theo dõi tác giả của báo cáo
   - Quản lý xấp xỉ các báo cáo bất thường

#### 7. **Theo Dõi Trải Nghiệm Người Dùng**
   - Lưu trữ tiến độ đọc (ReadingProgress)
   - Quản lý bookmark/highlight với ghi chú có màu sắc
   - Dữ liệu cá nhân hóa (ReaderStoryCustomization - tên, đại từ)
   - Hệ thống notification với status đã đọc

---

## 💻 Công Nghệ Sử Dụng (Backend)

| Lớp | Công Nghệ |
|-----|-----------|
| **Framework** | ASP.NET Core 9.0 |
| **Cơ Sở Dữ Liệu** | SQL Server + Entity Framework Core 9.0 |
| **Xác Thực** | ASP.NET Core Identity |
| **Real-time** | SignalR 1.2.0 |
| **Xử Lý File** | DocumentFormat.OpenXml (DOCX), PdfPig (PDF) |
| **Markdown** | Markdig 0.41.0 |
| **ORM** | Entity Framework Core (code-first) |
| **Kiến Trúc** | MVC + Dependency Injection |

**Database Schema:**
- 21 bảng dữ liệu
- Mối quan hệ phức tạp với cascading deletes
- Index để tối ưu hóa truy vấn
- Constraints unique cho toàn vẹn dữ liệu

---

## 🏆 Các Thành Tựu Đạt Được

✅ **Hệ Thống Import Nội Dung Thông Minh**
   - Tự động phân tích file DOCX/PDF, phát hiện tiêu đề chương
   - Chia tự động thành segments, xử lý định dạng
   - Cho phép tác giả nhanh chóng nhập truyện từ tài liệu

✅ **Engine Câu Chuyện Nhánh Đầy Đủ**
   - Hỗ trợ cấu trúc cây câu chuyện, các lựa chọn liên kết đến segments khác
   - Quản lý mối quan hệ phức tạp giữa segments
   - Hỗ trợ các câu chuyện phi tuyến, phi logic

✅ **Cá Nhân Hóa Câu Chuyện**
   - Các câu chuyện có thể thay thế tên/đại từ của độc giả trong nội dung
   - Tạo trải nghiệm đọc được cá nhân hóa cho từng người dùng

✅ **Thông Báo Real-time**
   - Tích hợp SignalR cho thông báo tức thì
   - Theo dõi trạng thái đã đọc
   - Hỗ trợ thông báo toàn máy chủ từ Admin

✅ **Hệ Thống Kiểm Duyệt Toàn Diện**
   - Chặn người dùng/câu chuyện
   - Báo cáo nội dung (stories, comments)
   - Quản lý báo cáo và hành động từ Admin
   - Theo dõi tác giả báo cáo (chống lạm dụng)

✅ **Hỗ Trợ Khách Hàng**
   - Hệ thống ticketing cho người dùng
   - Quản lý phản hồi từ Admin
   - Gửi email thông báo

✅ **Phân Tích Sự Tương Tác**
   - Theo dõi tiến độ đọc của người dùng
   - Lịch sử đọc
   - Số lượt xem chương
   - Đánh giá và bình luận

✅ **Tính Năng Xã Hội**
   - Hệ thống theo dõi người dùng
   - Quản lý người theo dõi
   - Hỗ trợ bình luận, đánh giá
   - Thư viện cá nhân (lưu câu chuyện yêu thích)

✅ **Kiến Trúc Sạch & Thiết Kế Mạnh Mẽ**
   - Code-first migrations theo dõi lịch sử
   - Dependency Injection cho tính testability
   - Async/await cho hiệu suất
   - Constraints database cho toàn vẹn dữ liệu

---

## 📱 Vai Trò Frontend (ASP.NET Core MVC / Razor Pages)

Nếu bạn cũng phụ trách Frontend, các trách nhiệm sẽ bao gồm:

### Trách Nhiệm Chính Frontend

#### 1. **Giao Diện Người Dùng (UI)**
   - **Trang Chủ**: Hiển thị câu chuyện nổi bật, xu hướng, được đề xuất
   - **Truyệt Câu Chuyện**: Duyệt câu chuyện theo thể loại, tìm kiếm, sắp xếp
   - **Trình Đọc Câu Chuyện**: Giao diện đọc tương tác với hiển thị lựa chọ, xử lý click lựa chọn
   - **Công Cụ Tạo Câu Chuyện**: UI để tạo/chỉnh sửa chương, segments, lựa chọn
   - **Quản Lý Hồ Sơ Người Dùng**: Trang cá nhân, chỉnh sửa avatar, biến
   - **Quản Lý Thư Viện**: Hiển thị câu chuyện được lưu, bookmarks, đánh giá
   - **Bảng Điều Khiển Admin**: Quản lý người dùng, ẩn/hiện câu chuyện, xem báo cáo

#### 2. **Xử Lý Form & Validation**
   - Validation phía client cho form tạo câu chuyện
   - Upload ảnh bìa, xử lý preview
   - Chỉnh sửa trực tuyến (inline editing) cho segments
   - Xác nhận action nguy hiểm (xóa câu chuyện)

#### 3. **Tích Hợp SignalR Real-time**
   - Kết nối SignalR cho thông báo tức thì
   - Hiển thị biểu tượng thông báo mới
   - Cơ chế làm mới UI khi có thông báo mới

#### 4. **Quản Lý Trạng Thái & Dữ Liệu**
   - Sử dụng session/cookies cho xác thực
   - Lưu trữ tạm thời dự thảo câu chuyện
   - Quản lý trạng thái đăng nhập người dùng
   ```

#### 5. **Trải Nghiệm Tương Tác**
   - Hiệu ứng chuyển tiếp mượt mà giữa segments
   - Highlight động (bookmarks với màu sắc)
   - Thanh tiến độ đọc
   - Lịch sử lựa chọn (cho phép quay lại)

#### 6. **Phản Hồi & UI/UX**
   - Thông báo toast/modal cho hành động
   - Loading indicators trong các yêu cầu async
   - Xử lý lỗi & hiển thị thông báo lỗi
   - Form validation messages

#### 7. **Thiết Kế Responsive**
   - Giao diện hoạt động tốt trên mobile
   - Chế độ tối (nếu có)
   - Tối ưu hóa hiệu suất (lazy loading)

#### 8. **Tìm Kiếm & Khám Phá**
   - Giao diện tìm kiếm nâng cao
   - Bộ lọc theo thể loại, avg rating, cập nhật gần đây
   - Hiển thị kết quả phân trang
   - Sắp xếp (popular, newest, trending)

### 🎨 Công Nghệ Frontend

| Lớp | Công Nghệ |
|-----|-----------|
| **View Engine** | Razor Pages / MVC Views |
| **CSS Framework** | Bootstrap 5 (hoặc Tailwind CSS nếu sử dụng) |
| **JavaScript** | Vanilla JS / jQuery + AJAX |
| **Real-time** | SignalR JS Client |
| **Front-end Libraries** | DataTables (bảng), Chart.js (thống kê), v.v. |
| **Biểu Mẫu** | jQuery Validation, HTML5 validation |

---

## 📊 Thống Kê Dự Án

- **Số lượng Mô hình Dữ Liệu**: 21
- **Số lượng Controllers**: 9
- **Số lượng Action Methods**: 50+
- **Số lượng Migrations**: 30+
- **.NET Framework**: 9.0 (Phiên bản mới nhất)
- **Cơ Sở Dữ Liệu**: SQL Server
- **Mô Hình Bảo Mật**: Role-Based Access Control (RBAC)

---

## 🚀 Bắt Đầu

### Yêu Cầu
- .NET 9.0 SDK
- SQL Server
- Visual Studio / VS Code
- Git

### Cài Đặt
```bash
# Clone repository
git clone <repository-url>

# Chạy migrations
dotnet ef database update

# Chạy ứng dụng
dotnet run
```

### Tài Khoản Admin Mặc Định
- Email: `luongmt66@gmail.com`
- Password: Được khởi tạo tại DbInitializer

---

## 📝 Ghi Chú Kiến Trúc

### Nguyên Tắc Thiết Kế
1. **Async-First**: Tất cả thao tác I/O sử dụng async/await
2. **Dependency Injection**: Thúc đẩy tính testability
3. **Code-First Migrations**: Lịch sử schema được theo dõi
4. **Cascading Deletes**: Đảm bảo toàn vẹn dữ liệu
5. **Role-Based Security**: Kiểm soát truy cập chi tiết

### Cấu Trúc Thư Mục
```
├── Controllers/           # API endpoints
├── Models/               # Entities & ViewModels
├── Services/             # Business logic
├── Data/                 # DbContext & Initializer
├── Migrations/           # Database migrations
├── Views/                # Razor templates
├── Areas/                # Identity area
├── wwwroot/              # Static files
├── Hubs/                 # SignalR hubs
└── Utils/                # Utilities
```

---

## 🤝 Đóng Góp

Để đóng góp vào dự án:
1. Tạo branch mới cho tính năng của bạn
2. Commit các thay đổi với thông điệp rõ ràng
3. Đẩy lên và tạo Pull Request
4. Chờ review từ team

---

## 📄 Giấy Phép

Dự án này được cấp phép theo [Chỉ định Giấy Phép của Bạn]

---

## 📧 Liên Hệ

Để biết thêm thông tin hoặc câu hỏi,  liên hệ:
- **Email**: [Email của bạn]
- **GitHub**: [GitHub Profile của bạn]

---

**Cập nhật lần cuối**: [Ngày hiện tại]

