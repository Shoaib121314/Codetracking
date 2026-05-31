# 🖥️ CodeTracking — Software Change Log & Project Management System

![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-8.0-blue)
![C#](https://img.shields.io/badge/C%23-.NET%208-purple)
![SQL Server](https://img.shields.io/badge/SQL%20Server-LocalDB-orange)
![License](https://img.shields.io/badge/license-MIT-green)

A full-stack web application built with **ASP.NET Core MVC** and **SQL Server** to manage software teams, projects, and change logs with role-based access control.

---

## 📸 Features

- ✅ **Team Management** — Create and manage development teams
- ✅ **Project Tracking** — Track projects with status, priority, and timelines
- ✅ **Change Log System** — Log issues, fixes, commits, and test status for every change
- ✅ **User Management** — Admin can create/edit users with role assignments
- ✅ **Role-Based Access Control** — Admin, Manager, Developer, Viewer roles
- ✅ **REST API** — Projects API available at `/api/Projects`
- ✅ **Authentication** — Cookie-based login with session support
- ✅ **Permissions System** — Granular permission management per role

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | C#, ASP.NET Core MVC 8.0 |
| Database | SQL Server (LocalDB) |
| ORM | Entity Framework Core 8.0 |
| Frontend | HTML, CSS, Bootstrap 5, jQuery |
| Auth | Cookie Authentication + Session |
| API | REST API with DTOs |

---

## 🚀 Getting Started

### Prerequisites

- [Visual Studio 2022](https://visualstudio.microsoft.com/) (or VS Code)
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8)
- [SQL Server LocalDB](https://docs.microsoft.com/en-us/sql/database-engine/configure-windows/sql-server-express-localdb) (comes with Visual Studio)

### Installation

**Step 1 — Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/codetracking.git
cd codetracking
```

**Step 2 — Configure the database**

Open `codetracking/appsettings.json` and update the connection string if needed:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(LocalDB)\\MSSQLLocalDB;Database=SystemTracking;Trusted_Connection=True;TrustServerCertificate=True"
  }
}
```

**Step 3 — Run database migrations**

Open **Package Manager Console** in Visual Studio and run:
```
Update-Database
```

Or via terminal:
```bash
dotnet ef database update
```

**Step 4 — Run the application**

Press **F5** in Visual Studio, or:
```bash
dotnet run
```

The app will open at `https://localhost:7xxx`

---

## 🔑 Default Login

| Username | Password | Role |
|----------|----------|------|
| `admin` | `admin123` | Admin |

> ⚠️ Change the admin password after first login in production.

---

## 📁 Project Structure

```
codetracking/
├── Controllers/
│   ├── Api/
│   │   └── ProjectsApiController.cs   # REST API
│   ├── UserController.cs              # Login, Logout, User CRUD
│   ├── TeamController.cs              # Team management
│   ├── ProjectController.cs           # Project management
│   ├── ChangeLogController.cs         # Change log tracking
│   ├── RoleController.cs              # Role management
│   ├── PermissionController.cs        # Permission management
│   └── TeamMemberController.cs        # Team member management
├── Models/
│   ├── ViewModels/                    # View-specific models
│   ├── User.cs
│   ├── Team.cs
│   ├── Project.cs
│   ├── ChangeLog.cs
│   ├── Role.cs
│   └── Permission.cs
├── Services/
│   └── AuthService.cs                 # Authentication logic
├── Helpers/
│   └── SessionHelper.cs              # Session management
├── Attributes/
│   └── AuthorizeRoleAttribute.cs     # Custom role authorization
├── Data/
│   └── AppDbContext.cs               # Entity Framework context
├── Views/                            # Razor views
├── Migrations/                       # EF Core migrations
└── appsettings.json                  # Configuration
```

---

## 🔐 Roles & Permissions

| Role | Access Level | Capabilities |
|------|-------------|--------------|
| **Admin** | 10 | Full access — manage users, roles, all data |
| **Manager** | 7 | Manage projects, teams, change logs |
| **Developer** | 5 | View projects, create & edit own change logs |
| **Viewer** | 1 | Read-only access to projects and change logs |

---

## 🌐 REST API

Base URL: `https://localhost:PORT/api`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/Projects` | Get all projects |
| GET | `/api/Projects/{id}` | Get project by ID |
| POST | `/api/Projects` | Create a new project |
| PUT | `/api/Projects/{id}` | Update a project |
| DELETE | `/api/Projects/{id}` | Delete a project |

**Example Request (POST):**
```json
POST /api/Projects
Content-Type: application/json

{
  "name": "My Project",
  "projectCode": "MP-001",
  "status": "Active",
  "priority": "High"
}
```

---

## 📊 Database Schema

```
Users ──────── Roles
  │
Teams ─────── TeamMembers
  │
Projects ──── ChangeLogs
               │
            (Committed, Tested, DLLUpdated, TestOnLiveDB flags)
```

---

## 🧑‍💻 Author

**Shoaib Hassan**
- LinkedIn: [linkedin.com/in/shoaib-hassan-373ba1218](https://linkedin.com/in/shoaib-hassan-373ba1218)
- Email: shoaibtareen71@gmail.com

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
