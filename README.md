# GYMPL — Gym Management System

A gym management web application built with **ASP.NET Core MVC (.NET 9)**, **Entity Framework Core** and **SQL Server**, organised in a **three-layer architecture**. Staff can manage members, trainers, plans, memberships, training sessions, bookings and attendance.

> **Project status:** in development. See [Known Issues](#known-issues).

## Table of Contents

- [Key Features](#key-features)
- [Technologies & Tools](#technologies--tools)
- [Architecture Overview](#architecture-overview)
- [Project Structure](#project-structure)
- [Database Design](#database-design)
- [Authentication & Authorization](#authentication--authorization)
- [Routes and Endpoints](#routes-and-endpoints)
- [Installation & Setup](#installation--setup)
- [Configuration](#configuration)
- [Running the Project](#running-the-project)
- [Known Issues](#known-issues)
- [Future Improvements](#future-improvements)

## Key Features

- **Dashboard:** total and active members, trainers, and upcoming, ongoing and completed sessions.
- **Members:** create, view and delete, with address and health record; edit screen ([see Known Issues](#known-issues)).
- **Trainers:** create, view, edit and delete, each with a speciality.
- **Plans:** view, edit and activate or deactivate. Plans with active memberships cannot be changed.
- **Memberships:** assign a plan to a member; the end date comes from the plan duration.
- **Sessions:** schedule with trainer, category, capacity and time range.
- **Bookings and attendance:** book members into upcoming sessions, with capacity and duplicate checks, and record attendance for ongoing sessions.
- **Sign-in:** cookie authentication with ASP.NET Core Identity.

## Technologies & Tools

| Area | Technology |
|---|---|
| Framework | .NET 9, ASP.NET Core MVC, Razor views |
| Data access | Entity Framework Core 9, SQL Server |
| Authentication | ASP.NET Core Identity (cookies) |
| Mapping | AutoMapper (session and dropdown mappings) |
| Validation | Data Annotations, jQuery Unobtrusive Validation |
| UI | Bootstrap, custom CSS |

### Design Patterns

- Three-layer architecture
- Repository (generic and specialised) and Unit of Work
- Service layer
- ViewModel pattern
- Dependency Injection

## Architecture Overview

```mermaid
flowchart TD
    Browser([Browser]) --> PL["GYMPL<br/>Controllers and Razor views"]
    PL --> BLL["GYMBLL<br/>Services, ViewModels, mapping"]
    BLL --> DAL["GYMDAL<br/>Entities, DbContext, repositories"]
    DAL --> DB[(SQL Server)]
```

Controllers call service interfaces. Services apply business rules and use `IUnitOfWork` to reach repositories:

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
├── GYMPL/                  # Presentation
│   ├── Controllers/
│   ├── Views/
│   ├── wwwroot/            # CSS, JS, seed JSON (Files/)
│   └── Program.cs
├── GYMBLL/                 # Business logic
│   ├── Services/           # Interfaces and Classes
│   ├── ViewModels/
│   └── MappingaProfile.cs
└── GYMDAL/                 # Data access
    ├── Data/               # Configurations, Contexts, DataSeed
    ├── Entities/
    ├── Migrations/
    └── Repositories/
```

## Database Design

A single `GymDbContext` (derived from `IdentityDbContext<ApplicationUser>`) holds both the gym data and the Identity tables.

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
        string Name
        string Email UK
        string PhoneNumber UK
        date DateOfBirth
        int Gender
        datetime JoinDate
        decimal Hight
        decimal Weight
        string BloodType
    }
    Trainers {
        int Id PK
        string Name
        string Email UK
        string PhoneNumber UK
        int Specialities
        datetime HireDate
    }
    Plans {
        int Id PK
        string Name
        decimal Price
        int DurationDays
        bool IsActive
    }
    Memberships {
        int MemberId PK, FK
        int PlanId PK, FK
        datetime StartDate
        datetime EndDate
    }
    Sessions {
        int Id PK
        string Description
        int Capacity
        datetime StartDate
        datetime EndDate
        int TrainerId FK
        int CategoryId FK
    }
    Categories {
        int Id PK
        string CategoryName
    }
    Bookings {
        int MemberId PK, FK
        int SessionId PK, FK
        datetime BookingDate
        bool IsAttended
    }
```

- The health record shares the `Members` table (table splitting).
- `Address` is an owned type stored in the `Members` and `Trainers` tables.
- `Memberships` and `Bookings` use composite keys and have no `Id` column.
- Membership status is computed from `EndDate`; it is not stored.
- Check constraints cover email and phone format, plan duration (1–365), session capacity (1–25) and session dates.

## Authentication & Authorization

Sign-in uses ASP.NET Core Identity with an application cookie. The login page is `/Account/Login`. The configured password policy requires at least 6 characters, including an uppercase letter, plus Identity's other defaults.

| Area | Access |
|---|---|
| Members | `SuperAdmin` only |
| Dashboard, Trainers, Plans, Sessions, Bookings | Any signed-in user |
| Memberships | **No authorization applied** ([see Known Issues](#known-issues)) |

The `SuperAdmin` and `Admin` roles and one account for each are seeded from `GYMDAL/Data/Contexts/IdentityDataSeeding.cs`, only when no users exist. Change the seeded credentials there before first run.

JWT and Redis are not used in this project.

## Routes and Endpoints

This is a server-rendered MVC application, not a REST API. The route pattern is `{controller}/{action}/{id?}`, defaulting to `Account/Login`.

| Method | Route | Purpose |
|---|---|---|
| GET, POST | `/Account/Login` | Sign in |
| POST | `/Account/Logout` | Sign out |
| GET | `/Home/Index` | Dashboard |
| GET | `/Member` | Member list |
| GET, POST | `/Member/CreateMember` | Add a member |
| GET | `/Member/MemberDetails/{id}` | Member details |
| GET | `/Member/HealthRecordDetails/{id}` | Health record |
| GET, POST | `/Member/MemberEdit/{id}` | Edit a member |
| POST | `/Member/DeleteConfirm` | Delete a member |
| GET | `/Trainer` | Trainer list |
| GET, POST | `/Trainer/CreateTrainer` | Add a trainer |
| GET, POST | `/Trainer/TrainerEdit/{id}` | Edit a trainer |
| POST | `/Trainer/DeleteTrainer/{id}` | Delete a trainer |
| GET | `/Plan` | Plan list |
| GET, POST | `/Plan/Edit/{id}` | Edit a plan |
| POST | `/Plan/Activate/{id}` | Toggle plan status |
| GET | `/Membership` | Membership list |
| GET, POST | `/Membership/Create` | Assign a plan |
| POST | `/Membership/Activate/{id}` | Renew a membership |
| POST | `/Membership/Remove/{id}` | Remove a membership |
| GET | `/Session` | Session list |
| GET, POST | `/Session/Create` | Schedule a session |
| GET, POST | `/Session/Edit/{id}` | Edit a session |
| POST | `/Session/DeleteConfirm` | Delete a session |
| GET | `/Session/GetTrainersByCategory?categoryId=1` | Trainers for a category (JSON) |
| GET | `/MemberSession` | Session schedule |
| GET, POST | `/MemberSession/Create` | Book a member |
| POST | `/MemberSession/Cancel/{id}` | Cancel a booking |
| POST | `/MemberSession/MarkAttendance/{id}` | Record attendance |

## Installation & Setup

### Prerequisites

- .NET 9 SDK (9.0.200 or later, for the `.slnx` solution format)
- SQL Server
- Windows: the data seeder builds its file path with a backslash

### Steps

```bash
git clone https://github.com/GamalTolan/GYMPL.git
cd GYMPL
dotnet restore GYMPL.slnx

dotnet tool install --global dotnet-ef
dotnet ef database update --project GYMDAL --startup-project GYMPL
```

Apply the migrations **before** the first run, because the application seeds data at startup.

## Configuration

Set the connection string in `GYMPL/appsettings.Development.json`, or override it with the `ConnectionStrings__DefaultConnection` environment variable:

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

Run from the `GYMPL` folder: seed files are resolved from the current directory.

Open `https://localhost:7026`. On startup, categories and plans are loaded from `wwwroot/Files`, and roles and accounts are seeded.

## Known Issues

Found by reading the source code; not confirmed by running the application. There is no test project.

| Issue | Effect |
|---|---|
| `Booking` and `Membership` ignore `Id`, but services look them up with `GetById(int)` and views send `Id` (always 0) | Cancelling bookings, recording attendance, and renewing or removing memberships do not work |
| The member edit view does not submit `HealthRecord`, which the view model requires | Editing a member fails validation |
| `MembershipController` has no `[Authorize]` | Anonymous users can access membership pages and actions |
| Seed account passwords are hard-coded in source | Anyone who reads the repository knows them |
| Login does not check for a missing user before verifying the password | An unknown email causes a server error |
| Member deletion reads `Booking.Session` without loading it | Deleting a member who has bookings causes a server error |
| Trainer create checks email and phone against `Members`, not `Trainers` | Duplicate trainers fail at the database |
| Session creation throws on invalid input | A server error instead of a validation message |
| Capacity validation allows 0, while the database requires 1–25 | Saving fails |
| Session time checks mix `DateTime.Now` and `DateTime.UtcNow` | Rules can be off by the time-zone difference |
| Repository filters use `Func` instead of `Expression` | Whole tables are loaded and filtered in memory |
| POST actions do not validate anti-forgery tokens | Exposure to cross-site request forgery |

## Future Improvements

Suggestions, none of which are implemented yet:

- Fix the known issues above.
- Move seed credentials into user secrets.
- Add `[ValidateAntiForgeryToken]` globally.
- Use `Expression<Func<T, bool>>` in the repository and make data access asynchronous.
- Enable account lockout on failed sign-ins.
- Implement member photo upload.
- Build the seed path with `Path.Combine` segments for cross-platform support.
- Add unit and integration tests, and CI.

---

No license file is currently included in the repository.
