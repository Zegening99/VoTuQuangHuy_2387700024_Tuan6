# EcommerceApp — ASP.NET Core MVC

Dự án thương mại điện tử xây dựng theo mô hình MVC với:
- **ASP.NET Core 8** + **C#**
- **Entity Framework Core** (Code First)
- **SQL Server LocalDB** `(localdb)\MSSQLLocalDB`
- **Bootstrap 5** + Bootstrap Icons
- **Dependency Injection** (Repository Pattern)
- **Lập trình bất đồng bộ** (`async/await`)
- **ASP.NET Core Identity** (Authentication & Authorization)

---

## Cấu trúc dự án

```
EcommerceApp/
├── Controllers/
│   ├── HomeController.cs
│   └── ProductController.cs
├── Models/
│   ├── Product.cs
│   ├── Category.cs
│   ├── ProductImage.cs
│   ├── ErrorViewModel.cs
│   └── ApplicationDbContext.cs
├── Repository/
│   ├── IProductRepository.cs
│   ├── ICategoryRepository.cs
│   ├── EFProductRepository.cs
│   └── EFCategoryRepository.cs
├── Views/
│   ├── Home/Index.cshtml
│   ├── Product/(Index/Create/Edit/Details/Delete).cshtml
│   └── Shared/_Layout.cshtml
├── wwwroot/css/site.css
├── Program.cs
└── appsettings.json
```

---

## Hướng dẫn chạy dự án

### Bước 1 — Mở dự án
Mở file `EcommerceApp.csproj` trong **Visual Studio 2022** (hoặc VS Code + .NET 8 SDK).

### Bước 2 — Cài NuGet Packages
Vào **Tools → NuGet Package Manager → Package Manager Console**, chạy:
```
dotnet restore
```
Hoặc Visual Studio sẽ tự khôi phục khi mở.

### Bước 3 — Tạo Migration & Database
Trong **Package Manager Console**:
```powershell
Add-Migration InitialCreate
Update-Database
```
Lệnh này tạo database `EcommerceDB` trên `(localdb)\MSSQLLocalDB` với các bảng:
- `Products`, `Categories`, `ProductImages`
- Các bảng Identity: `AspNetUsers`, `AspNetRoles`, v.v.

### Bước 4 — Scaffolding Identity UI (tùy chọn)
Để có giao diện Đăng ký / Đăng nhập mặc định:
1. Chuột phải vào project → **Add → New Scaffolded Item**
2. Chọn **Identity**
3. Chọn các trang: `Account/Login`, `Account/Register`, `Account/Logout`
4. DbContext: `ApplicationDbContext`

### Bước 5 — Chạy ứng dụng
Nhấn **F5** hoặc `Ctrl+F5`.

---

## Tính năng

| Tính năng | Mô tả |
|-----------|-------|
| Trang chủ | Hiển thị sản phẩm nổi bật dạng card |
| Danh sách sản phẩm | Bảng đầy đủ với CRUD |
| Thêm sản phẩm | Form với upload ảnh |
| Sửa sản phẩm | Giữ ảnh cũ nếu không upload mới |
| Xoá sản phẩm | Trang xác nhận trước khi xóa |
| Authentication | Đăng ký / Đăng nhập qua Identity |
| Authorization | Chỉ user đăng nhập mới CRUD được |

---

## Ghi chú kỹ thuật

### Dependency Injection
```csharp
// Program.cs — Đăng ký Scoped (tạo 1 instance/request)
builder.Services.AddScoped<IProductRepository, EFProductRepository>();
builder.Services.AddScoped<ICategoryRepository, EFCategoryRepository>();
```

### Async/Await
Tất cả các tác vụ DB đều bất đồng bộ:
```csharp
public async Task<IActionResult> Index()
{
    var products = await _productRepository.GetAllAsync();
    return View(products);
}
```

### Service Lifetimes
| Scope | Dùng khi nào |
|-------|--------------|
| `Singleton` | Dữ liệu dùng chung toàn app |
| `Scoped` | Tác vụ DB (mỗi request 1 instance) |
| `Transient` | Service nhẹ, tạo mới mỗi lần inject |
