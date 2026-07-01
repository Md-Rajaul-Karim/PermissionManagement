
---

## PermissionManagement

```markdown
# Permission Management

An ASP.NET Core MVC application for managing users, roles, and fine-grained permissions (access control / authorization administration).

<!-- TODO: Confirm whether this uses ASP.NET Core Identity and adjust wording. -->

![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=c-sharp&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-MVC-512BD4?style=flat&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Author](#author)

## Overview

Permission Management is an MVC web application that provides an administrative interface for controlling *who can do what*. It manages users, groups them into roles, and assigns granular permissions to those roles.

## Features

- User management (create, edit, deactivate)
- Role management
- Permission / claim assignment to roles
- Role-based access control (RBAC)
- Administrative dashboard for authorization

<!-- TODO: Align with the actual implemented screens. -->

## Tech Stack

| Layer | Technology |
| --- | --- |
| Language | C# |
| Framework | ASP.NET Core MVC |
| Data Access | Entity Framework Core |
| Auth | ASP.NET Core Identity |
| Database | SQL Server |

<!-- TODO: Verify EF Core / Identity usage. -->

## Project Structure
