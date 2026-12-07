# DRDO Apprenticeship Management System

A web-based Apprenticeship Management System developed during an internship project to support apprenticeship registration, authentication, and administrative management.

## Overview

The DRDO Apprenticeship Management System is an ASP.NET Core MVC web application designed to manage apprentice and administrator information through a centralized platform.

The application provides separate authentication and dashboard experiences for administrators and apprentices, with MySQL used for data storage.

## Features

### Admin Module
- Admin registration and login
- Admin dashboard
- View and manage apprentice records
- Add, edit and view apprentice information

### Apprentice Module
- Apprentice registration
- Secure login
- Apprentice dashboard
- Profile management

### Database Management
- MySQL database integration
- Entity Framework Core
- Structured database tables
- Data persistence and CRUD operations

## Technology Stack

| Category | Technologies |
|---|---|
| Backend | C#, ASP.NET Core MVC |
| Frontend | HTML5, CSS3, Bootstrap, JavaScript |
| Database | MySQL |
| ORM | Entity Framework Core |
| Authentication | Cookie Authentication |
| Development Tools | Visual Studio Code, MySQL Workbench, Git, GitHub |

## Project Structure

```text
Internship-main/
│
├── Controllers/
├── Data/
├── Database/
│   └── init.sql
├── Helpers/
├── Models/
├── Properties/
├── ViewModels/
├── Views/
├── wwwroot/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── lib/
│
├── ApprenticeshipManagement.csproj
├── Program.cs
├── appsettings.json
├── Dockerfile
└── .gitignore
```

## Installation and Setup

### Prerequisites

Install the following:

- .NET SDK 10.0
- MySQL Server 8.0 or compatible version
- Visual Studio Code or Visual Studio
- MySQL Workbench (recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/thzshadow/DRDO-Apprenticeship-Management-System.git
```

### 2. Navigate to the Project

```bash
cd DRDO-Apprenticeship-Management-System
```

### 3. Configure MySQL Database

Open MySQL Workbench and execute the SQL script:

```text
Database/init.sql
```

This creates the database and the required tables.

### 4. Configure Database Credentials

Initialize .NET User Secrets:

```bash
dotnet user-secrets init
```

Configure the local database connection:

```bash
dotnet user-secrets set "ConnectionStrings:DbServer" "127.0.0.1"
dotnet user-secrets set "ConnectionStrings:DbPort" "3306"
dotnet user-secrets set "ConnectionStrings:DbName" "drdo_apprenticeship"
dotnet user-secrets set "ConnectionStrings:DbUser" "root"
dotnet user-secrets set "ConnectionStrings:DbPassword" "YOUR_LOCAL_MYSQL_PASSWORD"
```

Replace the password placeholder with your own local MySQL password. Never commit passwords or credentials to GitHub.

### 5. Restore Dependencies

```bash
dotnet restore
```

### 6. Run the Application

```bash
dotnet run
```

Open the application in your browser:

```text
http://localhost:5000
```

## Database Tables

The application uses the following primary tables:

- `admins` – stores administrator information.
- `apprentices` – stores apprentice information.

Passwords should be stored as secure password hashes rather than plain text.

## Project Context

**Project:** Apprenticeship Management System  
**Organization:** DRDO – Integrated Test Range (ITR), Chandipur, Odisha  
**Context:** Summer Trainee Internship, May–June 2026  
**Application Type:** Web-based Management System

This repository represents an internship/team project. Individual contributions and team credits should be documented accurately.

## Future Enhancements

- Role-based access control improvements
- Enhanced dashboard analytics
- Search, sorting and filtering
- Improved form validation
- Responsive UI improvements
- Automated testing
- Production deployment with secure configuration

## Author

**Anurag Dey**

B.Tech – Computer Science and Engineering  
KIIT University | 2027 Batch

- GitHub: https://github.com/thzshadow



## My Contribution

**Role: Frontend Developer | Summer Trainee Intern**

During my internship at DRDO – Integrated Test Range (ITR), Chandipur, Odisha, I contributed to the frontend development of the Apprenticeship Management System.

My contributions included:

- Developed and worked on frontend pages using HTML5, CSS3 and Bootstrap.
- Worked with ASP.NET Core MVC Razor Views to build application interfaces.
- Contributed to the layout and styling of web pages.
- Worked on creating a user-friendly interface for the apprenticeship management application.
- Collaborated with the project team during development and testing.

**Technologies Used:** HTML5, CSS3, Bootstrap, JavaScript, C#, ASP.NET Core MVC, Razor Views and MySQL.

**Internship:** DRDO – Integrated Test Range (ITR), Chandipur, Odisha  
**Duration:** May–June 2026

## Disclaimer

This repository is intended for educational and portfolio purposes. It should not contain confidential, restricted, or sensitive organizational information.

