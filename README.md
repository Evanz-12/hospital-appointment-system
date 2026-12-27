# Hospital Appointment System

**Role-based appointment scheduling · PHP · MySQL**

A full-stack web application for coordinating patient bookings, doctor availability and administrative appointment reviews. The system demonstrates multi-step workflows, relational data modelling, session-based authentication and role-based access.

[Features](#features) · [Architecture](#architecture) · [Local setup](#local-setup) · [Testing checklist](#testing-checklist) · [Portfolio](https://evansthedev.vercel.app)

> This repository is a demonstration project. It is not a production clinical system. Use fictional test data only; patient privacy, deployment hardening and clinical compliance require independent validation.

## Features

| Role | Workflows |
| --- | --- |
| Patient | Registration and login, browse departments and doctors, select date/time, confirm appointments, view and cancel bookings, manage profile |
| Doctor | Personal dashboard, schedule, availability calendar and profile |
| Administrator | Manage doctors and departments, review appointments, approve or decline bookings, view patients and reports |

The booking confirmation handler checks for an existing pending or approved appointment for the selected slot before inserting a booking. This is an application-level check; concurrent booking behaviour has not been verified.

## Architecture

```mermaid
flowchart LR
    U[Browser] --> P[PHP server-rendered pages]
    P --> S[Session and role checks]
    P --> M[(MySQL)]
    S --> M
```

- **Application:** PHP 8.x, server-rendered HTML, CSS and vanilla JavaScript.
- **Database:** MySQL using mysqli and prepared statements in the reviewed workflows.
- **Authentication:** PHP sessions and role-specific access guards.
- **Deployment configuration:** Dockerfile with FrankenPHP / Caddy and a Nixpacks configuration.

## Project structure

| Path | Responsibility |
| --- | --- |
| `auth/` | Login, registration, logout and password recovery |
| `patient/` | Patient dashboard and booking flow |
| `doctor/` | Schedule and availability management |
| `admin/` | Administration dashboards and approval workflows |
| `includes/` | Shared layouts, session guard and mail integration |
| `assets/` | Styles, scripts and visual assets |
| `sql/hospital_db.sql` | Database schema and seed data |
| `config.php` | Database configuration and application base URL |

## Database design

The schema contains five primary tables: `users`, `departments`, `doctors`, `appointments` and `doctor_unavailability`. User roles distinguish patients, doctors and administrators; doctor and appointment records reference the corresponding users and departments.

## Local setup

1. Install PHP 8.x with mysqli support and a local MySQL server (XAMPP is one option).
2. Clone the repository into a local web-server directory:

   ```bash
   git clone https://github.com/Evanz-12/hospital-appointment-system.git
   ```

3. Create a local database and review/import `sql/hospital_db.sql`. Use seed accounts only for local testing; replace default credentials before any shared deployment.
4. Configure the application's environment for your local database. The current `config.php` reads these variables:

   | Variable | Purpose |
   | --- | --- |
   | DB_HOST | MySQL host |
   | DB_PORT | MySQL port |
   | DB_USER | Database username |
   | DB_PASS | Database password |
   | DB_NAME | Database name |
   | APP_URL | Application base URL |

   Do not commit actual credentials.
5. Start your local web server and browse to the configured application URL.

The provided Dockerfile is an alternative application-server configuration; it requires a separately configured MySQL database. Review the deployment and access controls before exposing it outside a local environment.

## Testing checklist

- Register a test patient, sign in, and verify role-specific navigation.
- Complete a booking and verify that the chosen slot is no longer offered.
- Review approval and cancellation flows using fictional accounts.
- Mark a doctor unavailable and verify calendar behaviour.
- Test direct access to protected pages under the wrong user role.
- Review password recovery, CSRF validation and concurrent booking behaviour before wider use.

These are verification steps, not claims of completed test results.

## Author

**Evans Onosetale Aikhenomian** · [GitHub](https://github.com/Evanz-12) · [Portfolio](https://evansthedev.vercel.app)
