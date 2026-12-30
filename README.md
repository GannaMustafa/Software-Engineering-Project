# Paw Hubs

<p align="center">
  <strong>A pet-care platform bringing pet owners, veterinarians, service providers, and vendors together.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-8.x-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP"/>
  <img src="https://img.shields.io/badge/MySQL%20%2F%20MariaDB-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL and MariaDB"/>
  <img src="https://img.shields.io/badge/Architecture-MVC-7557D9?style=for-the-badge" alt="MVC architecture"/>
  <img src="https://img.shields.io/badge/Project-Academic-64748B?style=for-the-badge" alt="Academic project"/>
</p>

## Overview

**Paw Hubs** is a web-based pet-care platform designed to connect pet owners with veterinarians, service providers, and pet-product vendors. The repository contains a PHP application with an MVC-style structure, a relational database, role-based application areas, a separate administration dashboard, and additional pet-health and marketplace pages.

The platform brings together pet profiles, care services, veterinary workflows, health tracking, shopping, and administrative management.

## Main Modules

### 1. Pet Owner Experience

- User registration, login, and session-based account access.
- Pet profile management, including pet details and profile images.
- Owner dashboard with pet information, upcoming appointments, health summaries, and recommended marketplace products.
- Notifications and account-related activity.
- Service discovery and booking flows.

### 2. Veterinary & Clinical Workflows

- Veterinarian dashboard and clinical work areas.
- Pet medical records and health information.
- Lab report uploads and result interpretation workflows.
- Surgery requests and procedure management.
- Referral workflows between veterinary professionals.
- Vet requests, notifications, and audit events.

### 3. Pet Health Management

The separate **Pet Health** page provides a consolidated view of a selected pet's health information, including:

- Vaccination records and due-date tracking.
- Weight history and body-condition scoring.
- Chronic-condition tracking and daily health logs.
- Pet passport and travel-document request workflows.
- Microchip and veterinary review requests.

### 4. Smart Marketplace

The **Smart Marketplace** page includes:

- Product browsing and cart interactions.
- Checkout and order creation.
- Pet-allergy checks against product ingredient information.
- Veterinary-informed product recommendations where available.
- Loyalty points and reward-credit calculations.
- Auto-ship order information.

### 5. Service Providers & Vendors

- Service listing and reservation workflows.
- Provider logistics and payment-report views.
- Vendor marketplace item management.
- Service completion and payment-related records.

### 6. Administration Dashboard

The separate admin area contains management pages for:

- Dashboard metrics and charts.
- Pet-owner accounts.
- Service providers, veterinarians, and vendors.
- Service management.
- KYC verification workflows.
- Surgery management.
- Dispute review and resolution.
- System controls, account suspension, and audit activity.

## Application Architecture

The main Paw Hubs application follows an MVC-style organization:

| Layer | Location | Responsibility |
|---|---|---|
| Entry point / routing | `Paw Hubs/public/` and `Paw Hubs/app/core/App.php` | Application entry and route dispatching |
| Controllers | `Paw Hubs/app/controllers/` | Handle requests and coordinate application workflows |
| Models | `Paw Hubs/app/models/` | Data access and domain entities |
| Services | `Paw Hubs/app/services/` | Authentication, medical, and logistics-related logic |
| Views | `Paw Hubs/app/views/` | Render role-specific pages and UI |
| Core utilities | `Paw Hubs/app/core/` | Database connection, base controller, validation, and routing |
| Admin area | `admin/` | Separate administration interface and supporting layers |

The repository also contains standalone pages for Pet Health and the Smart Marketplace that integrate with the main application's database and session.

## Technology Stack

- **PHP** — server-side application logic.
- **MySQL / MariaDB** — relational data storage.
- **PDO** — database access through PHP.
- **HTML5 & CSS3** — page structure and styling.
- **JavaScript** — client-side interactions.
- **Bootstrap** — UI components used by the standalone pages.
- **Chart.js** — charts in the administration dashboard.
- **Remix Icon / Bootstrap Icons** — interface icons used in different areas.

## Database

The database is named `pawhub`. The repository provides a SQL setup dump at `Paw Hubs/pawhub_setup.sql`, while the application also contains database initialization and migration logic in `Paw Hubs/app/core/Database.php`.

The schema covers platform areas such as:

- Users and role-specific profiles: pet owners, admins, veterinarians, service providers, and vendors.
- Pets, appointments, health records, and vaccines.
- Medical procedures, lab reports, surgery requests, and referrals.
- Services, service bookings, orders, and payments.
- Marketplace items, reviews, and loyalty points.
- Notifications, KYC verification, disputes, access controls, and audit logs.

## Repository Structure

```text
Software-Engineering-Project/
├── Paw Hubs/
│   ├── app/
│   │   ├── controllers/
│   │   ├── core/
│   │   ├── models/
│   │   ├── services/
│   │   └── views/
│   ├── public/
│   │   ├── css/
│   │   ├── images/
│   │   ├── uploads/
│   │   └── index.php
│   └── pawhub_setup.sql
├── admin/
│   ├── assets/
│   ├── components/
│   ├── controllers/
│   ├── models/
│   ├── services/
│   └── management pages
├── Pet Health page/
│   ├── pet-health.php
│   ├── pet-health.css
│   └── pet-health.js
├── Smart Marketplace Page/
│   ├── smart_marketplace_pet_care.php
│   ├── smart_marketplace_pet_care.css
│   └── smart_marketplace_pet_care.js
├── public/
└── README.md
```

## Getting Started

### Prerequisites

Install the following locally:

- PHP 8.x with PDO and the PDO MySQL driver enabled.
- MySQL or MariaDB.
- A local PHP environment such as XAMPP, WAMP, or a PHP development server.
- A web browser.

> The repository's SQL dump was generated with MariaDB 10.4.32 and PHP 8.2.12, as recorded in the dump header. Other versions may work, but have not been verified here.

### 1. Clone the repository

```bash
git clone https://github.com/GannaMustafa/Software-Engineering-Project.git
cd Software-Engineering-Project
```

### 2. Configure the database

The application database connection is currently configured in `Paw Hubs/app/core/Database.php` with these local defaults:

```php
$host = "localhost";
$dbName = "pawhub";
$username = "root";
$password = "";
```

Update these values to match your local MySQL / MariaDB setup. Do not use local development credentials on a public or production server.

**Database setup option A — SQL dump:**

Import `Paw Hubs/pawhub_setup.sql` into your MySQL / MariaDB server. The dump creates the `pawhub` database tables and includes sample records.

**Database setup option B — application initialization:**

The `Database` class also creates the database and initializes / migrates tables when the application connects. This requires a MySQL account with permission to create the database and modify its schema.

Use one setup path at a time on a fresh local database. Avoid importing the dump over an existing database without backing it up first.

### 3. Run the application

The main front controller is `Paw Hubs/public/index.php`. A simple local PHP development-server command, when run from the `Paw Hubs` directory, is:

```bash
cd "Paw Hubs"
php -S localhost:8000 -t public
```

Then open:

```text
http://localhost:8000
```

Depending on the local environment and route configuration, you may need to adjust the base URL or virtual-host document root. The separate `admin`, `Pet Health page`, and `Smart Marketplace Page` folders are repository-level paths and may require corresponding local URL paths and compatible relative paths.

## Security & Development Notes

- The authentication service uses PHP password hashing and password verification APIs.
- The application uses PDO prepared statements in its database workflows.
- The current database class contains local development credentials directly in source code. Move credentials to environment-based configuration before deployment.
- The repository includes upload directories; review file validation, storage permissions, and access rules before deploying.
- The project contains role-based routes and management workflows. Verify authorization rules for every sensitive action before production use.
- The repository is an academic project and should be reviewed, tested, and hardened before handling real users, payments, or medical information.

## Project Scope & Contributors

Paw Hubs is a collaborative Software Engineering project. The repository includes several connected work areas: the main PHP application, administration dashboard, pet-health page, and smart marketplace.

Add the team members and their actual responsibilities here. For an individual portfolio, also describe the features, files, and workflows you personally designed or implemented.

## Future Improvements

- Add a single environment-based configuration layer for database credentials and application URLs.
- Add a documented, reproducible setup process and dependency list.
- Consolidate standalone pages into the main routing / view structure where appropriate.
- Add automated tests for authentication, role permissions, bookings, marketplace checkout, and clinical workflows.
- Add deployment instructions and a safe sample environment file.
- Add screenshots and a short product walkthrough.

---

<p align="center">
  <strong>Paw Hubs</strong> — bringing pet care experiences together. 🐾
</p>
