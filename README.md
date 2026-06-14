# Hệ Thống Quản Lý Khách Sạn SUNRISE
## Hướng Dẫn Cài Đặt & Sử Dụng

---

## Giới thiệu
DoAnHMS là một ứng dụng quản lý khách sạn được xây dựng bằng ASP.NET MVC 5 (C#) với Entity Framework 6, cung cấp các chức năng quản lý phòng, đặt phòng, thuê phòng, hóa đơn và người dùng.

---

## Yêu Cầu Hệ Thống
- **Visual Studio** (khuyến nghị 2019 trở lên, hoặc 2022)
- **.NET Framework** 4.7.2
- **SQL Server Express** 2014 trở lên (hoặc SQL Server Developer/Standard)
- **Trình duyệt web** (Chrome, Edge, Firefox)

---

## Các Bước Cài Đặt

### Bước 1: Clone / Copy Project vào máy
Sao chép toàn bộ thư mục project sang máy tính mới (ví dụ: `D:\DoAnHMS\DoAnHMS`).

### Bước 2: Cài đặt SQL Server Express
- Tải và cài đặt **SQL Server Express** từ trang chính thức Microsoft
- Trong quá trình cài đặt, chọn chế độ **Mixed Authentication** (SQL Server + Windows Authentication)
- Mật khẩu cho tài khoản `sa` bạn có thể đặt tùy ý (ví dụ: `123`)

### Bước 3: Tạo Database
- Mở **SQL Server Management Studio (SSMS)** và kết nối vào SQL Server Express
- Mở file `Database/DoAnHMS.sql` trong project
- Nhấn **F5** hoặc nút **Execute** để chạy script tạo database

> Script này sẽ tự động:
> - Xóa database cũ (nếu tồn tại)
> - Tạo database mới `DoAnHMS`
> - Tạo toàn bộ bảng, khóa ngoại, ràng buộc
> - Chèn dữ liệu mẫu (loại phòng, dịch vụ, phòng, nhân viên, **tài khoản admin mặc định**)

### Bước 4: Cấu hình Connection String (nếu cần)
File `Web.config` đã được cấu hình sẵn:
```xml
<add name="DoAnHMSEntities"
     connectionString="metadata=res://*/Models.Model1_HMS.csdl|res://*/Models.Model1_HMS.ssdl|res://*/Models.Model1_HMS.msl;provider=System.Data.SqlClient;provider connection string=&quot;data source=.\SQLEXPRESS;initial catalog=DoAnHMS;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework&quot;"
     providerName="System.Data.EntityClient" />
```
- `.\SQLEXPRESS`: Tên SQL Server Express local (nếu SQL Server của bạn tên khác, sửa tại đây)
- `integrated security=True`: Dùng Windows Authentication (không cần user/password SQL)
- `initial catalog=DoAnHMS`: Tên database (không cần sửa nếu đã chạy script đúng)

> **Nếu bạn dùng SQL Authentication** (tài khoản `sa`), sửa thành:
> ```
> data source=.\SQLEXPRESS;initial catalog=DoAnHMS;user id=sa;password=matkhau_cua_ban;MultipleActiveResultSets=True;App=EntityFramework
> ```

### Bước 5: Build và Chạy Project
- Mở file `DoAnHMS.sln` bằng Visual Studio
- Nhấn **Ctrl + Shift + B** để build project
- Nhấn **Ctrl + F5** (hoặc nút **Start Without Debugging**) để chạy ứng dụng
- Trang web sẽ tự động mở, mặc định vào trang chủ khách sạn

---

## Tài Khoản Đăng Nhập Mặc Định

### Tài khoản Quản trị (Admin)
| Thông tin | Giá trị |
|-----------|---------|
| **Username** | `admin` |
| **Password** | `123` |
| **Vai trò** | Quản trị hệ thống (ADMIN) |
| **Quyền** | Quản lý phòng, đặt phòng, thuê phòng, hóa đơn, quản lý user/khách hàng |

### Tài khoản Nhân viên
| Thông tin | Giá trị |
|-----------|---------|
| **Username** | `ha` |
| **Password** | `123` |
| **Vai trò** | Nhân viên (NHANVIEN) |

> ⚠️ **Lưu ý:** Sau khi đăng nhập, bạn nên đổi mật khẩu mặc định để đảm bảo bảo mật.

---

## Các Chức Năng Chính

### Khách truy cập (không đăng nhập)
- Xem trang chủ, giới thiệu, hình ảnh khách sạn
- Xem danh sách phòng và giá
- Đăng ký đặt phòng qua form Liên hệ

### Quản trị viên (ADMIN)
- Quản lý phòng (thêm, sửa, xóa, xem chi tiết)
- Quản lý loại phòng
- Quản lý đặt phòng
- Quản lý thuê phòng
- Quản lý hóa đơn
- Quản lý khách hàng (xem, thêm, sửa, xóa)
- Quản lý người dùng (xem, thêm, sửa, xóa và phân quyền)

### Nhân viên (NHANVIEN)
- Giới hạn các chức năng theo quyền được cấp
- Phân quyền chi tiết thông qua nhóm quyền trong hệ thống

---

## Cấu Trúc Thư Mục

| Thư mục | Mô tả |
|---------|-------|
| `DoAnHMS/` | Thư mục chính chứa toàn bộ source code |
| `Controllers/` | Controllers xử lý logic từng module |
| `Models/` | Entity Framework Models và ViewModels |
| `Views/` | Razor Views (giao diện người dùng) |
| `Models/Model1_HMS.edmx` | File Entity Data Model (map CSDL) |
| `Database/DoAnHMS.sql` | Script tạo database và dữ liệu mẫu |
| `Assets/Client/` | CSS, JS, images cho giao diện frontend |

---

## Chức Năng Chi Tiết

### Đặt Phòng
- Khách điền form liên hệ với thông tin: họ tên, số điện thoại, email, ngày đến, ngày đi
- Nhân viên xử lý phiếu đặt phòng cho khách

### Thuê Phòng
- Tạo phiếu thuê phòng từ phiếu đặt phòng
- Quản lý dịch vụ sử dụng trong suốt thời gian thuê
- Tự động tính tiền dịch vụ

### Hóa Đơn
- Xuất hóa đơn cho mỗi phiếu thuê phòng
- Tự động tính tổng tiền: tiền phòng + tiền dịch vụ đã sử dụng
- Thông tin nhân viên lập hóa đơn được lưu trữ

### Quản Lý Phòng
- Phòng được phân loại theo Loại Phòng (Single, Double, Triple...)
- Trạng thái phòng: Trống, Đặt, Đang thuê...

### Phân Quyền
- Hệ thống quản lý quyền chi tiết theo nhóm người dùng
- Bao gồm: thêm, xem, sửa, xóa khách hàng và người dùng

---

## Khắc Phục Lỗi Thường Gặp

### Lỗi kết nối database
- Đảm bảo SQL Server đang chạy (services.msc → SQL Server (SQLEXPRESS))
- Kiểm tra lại `connectionString` trong `Web.config`
- Đảm bảo database `DoAnHMS` đã được tạo trong SSMS

### Lỗi khi build project
- Đảm bảo đã cài .NET Framework 4.7.2 Developer Pack
- Chạy `Update-Package -reinstall` trong Package Manager Console
- Xóa thư mục `bin` và `obj` rồi build lại

### Lỗi Iframe Google Maps bị chặn
- Project đã dùng tọa độ trực tiếp thay vì link rút gọn để tránh bị chặn ở Việt Nam
- Nếu cần thay đổi vị trí, chỉnh tọa độ `q=lat,lng` trong `Views/Hotel/Index.cshtml` dòng 687

---

## Liên Hệ
Email: huynhloitg@gmail.com
SĐT: 0969898989

---

## Phiên Bản
1.0 - Năm 2021