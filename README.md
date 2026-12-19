# Blog Management System

A collaborative blogging platform built with **ASP.NET Web Forms, C#, ADO.NET and SQL Server**. Authors can create rich-text blogs, invite collaborators, review submitted drafts, and control whether a blog is public or private.

<p>
  <img alt="C#" src="https://img.shields.io/badge/C%23-.NET%20Framework%204.7.2-239120?logo=c-sharp&logoColor=white">
  <img alt="ASP.NET Web Forms" src="https://img.shields.io/badge/ASP.NET-Web%20Forms-512BD4?logo=dotnet&logoColor=white">
  <img alt="SQL Server" src="https://img.shields.io/badge/SQL%20Server-2019%2B-CC2927?logo=microsoft-sql-server&logoColor=white">
</p>

---

## Table of contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Database schema](#database-schema)
- [Workflow](#workflow)
- [Pages](#pages)
- [Getting started](#getting-started)
- [Screenshots](#screenshots)
- [Notes](#notes)

---

## Overview

The Blog Management System is a full-stack .NET mini-project that lets users:

- Create and publish blogs with HTML-formatted content
- Collaborate with other users on a blog
- Submit drafts and request approval before publishing
- Publish blogs publicly or keep them private
- Read, edit and unpublish their own blogs

**Built with:**

- ASP.NET Web Forms (UI)
- C# (business logic)
- ADO.NET (data access)
- SQL Server (database)
- Rich-text editor for blog writing

---

## Architecture

**Three-layer architecture:**

```text
Presentation Layer     → ASP.NET Web Forms (.aspx, .aspx.cs)
Business Logic Layer   → C# code-behind / helpers
Data Access Layer      → ADO.NET + SQL Server
```

**Content storage:** blog bodies are saved as `.html` files on disk (under `HomePage/Blog_Files/<username>/<blog>/`), while titles, ownership, privacy and file paths are stored in SQL Server. This gives fast rendering with lighter database load.

---

## Database schema

Create the database by running [`HomePage/Blog.sql`](HomePage/Blog.sql) in SQL Server Management Studio, or use the summary below. The system uses four main tables:

| Table | Purpose |
| --- | --- |
| `Users` | User accounts (hashed passwords, soft-delete flag) |
| `Blogs` | Blog metadata, publish/privacy status and owner |
| `Collaborators` | Many-to-many collaboration between users and blogs |
| `BlogDrafts` | Draft submissions awaiting owner approval |

<details>
<summary>SQL definitions</summary>

```sql
CREATE DATABASE Blog_Management;
GO
USE Blog_Management;
GO

CREATE TABLE Users (
    UserID INT PRIMARY KEY IDENTITY,
    Username NVARCHAR(200) NOT NULL UNIQUE,
    Email NVARCHAR(510) NOT NULL UNIQUE,
    PasswordHash NVARCHAR(510) NOT NULL,
    IsActive BIT NULL,
    CreatedAt DATETIME DEFAULT GETDATE()
);

CREATE TABLE Blogs (
    BlogID INT PRIMARY KEY IDENTITY,
    UserID INT NOT NULL,
    Title NVARCHAR(510) NOT NULL,
    Description NVARCHAR(MAX) NOT NULL,
    IsPublished BIT NULL,
    CreatedAt DATETIME DEFAULT GETDATE(),
    UpdatedAt DATETIME NULL,
    IsActive BIT NULL,
    FOREIGN KEY (UserID) REFERENCES Users(UserID)
);

CREATE TABLE Collaborators (
    CollaboratorID INT PRIMARY KEY IDENTITY,
    BlogID INT NOT NULL,
    UserID INT NOT NULL,
    AddedAt DATETIME DEFAULT GETDATE(),
    FOREIGN KEY (BlogID) REFERENCES Blogs(BlogID),
    FOREIGN KEY (UserID) REFERENCES Users(UserID)
);

CREATE TABLE BlogDrafts (
    DraftID INT PRIMARY KEY IDENTITY,
    BlogID INT NOT NULL,
    UserID INT NOT NULL,
    DraftFile NVARCHAR(500) NOT NULL,
    Status NVARCHAR(20) CHECK (Status IN ('Pending','Approved','Rejected')),
    CreatedAt DATETIME DEFAULT GETDATE(),
    FOREIGN KEY (BlogID) REFERENCES Blogs(BlogID),
    FOREIGN KEY (UserID) REFERENCES Users(UserID)
);
```

</details>

**ER summary:**

```text
Users (1) ────< (M) Blogs
Users (1) ────< (M) Collaborators
Blogs (1) ────< (M) Collaborators
Blogs (1) ────< (M) BlogDrafts
```

---

## Workflow

1. **Registration & login** — anyone can create an account and read blogs.
2. **Blog creation** — a user creates a blog and becomes its owner.
3. **Writing** — the owner writes content with the rich-text editor; saved as an HTML file.
4. **Privacy control**
   - **Public** — everyone can read it; readers can request collaboration.
   - **Private** — only the owner and approved collaborators can access it.
5. **Collaboration** — a collaborator requests edit access, submits a draft, and waits for approval.
6. **Draft approval** — the owner approves (the draft replaces the blog HTML file) or rejects it.
7. **Publishing** — the owner can publish/unpublish and edit content at any time.

---

## Pages

| Page | Purpose | Actions |
| --- | --- | --- |
| `Workspace.aspx` | Main dashboard after login | Shows owned blogs, collaborations, public blogs and pending draft requests; create/edit blogs, add collaborators, approve drafts, publish/unpublish |
| `Blogs.aspx` | All blogs accessible to the user | Shows title, description, owner, publish and privacy status; read blog, request collaboration, view details |
| `BlogEditor.aspx` | Writing and editing screen | Rich-text editor, image uploads, save draft, submit draft (collaborator), publish/update (owner) |

Collaborator drafts are queued as **Pending**; approval marks them **Approved** and replaces the live HTML file, while rejection keeps the draft history without applying it.

---

## Getting started

**Prerequisites:** Visual Studio 2019/2022 with **ASP.NET and web development** workload, .NET Framework 4.7.2 developer pack, SQL Server (LocalDB/Express/full) and SQL Server Management Studio.

1. **Create the database** — run `HomePage/Blog.sql` in SSMS (or execute the schema above).
2. **Configure the connection string** — open `HomePage/Web.config` and set the `BlogServer` connection string:
   ```xml
   <connectionStrings>
     <add name="BlogServer" connectionString="Data Source=.;Initial Catalog=Blog_Management;Integrated Security=True" providerName="System.Data.SqlClient" />
   </connectionStrings>
   ```
3. **Restore NuGet packages** — open `HomePage.sln` in Visual Studio and let it restore `Newtonsoft.Json` (and other packages listed in `HomePage/packages.config`).
4. **Set the start page** — right-click `HomePage.aspx` → *Set as Start Page*.
5. **Run** — press F5 (IIS Express). Register an account and create a blog to test the flow.

---

## Screenshots

| Workspace | Blogs |
| --- | --- |
| ![Workspace Page](docs/screenshots/Workspace.png) | ![Blogs Page](docs/screenshots/Blogs.png) |

| Blog Editor |
| --- |
| ![Blog Editor](docs/screenshots/Blog_Editor.png) |

---

## Notes

- Blog HTML files and uploaded images live under `HomePage/Blog_Files/`; back them up together with the database.
- The demo database/content contains sample users and posts; remove them before any public deployment.
- Password storage uses a hash — for production, prefer ASP.NET Identity or PBKDF2/Argon2 over a custom scheme and enforce HTTPS.
- The project is an academic mini-project demonstrating ADO.NET, ASP.NET Web Forms, SQL Server and rich-editor integration.

## License

No license is declared. Add one before redistributing.
