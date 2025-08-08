# 🛡️ SafeVault — Secure User Management System

## 📌 Overview

**SafeVault** is a secure, modular ASP.NET Core web application designed for managing users, roles, and profile data with clarity, accountability, and professional polish. Built with Identity Framework, EF Core, and Bootstrap, it supports role-based access, session-aware authentication, and admin-level controls for activation and deactivation.

---

## 🚀 Features

- 🔐 ASP.NET Core Identity integration with custom user fields
- 👥 Role-based access control (`Admin`, `Manager`, `User`)
- 🧾 Admin dashboard for user creation, editing, and listing
- 🧠 Self-profile management with password update and status toggle
- 📱 Phone number support with validation
- 🔄 Session cookie configuration (auto logout on browser close)
- ✅ One-time seeding of roles and realistic users
- 🎨 Bootstrap-styled UI with responsive layout and validation

---

## 🧱 Architecture Overview

| Layer       | Technology / Purpose                                  |
|-------------|--------------------------------------------------------|
| Frontend    | Razor Views with Bootstrap for responsive UI           |
| Backend     | ASP.NET Core MVC with Identity Framework               |
| ORM         | Entity Framework Core with SQL Server                  |
| Auth        | Cookie-based authentication with session expiration    |
| Roles       | IdentityRole with dynamic assignment and seeding       |
| Security    | Role checks, form validation, and session isolation    |
| Deployment  | Local SQL Server + ASP.NET Core runtime                |

---

## 📦 Tech Stack

- ASP.NET Core 8.0
- Entity Framework Core
- SQL Server
- Bootstrap 5
- C#
- Razor Pages
- Identity Framework

---

## 🧩 Modules

| Module         | Description                                                                 |
|----------------|-----------------------------------------------------------------------------|
| Login          | Secure login with session cookie and redirect handling                     |
| Profile        | View and update personal info, change password, toggle activation (admin)  |
| Admin Panel    | Create, edit, and list users with role assignment                          |
| Role Seeding   | One-time setup of roles and realistic users with default credentials       |
| Session Config | Cookie expires on browser close, no persistent login                       |

---

## 📁 Project Structure

```
SafeVault/
├── Controllers/
│   ├── AccountController.cs
│   ├── AdminController.cs
│   └── HomeController.cs
│
├── Models/
│   ├── ApplicationUser.cs
│   ├── SafeVaultDbContext.cs
│   ├── SafeVaultDbContextFactory.cs
│   ├── ErrorViewModel.cs
│   └── ViewModels/
│       ├── LoginViewModel.cs
│       ├── CreateUserViewModel.cs
│       ├── ProfileViewModel.cs
│
├── Services/
│   └── DataSeeder.cs   ← One-time seeding logic (removable after use)
│
├── Views/
│   ├── Account/
│   │   ├── Login.cshtml
│   │   └── Profile.cshtml
│   ├── Admin/
│   │   ├── CreateUser.cshtml
│   │   ├── EditUser.cshtml
│   │   └── UserList.cshtml
│   ├── Shared/
│   │   ├── _Layout.cshtml
│   │   ├── _ValidationScriptsPartial.cshtml
│   │   └── Error.cshtml
│
├── Migrations/
│   ├── [Timestamp]_IdentitySetup.cs
│   └── SafeVaultDbContextModelSnapshot.cs
│
├── wwwroot/
│   ├── css/
│   ├── js/
│   └── images/
│
├── appsettings.json
├── Program.cs
├── SafeVault.csproj
├── .gitignore
└── .gitattributes
```

---

## ⚙️ Setup Guide

### 1. Clone the Repository

```bash
git clone https://github.com/SamiUrRehman065/SafeVault.git
cd SafeVault
```

### 2. Configure Database

Update `appsettings.json` with your SQL Server connection string:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=.;Database=SafeVaultDb;Trusted_Connection=True;"
}
```

### 3. Apply Migrations

```bash
dotnet ef database update
```

### 4. Run the App

```bash
dotnet run
```

### 5. Seed Users (Optional)

On first run, `DataSeeder.cs` will create:

- ✅ Roles: `Admin`, `Manager`, `User`
- ✅ 10 realistic users with default password `SafeVault@123`

After seeding, you can delete `DataSeeder.cs` and remove the call from `Program.cs`.

---

## 📄 License

Open-source for learning, portfolio enhancement, and architecture inspiration.

---

## 🧑‍💻 Author

**Sami Ur Rehman**  
Bachelor of Science in Computer Science  
Chancellor Award Recipient — Muhammad Ali Jinnah University  
🏗️ Architect of modular, auditable systems in .NET
- 🔗 [LinkedIn](https://www.linkedin.com/in/samiurrehman065)  
- 🔗 [GitHub](https://github.com/SamiUrRehman065)

---

## 🧠 Developer Reflection

SafeVault reflects a year-long journey from beginner to architect  modular web systems. Every feature is designed with clarity, accountability, and ethical software delivery in mind. It’s not just code it’s a craft.
