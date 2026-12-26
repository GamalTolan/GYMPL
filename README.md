# GYMPL — Gym Management System

A server-rendered gym management web application built with **ASP.NET Core MVC (.NET 9)**, **Entity Framework Core 9**, and **SQL Server**, organized in a **three-layer architecture**. Staff can manage members, trainers, plans, memberships, training sessions, bookings, and attendance.

> **Status:** In active development.

## Table of Contents

* [Key Features](#key-features)

* [Technologies & Design Patterns](#technologies--design-patterns)

* [Architecture Overview](#architecture-overview)

* [Project Structure](#project-structure)

* [Database Design](#database-design)

* [Authentication & Authorization](#authentication--authorization)

* [Routes & Endpoints](#routes--endpoints)

* [Installation & Setup](#installation--setup)

* [Configuration](#configuration)

* [Running the Project](#running-the-project)

## Key Features

* **Dashboard:** View counts of total and active members, trainers, and upcoming, ongoing, and completed sessions.

* **Members:** Create, view, and delete members with address and health record details.

* **Trainers:** Create, view, edit, and delete trainers, each with a speciality.

* **Plans:** View, edit, and toggle active/inactive status (plans with active memberships cannot be modified).

* **Memberships:** Assign plans to members with end dates calculated automatically from plan duration.

* **Sessions:** Schedule training sessions with trainer, category, capacity, and time range.

* **Bookings & Attendance:** Book members into upcoming sessions (with capacity and duplicate checks) and record attendance for ongoing sessions.

* **Authentication:** Cookie-based sign-in via ASP.NET Core Identity.

## Technologies & Design Patterns

| Area | Technology | 
| ----- | ----- | 
| Framework | .NET 9, ASP.NET Core MVC, Razor Views | 
| Data Access | Entity Framework Core 9, SQL Server | 
| Authentication | ASP.NET Core Identity (Cookies) | 
| Object Mapping | AutoMapper (session and dropdown mappings) | 
| Validation | Data Annotations, jQuery Unobtrusive Validation | 
| UI | Bootstrap, Custom CSS | 

### Design Patterns

* Three-layer architecture

* Generic & specialized Repository pattern + Unit of Work

* Service layer

* ViewModel pattern

* Dependency Injection

## Architecture Overview

```mermaid
flowchart TD
    Browser([Browser]) --> PL["GYMPL<br/>Controllers & Razor Views"]
    PL --> BLL["GYMBLL<br/>Services, ViewModels, Mapping"]
    BLL --> DAL["GYMDAL<br/>Entities, DbContext, Repositories"]
    DAL --> DB[(SQL Server)]
```

Controllers delegate to service interfaces, which enforce business rules and coordinate repositories through `IUnitOfWork`:

```csharp
var session = unitOfWork.GetRepository<Session>().GetById(model.SessionId);
// ...
var bookedSlots = unitOfWork.GetRepository<Booking>()
    .GetAll(b => b.SessionId == model.SessionId)
    .Count();

if (bookedSlots >= session.Capacity)
    return false;
```

## Project Structure

```text
GYMPL.slnx
├── GYMPL/                  # Presentation Layer
│   ├── Controllers/
│   ├── Views/
│   ├── wwwroot/            # CSS, JS, seed JSON (Files/)
│   └── Program.cs
├── GYMBLL/                 # Business Logic Layer
│   ├── Services/           # Interfaces & implementations
│   ├── ViewModels/
│   └── MappingProfile.cs
└── GYMDAL/                 # Data Access Layer
    ├── Data/               # Configurations, Contexts, DataSeed
    ├── Entities/
    ├── Migrations/
    └── Repositories/
```

## Database Design

A single `GymDbContext` (inheriting from `IdentityDbContext<ApplicationUser>`) manages both application tables and Identity tables.

```mermaid
erDiagram
    Members ||--o{ Memberships : has
    Plans ||--o{ Memberships : includes
    Members ||--o{ Bookings : makes
    Sessions ||--o{ Bookings : receives
    Trainers ||--o{ Sessions : leads
    Categories ||--o{ Sessions : classifies

    Members {
        int Id PK
        string Photo
        decimal Hight
        decimal Weight
        string BloodType
        string Note
        datetime JoinDate
        datetime UpdatedAt
        string Name
        string Email UK
        string PhoneNumber UK
        date DateOfBirth
        int Gender
        string BuildingNumber
        string Street
        string City
    }
    Trainers {
        int Id PK
        int Specialities
        datetime HireDate
        datetime UpdatedAt
        string Name
        string Email UK
        string PhoneNumber UK
        date DateOfBirth
        int Gender
        string BuildingNumber
        string Street
        string City
    }
    Plans {
        int Id PK
        string Name
        string Description
        int DurationDays
        decimal Price
        bool IsActive
        datetime CreatedAt
        datetime UpdatedAt
    }
    Memberships {
        int PlanId PK, FK
        int MemberId PK, FK
        datetime EndDate
        datetime StartDate
        datetime UpdatedAt
    }
    Bookings {
        int MemberId PK, FK
        int SessionId PK, FK
        datetime BookingDate
        datetime UpdatedAt
        bool IsAttended
    }
    Sessions {
        int Id PK
        string Description
        int Capacity
        datetime StartDate
        datetime EndDate
        int TrainerId FK
        int CategoryId FK
        datetime CreatedAt
        datetime UpdatedAt
    }
    Categories {
        int Id PK
        string CategoryName
        datetime CreatedAt
        datetime UpdatedAt
    }
```

### Schema Notes

* Health record fields (`Photo`, `Hight`, `Weight`, `BloodType`, `Note`) are stored directly in `Members` (table splitting).

* Address fields (`BuildingNumber`, `Street`, `City`) are stored as owned/embedded columns in `Members` and `Trainers`.

* `Memberships` and `Bookings` use composite primary keys with no standalone `Id` column.

* Membership status is derived from `EndDate` rather than stored.

* Database check constraints enforce email/phone formatting, plan duration (`1–365` days), session capacity (`1–25`), and session date ranges.

## Authentication & Authorization

Authentication uses ASP.NET Core Identity with cookie-based sessions (`/Account/Login`). The default password policy requires at least 6 characters, including an uppercase letter, alongside Identity's standard rules.

| Area | Access | 
| ----- | ----- | 
| Members | `SuperAdmin` only | 
| Dashboard, Trainers, Plans, Sessions, Bookings | Authenticated users | 
| Memberships | Unprotected (pending policy enforcement) | 

`SuperAdmin` and `Admin` roles—along with one initial account per role—are seeded in `GYMDAL/Data/Contexts/IdentityDataSeeding.cs` only when no users exist. Update those credentials before the first run. JWT and Redis are not used.

## Routes & Endpoints

Server-rendered MVC routes follow `{controller}/{action}/{id?}` (default: `Account/Login`):

| Method | Route | Purpose | 
| ----- | ----- | ----- | 
| GET, POST | `/Account/Login` | Sign in | 
| POST | `/Account/Logout` | Sign out | 
| GET | `/Home/Index` | Dashboard | 
| GET | `/Member` | List members | 
| GET, POST | `/Member/CreateMember` | Create member | 
| GET | `/Member/MemberDetails/{id}` | Member details | 
| GET | `/Member/HealthRecordDetails/{id}` | Health record details | 
| GET, POST | `/Member/MemberEdit/{id}` | Edit member | 
| POST | `/Member/DeleteConfirm` | Delete member | 
| GET | `/Trainer` | List trainers | 
| GET, POST | `/Trainer/CreateTrainer` | Create trainer | 
| GET, POST | `/Trainer/TrainerEdit/{id}` | Edit trainer | 
| POST | `/Trainer/DeleteTrainer/{id}` | Delete trainer | 
| GET | `/Plan` | List plans | 
| GET, POST | `/Plan/Edit/{id}` | Edit plan | 
| POST | `/Plan/Activate/{id}` | Toggle plan active state | 
| GET | `/Membership` | List memberships | 
| GET, POST | `/Membership/Create` | Assign plan to member | 
| POST | `/Membership/Activate/{id}` | Renew membership | 
| POST | `/Membership/Remove/{id}` | Remove membership | 
| GET | `/Session` | List sessions | 
| GET, POST | `/Session/Create` | Schedule session | 
| GET, POST | `/Session/Edit/{id}` | Edit session | 
| POST | `/Session/DeleteConfirm` | Delete session | 
| GET | `/Session/GetTrainersByCategory?categoryId=1` | Trainers by category (JSON) | 
| GET | `/MemberSession` | Session booking schedule | 
| GET, POST | `/MemberSession/Create` | Book a member | 
| POST | `/MemberSession/Cancel/{id}` | Cancel booking | 
| POST | `/MemberSession/MarkAttendance/{id}` | Mark attendance | 

## Installation & Setup

### Prerequisites

* **.NET 9 SDK** (`9.0.200+` for `.slnx` support)

* **SQL Server**

* **Windows** (recommended for the current seed path construction)

### Commands

```bash
git clone https://github.com/GamalTolan/GYMPL.git
cd GYMPL
dotnet restore GYMPL.slnx

dotnet tool install --global dotnet-ef
dotnet ef database update --project GYMDAL --startup-project GYMPL
```

Run migrations **before** starting the app for the first time, as startup seeding expects the schema to exist.

## Configuration

Update `GYMPL/appsettings.Development.json` or set `ConnectionStrings__DefaultConnection`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=GymManagement;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

## Running the Project

```bash
cd GYMPL
dotnet run --launch-profile https
```

Execute from the `GYMPL` directory so relative seed paths resolve properly, then open `https://localhost:7026`. Categories and plans load from `wwwroot/Files`, and roles/accounts are seeded on first run.
