# Eska Management System

A consolidated full-stack repository for the **Eska Management System**, built with **Angular 22** and **ASP.NET Core**. The applications are included as Git submodules, so each original repository and its complete commit history remains independent.

## Repository structure

```text
EskaManagementSystem-FullStack/
├── frontend/              # Git submodule: Angular 22 application
├── backend/               # Git submodule: ASP.NET Core Web API
├── docs/screenshots/      # Real application screenshots
├── .gitmodules
└── README.md
```

## Features

- JWT authentication, password reset and password management.
- Role-aware access for ESKA, Admin and Normal users.
- Company, user and group management.
- User-to-group membership management and group member details.
- Profile viewing and editing.
- Dashboard summaries and users/groups reporting.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | Angular 22, TypeScript, RxJS, HTML and CSS |
| Backend | ASP.NET Core, C# and Entity Framework Core |
| Database | SQL Server |
| Authentication | JWT and role-aware API authorization |
| Tests | xUnit |

## Clone the complete project

Clone recursively to download both submodules:

```bash
git clone --recurse-submodules https://github.com/saifjarrar/EskaManagementSystem-FullStack.git
cd EskaManagementSystem-FullStack
```

If the repository was cloned without submodules:

```bash
git submodule update --init --recursive
```

## Run the backend

Prerequisites: a compatible .NET SDK and SQL Server.

1. Open `backend/EskaManagementSystem.slnx` or work from the `backend/` directory.
2. Configure the SQL Server connection string for your local environment in `backend/EskaManagementSystem/appsettings.json`.
3. Configure JWT signing values and SMTP credentials with .NET User Secrets or environment variables. Do not commit secrets.
4. Apply the Entity Framework Core migrations to your database.
5. Run:

```bash
cd backend
dotnet restore
dotnet run --project EskaManagementSystem/EskaManagementSystem.csproj
```

Run backend tests:

```bash
dotnet test EskaManagementSystem.slnx
```

## Run the frontend

Prerequisites: Node.js and npm compatible with the Angular CLI version declared in `frontend/package.json`.

Set the API URL in `frontend/src/environments/environment.development.ts` if the API uses a different local address, then run:

```bash
cd frontend
npm ci
npm start
```

Build the frontend:

```bash
npm run build
```

## Screenshots

Actual UI screenshots can be added to `docs/screenshots/` and embedded here. Recommended captures:

| Screen | Suggested filename |
|---|---|
| Login | `login.png` |
| Dashboard | `dashboard.png` |
| User management | `users.png` |
| Groups and members | `groups.png` |
| Profile | `profile.png` |
| Reports | `reports.png` |

The source repositories currently do not include screenshot assets. No fabricated screenshots are presented as real application captures. Avoid screenshots containing real user data, tokens, or other sensitive information.

## Original repositories

The original repositories remain separate and are referenced as submodules:

- [Frontend — EskaManagementSystem](https://github.com/saifjarrar/EskaManagementSystem)
- [Backend — EskaManagementSystemApi](https://github.com/saifjarrar/EskaManagementSystemApi)

To update a submodule, fetch and check out the desired commit inside that directory, then commit the changed submodule pointer in this repository. This keeps the consolidated repository aligned while allowing each application to continue evolving independently.

## Security

- Never commit production connection strings, JWT signing keys, SMTP passwords, access tokens, or other secrets.
- Use User Secrets or environment variables for sensitive configuration.
- Enforce authorization on the API; frontend role checks are not a security boundary.

## License

No license has been specified. All rights remain with the repository owner unless a license is added.
