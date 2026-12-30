# ESKA Management System

A consolidated full-stack repository for the **ESKA Management System**, built with **Angular 22** and **ASP.NET Core**. The applications are included as Git submodules, so each original repository and its complete commit history remains independent.

<p align="center">
  <img src="docs/images/eska-banner.jpg" alt="ESKA Management System — project banner" width="100%">
</p>

## [Explore the interactive demo](https://saifjarrar.github.io/EskaManagementSystem-FullStack/)

Switch roles in the preview bar to see how the same workspace changes.

| Role | Try this |
| --- | --- |
| ESKA | Open Reports and filter users by company. |
| Admin | Search users and inspect group members within one company. |
| Normal | Open the personal profile and review assigned groups. |

The preview runs entirely in your browser with fictional data. It cannot send emails or change staff records. No sign-in is required.

[GitHub Actions](.github/workflows/demo.yml) checks both pinned projects and publishes only the static demo after the checks pass on main.

## Application preview

These screenshots show the [redesigned Angular frontend](frontend) running with sample data. All names and counts are fictional. Email and phone fields contain only placeholders.

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Sign in</strong><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/login-dark.jpg">
        <img src="docs/screenshots/login.jpg" alt="ESKA sign-in form with empty email and password fields beside the mountain illustration" width="100%">
      </picture>
      <br>
      <a href="docs/screenshots/login.jpg">Light</a> · <a href="docs/screenshots/login-dark.jpg">Dark</a>
    </td>
    <td width="50%" align="center">
      <strong>Dashboard</strong><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/dashboard-dark.jpg">
        <img src="docs/screenshots/dashboard.jpg" alt="Workspace totals and shortcuts for users, groups, companies and reports" width="100%">
      </picture>
      <br>
      <a href="docs/screenshots/dashboard.jpg">Light</a> · <a href="docs/screenshots/dashboard-dark.jpg">Dark</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>My profile</strong><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/profile-dark.jpg">
        <img src="docs/screenshots/profile.jpg" alt="Demo account status and group memberships with contact details masked" width="100%">
      </picture>
      <br>
      <a href="docs/screenshots/profile.jpg">Light</a> · <a href="docs/screenshots/profile-dark.jpg">Dark</a>
    </td>
    <td width="50%" align="center">
      <strong>Companies</strong><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/companies-dark.jpg">
        <img src="docs/screenshots/companies.jpg" alt="Searchable company directory with sample records and masked contact details" width="100%">
      </picture>
      <br>
      <a href="docs/screenshots/companies.jpg">Light</a> · <a href="docs/screenshots/companies-dark.jpg">Dark</a>
    </td>
  </tr>
</table>

## Repository structure

```text
EskaManagementSystem-FullStack/
├── frontend/              # Git submodule: Angular 22 application
├── backend/               # Git submodule: ASP.NET Core Web API
├── docs/
│   ├── images/            # Project artwork
│   └── screenshots/       # Application screenshots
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

Run the tests and build the frontend:

```bash
npm test -- --watch=false
npm run build
```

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
