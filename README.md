<div align="center">

# 📚 BookStore Full Stack

**A modern full-stack online bookstore application**

Built with .NET Core 8 & Angular 18

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Angular](https://img.shields.io/badge/Angular-18-DD0031?style=for-the-badge&logo=angular&logoColor=white)](https://angular.dev/)
[![Entity Framework](https://img.shields.io/badge/EF%20Core-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://learn.microsoft.com/en-us/ef/core/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![NgRx](https://img.shields.io/badge/NgRx-State%20Management-BA2BD2?style=for-the-badge&logo=reactivex&logoColor=white)](https://ngrx.io/)

---

[Features](#-features) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [Screenshots](#-screenshots) • [Author](#-author)

</div>

---

## ✨ Features

- 🛒 **Shopping Cart** — Add/remove books, update quantities
- 📖 **Book Catalog** — Browse, search, and filter books by genre/author
- 👤 **Authentication** — JWT-based login & registration with role management
- 🛡️ **Admin Dashboard** — Manage books, genres, authors, and customer orders
- 📦 **Order Management** — Place orders and track order history
- 🔐 **Role-Based Access** — Admin and User roles with protected routes
- 📱 **Responsive Design** — Material Design UI with Angular Material

---

## 🛠️ Tech Stack

### Backend
| Technology | Purpose |
|-----------|---------|
| .NET Core 8 | Web API |
| Entity Framework Core | ORM |
| SQLite | Database |
| xUnit | Unit & Integration Tests |
| JWT | Authentication |

### Frontend
| Technology | Purpose |
|-----------|---------|
| Angular 18 | SPA Framework |
| Angular Material | UI Components |
| NgRx | State Management |
| RxJS | Reactive Programming |

---

## 🚀 Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js](https://nodejs.org/) (v18+)
- [Angular CLI](https://angular.dev/tools/cli) (`npm install -g @angular/cli`)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/ayoubgorry/BookStoreFullStackNg.git
   cd BookStoreFullStackNg
   ```

2. **Setup the database**
   ```bash
   cd BookStoreFullStackNg.Data
   dotnet ef database update
   ```

3. **Run the API**
   ```bash
   cd ../BookStoreFullStackNg.Api
   dotnet run
   ```

4. **Run the Angular client**
   ```bash
   cd ../bookstore-fullstack-ng-client
   npm install
   ng serve --open
   ```

The app will be available at `http://localhost:4200`

---

## 📸 Screenshots

<details>
<summary><strong>Click to expand screenshots</strong></summary>

| | |
|:---:|:---:|
| ![Home Page](./screenshots/1.jpg) | ![Book Catalog](./screenshots/2.jpg) |
| ![Book Details](./screenshots/3.jpg) | ![Shopping Cart](./screenshots/4.jpg) |
| ![Checkout](./screenshots/5.jpg) | ![Order History](./screenshots/6.jpg) |
| ![Admin - Books](./screenshots/7.jpg) | ![Admin - Genres](./screenshots/8.jpg) |
| ![Admin - Authors](./screenshots/9.jpg) | ![Admin - Orders](./screenshots/10.jpg) |
| ![Login](./screenshots/11.jpg) | ![Register](./screenshots/12.jpg) |
| ![Dashboard](./screenshots/13.jpg) | ![Responsive](./screenshots/14.jpg) |

</details>

---

## 📁 Project Structure

```
BookStoreFullStackNg/
├── BookStoreFullStackNg.Api/          # ASP.NET Core Web API
│   ├── Controllers/                   # API Controllers
│   ├── Middlewares/                   # Custom middleware
│   └── Program.cs                    # Application entry point
├── BookStoreFullStackNg.Data/         # Data layer
│   ├── Domain/                       # Entity models
│   ├── DTOs/                         # Data Transfer Objects
│   ├── Repositories/                 # Repository pattern
│   └── Services/                     # Business logic
├── BookStoreFullStackNg.UnitTests/    # Unit tests (xUnit)
├── BookStoreFullStackNg.IntegratedTests/ # Integration tests
└── bookstore-fullstack-ng-client/     # Angular 18 frontend
    └── src/app/
        ├── account/                  # Auth (login/register)
        ├── book/                     # Book management (admin)
        ├── book-public/              # Public book catalog
        ├── cart/                     # Shopping cart
        ├── order/                    # Order management
        ├── genre/                    # Genre management
        ├── authors/                  # Author management
        └── customer-orders/          # Customer order tracking
```

---

## 👨‍💻 Author

<div align="center">

**Ayoub Gorry**

[![GitHub](https://img.shields.io/badge/GitHub-ayoubgorry-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ayoubgorry)

</div>

---

<div align="center">

⭐ **If you found this project helpful, please give it a star!** ⭐

</div>
