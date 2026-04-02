# InteractiveStoryWeb - CV Project Summary

## 🎯 Tóm Tắt Dự Án (Phiên Bản CV)

### Dự Án: **InteractiveStoryWeb** - Nền Tảng Kể Chuyện Tương Tác

**Mô Tả:** InteractiveStoryWeb là một nền tảng web cho phép người dùng tạo, xuất bản và đọc các câu chuyện tương tác có nhiều lựa chọn nhánh (branching narratives). Nền tảng kết hợp các tính năng xã hội (theo dõi, bình luận, đánh giá) với một hệ thống khai báo câu chuyện toàn diện.

---

## 🔧 Vai Trò & Trách Nhiệm - BACKEND

### Thiết Kế & Phát Triển
- **Kiến Trúc Cơ Sở Dữ Liệu**: Thiết kế 21 mô hình dữ liệu, 30+ migrations, quản lý mối quan hệ phức tạp với cascading deletes
- **API RESTful**: Phát triển 9 Controllers với 50+ endpoints xử lý CRUD operations, xác thực, và logic nghiệp vụ
- **Xác Thực & Phân Quyền**: Triển khai ASP.NET Core Identity, Role-Based Access Control (RBAC) với 2 roles: Admin và User
- **Dịch Vụ Nghiệp Vụ**: Phát triển FileParserService (import DOCX/PDF thông minh), NotificationHub (real-time push notification qua SignalR), Email Services
- **Hệ Thống Kiểm Duyệt**: Xây dựng hệ thống chặn người dùng, báo cáo nội dung, quản lý báo cáo bất thường
- **Theo Dõi Trải Nghiệm**: Lưu trữ tiến độ đọc, bookmarks với ghi chú có màu sắc, dữ liệu cá nhân hóa

### Kỹ Năng & Công Nghệ
**Backend Stack**: ASP.NET Core 9.0, SQL Server, Entity Framework Core, SignalR, ASP.NET Core Identity
**Kỹ Năng Chuyên Môn**:
- C# lập trình hướng đối tượng
- Entity Framework Core (code-first migrations, LINQ queries)
- RESTful API design & implementation
- ASP.NET Core Identity & Authorization
- SignalR real-time communication
- File processing (DOCX - DocumentFormat.OpenXml, PDF - PdfPig)
- Async/Await & database transactions
- Dependency Injection & Unit of Work pattern

### Thành Tựu Chính
✅ **Smart Content Import** - Tự động phân tích DOCX/PDF, phát hiện tiêu đề chương, chia thành segments
✅ **Branching Story Engine** - Hệ thống cây câu chuyện đầy đủ với lựa chọn liên kết đến segments khác
✅ **Reader Personalization** - Thay thế tên/đại từ của độc giả trong nội dung câu chuyện
✅ **Real-time Notifications** - Tích hợp SignalR cho thông báo tức thì đến tất cả clients
✅ **Comprehensive Moderation System** - Chặn người dùng/câu chuyện, báo cáo nội dung, quản lý từ Admin
✅ **Reading Analytics** - Theo dõi tiến độ độc giả, lịch sử đọc, số lượt xem chương

---

## 📱 Vai Trò & Trách Nhiệm - FRONTEND

### Thiết Kế & Phát Triển
- **Giao Diện Người Dùng**: Xây dựng các page: Homepage (câu chuyện trending), Story Reader (tương tác với lựa chọn), Creation Tools (tạo/chỉnh sửa chương), Admin Dashboard
- **Xử Lý Form & Validation**: Validation phía client cho form tạo câu chuyện, upload ảnh bìa, inline editing
- **Real-time Integration**: Kết nối SignalR cho thông báo tức thì, làm mới UI khi có dữ liệu mới
- **Quản Lý Trạng Thái**: Session/cookies cho xác thực, lưu trữ tạm thời dự thảo, quản lý login state
- **Trải Nghiệm Tương Tác**: Hiệu ứng chuyển tiếp mượt mà, highlight động, thanh tiến độ đọc, lịch sử lựa chọn
- **UI/UX Feedback**: Thông báo toast/modal cho hành động, loading indicators, xử lý error, validation messages
- **Tìm Kiếm & Khám Phá**: Giao diện tìm kiếm nâng cao, bộ lọc theo thể loại, hiển thị phân trang, sắp xếp động

### Kỹ Năng & Công Nghệ
**Frontend Stack**: Razor Pages / MVC Views, Bootstrap 5, HTML5, CSS3, JavaScript, SignalR JS Client
**Kỹ Năng Chuyên Môn**:
- Razor Pages & MVC Views development
- HTML5 semantic markup
- CSS3 styling (responsive design, flexbox, grid)
- Vanilla JavaScript & AJAX
- Bootstrap 5 framework
- SignalR JavaScript client
- Form validation (HTML5 + jQuery Validation)
- DOM manipulation & event handling
- Responsive mobile-first design
- Performance optimization (lazy loading, caching)

### Thành Tựu Chính
✅ **Interactive Story Reader** - Giao diện đọc mượt mà với hiển thị lựa chọn nhánh, xử lý điều hướng
✅ **Story Creation Suite** - Công cụ tạo/chỉnh sửa câu chuyện với inline editing, drag-drop nếu có
✅ **Real-time Notifications UI** - Hiển thị thông báo tức thì qua SignalR, badge count
✅ **Responsive Design** - Giao diện hoạt động tốt trên desktop, tablet, mobile
✅ **Advanced Search & Filter** - Tìm kiếm câu chuyện với bộ lọc (thể loại, rating, ngày cập nhật), pagination
✅ **Admin Dashboard** - Giao diện quản lý người dùng, ẩn/hiện câu chuyện, xem báo cáo

---

## 📊 Số Liệu & Thống Kê

| Tiêu Chí | Giá Trị |
|----------|--------|
| **Mô Hình Dữ Liệu** | 21 entities |
| **Controllers** | 9 |
| **API Endpoints** | 50+ |
| **Database Migrations** | 30+ |
| **Framework** | .NET 9.0 |
| **Database** | SQL Server |
| **Architecture** | MVC + Dependency Injection |

---

## 💡 Điểm Nổi Bật Dự Án

1. **Thiết Kế Cơ Sở Dữ Liệu Phức Tạp** - Quản lý mối quan hệ one-to-many, many-to-many, cascading behavior
2. **Hệ Thống Kiểm Duyệt Hoàn Chỉnh** - Từ blocking users đến reporting system với admin moderation
3. **Real-time Communication** - Sử dụng SignalR cho trải nghiệm interactive
4. **Xử Lý File Thông Minh** - Tự động phân tích DOCX/PDF, phát hiện cấu trúc tài liệu
5. **Cá Nhân Hóa Nội Dung** - Thay thế dữ liệu người dùng vào câu chuyện
6. **Code-first Migrations** - Lịch sử phát triển schema được theo dõi chi tiết
7. **Async-First Development** - Tất cả thao tác I/O sử dụng async/await

---

## 🛠️ Công Nghệ Chính

**Backend**: C# • ASP.NET Core 9.0 • SQL Server • Entity Framework Core • SignalR • Identity
**Frontend**: HTML5 • CSS3 • JavaScript • Bootstrap 5 • Razor Pages
**Tools**: Visual Studio • Git • SQL Server Management Studio
**Concepts**: RESTful API • RBAC • Async/Await • MVC Pattern • Dependency Injection

---

## 🚀 Kết Quả & Tác Động

- ✅ Tạo một nền tảng hoàn chỉnh cho khám phá và tạo câu chuyện tương tác
- ✅ Triển khai hệ thống kiểm duyệt nội dung toàn diện bảo vệ cộng đồng
- ✅ Xây dựng engine câu chuyện phi tuyến mạnh mẽ hỗ trợ các sáng tác phức tạp
- ✅ Cung cấp trải nghiệm real-time thông qua SignalR notifications
- ✅ Tối ưu hóa hiệu suất database thông qua indexing và cascading deletes
- ✅ Đảm bảo bảo mật qua RBAC, authentication, authorization

---

**Dự Án này mô tả khả năng:** Thiết kế hệ thống backend phức tạp, phát triển frontend responsive, quản lý cơ sở dữ liệu quan hệ, xây dựng hệ thống real-time, triển khai kiểm soát truy cập, và xử lý logic nghiệp vụ phức tạp.
