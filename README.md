# Eska Management System

Full-stack management platform built with **Angular 22** and **ASP.NET Core**.

## Repository structure

- `frontend/` — Angular client application.
- `backend/` — ASP.NET Core Web API, domain entities, services, data access and tests.
- `docs/screenshots/` — screenshots from the running application.

## Features

- JWT authentication, password reset and password management.
- Role-aware access for ESKA, Admin and Normal users.
- Company, user and group management.
- User/group memberships and group member details.
- Profile management, dashboard summaries and reports.

## Technology

Angular 22 · TypeScript · RxJS · ASP.NET Core · C# · Entity Framework Core · SQL Server · xUnit

## Run locally

### Backend

1. Configure the SQL Server connection string in `backend/EskaManagementSystem/appsettings.json` for your local environment.
2. Set JWT signing configuration and SMTP credentials through User Secrets or environment variables. Never commit secrets.
3. From `backend/`, run:

```bash
dotnet restore
dotnet run --project EskaManagementSystem/EskaManagementSystem.csproj
```

Run tests:

```bash
dotnet test EskaManagementSystem.slnx
```

### Frontend

Set the API URL in `frontend/src/environments/environment.development.ts`, then:

```bash
cd frontend
npm ci
npm start
```

Build:

```bash
npm run build
```

## Screenshots

Add real screenshots of the running app to `docs/screenshots/` and embed them here. Recommended captures: login, dashboard, users, groups, profile and reports.

> The source repositories currently contain no UI screenshots. No mock screenshots are presented as real application captures.

## Original repositories

The original repositories remain separate:

- [Frontend](https://github.com/saifjarrar/EskaManagementSystem)
- [Backend](https://github.com/saifjarrar/EskaManagementSystemApi)

This repository is intended as a consolidated snapshot; continue to preserve and maintain the original repositories independently.

## Security

Do not commit production credentials, JWT keys, SMTP passwords, access tokens or other secrets. Keep API authorization enforced server-side.

## License

No license has been specified.
