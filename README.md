# Employee Portal

An Angular web application for managing employee records. After logging in, an admin can view a dashboard with charts, list, add, edit, and search employees, and update the admin profile. It consumes a separate Node.js backend API (`employee-server`).

## Features

- Admin login with route protection (auth guard) for the dashboard and users module
- Dashboard home page with a chart view (Highcharts)
- Employee management (lazy-loaded users module):
  - List employees with pagination
  - Add a new employee
  - Edit an existing employee
  - Search/filter employees
- Update admin profile
- Toast notifications for user feedback
- PDF export support (jsPDF + AutoTable)

## Tech Stack

- **Framework:** Angular 16 (TypeScript)
- **UI:** Angular Material, ngx-toastr, ngx-pagination
- **Charts:** Highcharts (highcharts-angular)
- **PDF:** jsPDF, jsPDF-AutoTable
- **Reactive programming:** RxJS

## Project Structure

```
employee-portal/
└── src/
    └── app/
        ├── Modules/
        │   └── users/          # Lazy-loaded users module
        │       ├── users-list/ # Employee list
        │       ├── add-user/   # Add employee
        │       ├── edit-user/  # Edit employee
        │       ├── search.pipe.ts
        │       └── user-api.service.ts
        ├── chart/              # Dashboard chart component
        ├── guards/             # Auth guard
        ├── header/             # Header component
        ├── home/               # Dashboard home
        ├── login/              # Login page
        ├── services/           # Admin API, auth, toaster services
        ├── update-admin/       # Update admin profile
        ├── app-routing.module.ts
        └── app.module.ts
```

## Getting Started

### Prerequisites

- Node.js and npm installed
- Angular CLI 16 (`npm install -g @angular/cli@16`)

### Installation

```bash
git clone https://github.com/Kannan-01/employee-portal.git
cd employee-portal
npm install
```

### Run

```bash
npm start
```

The app runs at `http://localhost:4200`. The login page is the default route; after login, the dashboard is at `/dashboard` and employee management at `/users`.

> Note: The app expects the companion backend API to be running/reachable; the API base URL is configured in the services under `src/app/services/`.

### Build

```bash
npm run build
```

## Author

**Kannan** — [github.com/Kannan-01](https://github.com/Kannan-01)
