# GYMPL — Gym Management System

A server-rendered gym management web application built with **ASP.NET Core MVC (.NET 9)**, **Entity Framework Core 9**, and **SQL Server**, organized in a **three-layer architecture**. Staff can manage members, trainers, plans, memberships, training sessions, bookings, and attendance.

> **Status:** In active development.

## Table of Contents

- [Key Features](#key-features)
- [Technologies & Design Patterns](#technologies--design-patterns)
- [Architecture Overview](#architecture-overview)
- [Project Structure](#project-structure)
- [Database Design](#database-design)
- [Authentication & Authorization](#authentication--authorization)
- [Routes & Endpoints](#routes--endpoints)
- [Installation & Setup](#installation--setup)
- [Configuration](#configuration)
- [Running the Project](#running-the-project)
- [License](#license)

## Key Features

- **Dashboard:** View counts of total and active members, trainers, and upcoming, ongoing, and completed sessions.
- **Members:** Create, view, and delete members with address and health record details.
- **Trainers:** Create, view, edit, and delete trainers, each with a speciality.
- **Plans:** View, edit, and toggle active/inactive status (plans with active memberships cannot be modified).
- **Memberships:** Assign plans to members with end dates calculated automatically from plan duration.
- **Sessions:** Schedule training sessions with trainer, category, capacity, and time range.
- **Bookings & Attendance:** Book members into upcoming sessions (with capacity and duplicate checks) and record attendance for ongoing sessions.
- **Authentication:** Cookie-based sign-in via ASP.NET Core Identity.

## Technologies & Design Patterns

| Area | Technology |
|---|---|
| Framework | .NET 9, ASP.NET Core MVC, Razor Views |
| Data Access | Entity Framework Core 9, SQL Server |
| Authentication | ASP.NET Core Identity (Cookies) |
| Object Mapping | AutoMapper (session and dropdown mappings) |
| Validation | Data Annotations, jQuery Unobtrusive Validation |
| UI | Bootstrap, Custom CSS |

### Design Patterns

- Three-layer architecture
- Generic & specialized Repository pattern + Unit of Work
- Service layer
- ViewModel pattern
- Dependency Injection

## Architecture Overview

```mermaid
flowchart TD
    Browser([Browser]) --> PL["GYMPL<br/>Controllers & Razor Views"]
    PL --> BLL["GYMBLL<br/>Services, ViewModels, Mapping"]
    BLL --> DAL["GYMDAL<br/>Entities, DbContext, Repositories"]
    DAL --> DB[(SQL Server)]
